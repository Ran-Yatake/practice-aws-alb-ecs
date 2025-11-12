# ALB + ECS 練習プロジェクト

このプロジェクトは、Spring BootアプリケーションをAmazon ECSでホストし、Application Load Balancer (ALB)で負荷分散する練習用のシンプルなアプリケーションです。

## アプリケーション概要

- **エンドポイント**:
  - `GET /`: アプリケーション情報とホスト名を返す
  - `GET /health`: ヘルスチェック用エンドポイント
  - `GET /actuator/health`: Spring Actuatorのヘルスチェック

- **ポート**: 8080

## 開発環境のセットアップ

### DevContainerで開発環境を起動

1. VS Codeで「Remote-Containers: Reopen in Container」を実行
2. コンテナが起動したら、以下のコマンドでアプリケーションを実行:

```bash
mvn spring-boot:run
```

3. ブラウザで http://localhost:8080 にアクセス

### ローカルでDockerイメージをビルド・テスト

```bash
# イメージをビルド
docker build -t alb-ecs-practice .

# ローカルで実行
docker run -p 8080:8080 alb-ecs-practice

# ヘルスチェック
curl http://localhost:8080/health
```

## AWSへのデプロイ手順

### 前提条件

- AWSアカウント
- AWS CLIの設定済み
- ECRリポジトリの作成権限
- ECS、ALBの作成権限

### 1. ECRリポジトリの作成とイメージのプッシュ

#### ECRリポジトリを作成

```bash
aws ecr create-repository --repository-name alb-ecs-practice --region ap-northeast-1
```

#### ECRにログイン

```bash
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin <アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com
```

#### イメージをビルドしてプッシュ

```bash
# イメージをビルド
docker build -t alb-ecs-practice .

# タグ付け
docker tag alb-ecs-practice:latest <アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/alb-ecs-practice:latest

# プッシュ
docker push <アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/alb-ecs-practice:latest
```

### 2. ECSクラスターの作成

AWSマネジメントコンソールで以下の手順を実行:

1. **ECSコンソール**にアクセス
2. 「クラスター」→「クラスターの作成」
3. クラスター名: `alb-ecs-practice-cluster`
4. インフラストラクチャ: `AWS Fargate (サーバーレス)`
5. 「作成」をクリック

### 3. タスク定義の作成

1. **ECSコンソール**→「タスク定義」→「新しいタスク定義の作成」
2. 基本設定:
   - タスク定義ファミリー名: `alb-ecs-practice-task`
   - 起動タイプ: `AWS Fargate`
   - CPU: `0.5 vCPU`
   - メモリ: `1 GB`
3. コンテナの設定:
   - コンテナ名: `alb-ecs-practice`
   - イメージURI: `<アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/alb-ecs-practice:latest`
   - ポートマッピング: `8080` (TCP)
   - ヘルスチェック: 
     - コマンド: `CMD-SHELL, wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1`
4. 「作成」をクリック

### 4. Application Load Balancer (ALB)の作成

1. **EC2コンソール**→「ロードバランサー」→「ロードバランサーの作成」
2. 「Application Load Balancer」を選択
3. 基本設定:
   - 名前: `alb-ecs-practice-alb`
   - スキーム: `インターネット向け`
   - VPC: デフォルトVPC
   - マッピング: 2つ以上のアベイラビリティーゾーンを選択
4. セキュリティグループ:
   - 新しいセキュリティグループを作成
   - インバウンドルール: HTTP (80) を 0.0.0.0/0 から許可
5. リスナーとルーティング:
   - プロトコル: `HTTP`
   - ポート: `80`
   - 「ターゲットグループの作成」をクリック

### 5. ターゲットグループの作成

1. ターゲットタイプ: `IP アドレス`
2. ターゲットグループ名: `alb-ecs-practice-tg`
3. プロトコル: `HTTP`
4. ポート: `8080`
5. VPC: デフォルトVPC
6. ヘルスチェック:
   - パス: `/health`
   - 正常のしきい値: `2`
   - 間隔: `30秒`
7. 「作成」をクリック
8. ALBの作成に戻り、作成したターゲットグループを選択

### 6. ECSサービスの作成

1. **ECSコンソール**→作成したクラスターを選択
2. 「サービス」タブ→「作成」
3. 基本設定:
   - 起動タイプ: `Fargate`
   - タスク定義: `alb-ecs-practice-task`
   - サービス名: `alb-ecs-practice-service`
   - タスクの数: `2` (負荷分散のテスト用)
4. ネットワーキング:
   - VPC: デフォルトVPC
   - サブネット: 複数選択
   - セキュリティグループ: 新規作成
     - インバウンドルール: TCP 8080 を ALBのセキュリティグループから許可
5. ロードバランシング:
   - ロードバランサータイプ: `Application Load Balancer`
   - ロードバランサー: 作成した`alb-ecs-practice-alb`を選択
   - ターゲットグループ: `alb-ecs-practice-tg`を選択
6. 「作成」をクリック

### 7. 動作確認

1. ALBのDNS名を確認 (EC2コンソール→ロードバランサー)
2. ブラウザでアクセス:
   ```
   http://<ALBのDNS名>/
   ```
3. レスポンスに表示される`hostname`が、リロードするたびに変わることを確認 (負荷分散の確認)

### 8. 後片付け

リソースの削除順序:

1. ECSサービスを削除
2. ECSクラスターを削除
3. ALBを削除
4. ターゲットグループを削除
5. ECRリポジトリを削除 (必要に応じて)

## トラブルシューティング

- **タスクが起動しない**: CloudWatch Logsでログを確認
- **ALBからヘルスチェックが失敗**: セキュリティグループの設定を確認 (ALB → ECSタスクへの通信が許可されているか)
- **502エラー**: ターゲットグループのヘルスチェックパスとアプリケーションのエンドポイントが一致しているか確認
