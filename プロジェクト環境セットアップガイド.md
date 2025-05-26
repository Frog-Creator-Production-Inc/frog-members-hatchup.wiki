このドキュメントは「Frog Members Hatchup」プロジェクトに参加するメンバーのための環境セットアップガイドです。

## 目次

1. [GitHubアクセス設定]
2. [ローカル開発環境のセットアップ]
3. [プロジェクトの取得と実行]
4. [開発ワークフロー]
5. [コミュニケーション方法]
6. [よくある問題と解決策]

## [GitHub](https://github.com/) アクセス設定

### 1. GitHubアカウントの準備

- GitHubアカウントを持っていない場合は、[GitHub](https://github.com/)で新規作成してください
- 2要素認証(2FA)の設定を推奨します

### 2. リポジトリへのアクセス

- プロジェクトオーナーにGitHubユーザー名を伝え、リポジトリへの招待を受けてください
- 招待メールが届いたら、リンクをクリックして承認してください
- リポジトリURL: https://github.com/gotoworks510/frog-members-hatchup

### 3. GitHubの設定

- リポジトリの通知設定を行ってください（推奨：Watch > All Activity）
- SSH鍵の設定（推奨）
表示された公開鍵をGitHubアカウント設定の「SSH and GPG keys」に追加
    
    ```bash
    # SSH鍵生成
    ssh-keygen -t ed25519 -C "your_email@example.com"
    # 公開鍵の表示
    cat ~/.ssh/id_ed25519.pub
    ```
    

## ローカル開発環境のセットアップ

### 必要なソフトウェア

以下のソフトウェアをインストールしてください：

1. **Git**
    - [[Git公式サイト](https://git-scm.com/downloads)](https://git-scm.com/downloads)からダウンロード・インストール
    - インストール後の確認：`git --version`
2. **Node.js**
    - バージョン: X.X.X以上 (具体的なバージョン要件を記載)
    - [[Node.js公式サイト](https://nodejs.org/)](https://nodejs.org/)からダウンロード・インストール
    - インストール後の確認：`node --version` および `npm --version`
3. **mkcert** (ローカルSSL環境のため)
    - ローカル開発環境でSSL(HTTPS)を有効にするために必要
    - インストール方法:
        
        **macOS**:
        
        ```bash
        brew install mkcert
        ```
        
        **Windows**:
        
        ```bash
        # Chocolateyを使用
        choco install mkcert
        
        # または Scoopを使用
        scoop bucket add extras
        scoop install mkcert
        
        ```
        
        **Linux**:
        
        ```bash
        # Ubuntuの場合
        sudo apt install libnss3-tools
        
        # 実行ファイルをダウンロード (必要に応じてバージョン番号を変更)
        wget https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64
        chmod +x mkcert-v1.4.4-linux-amd64
        sudo mv mkcert-v1.4.4-linux-amd64 /usr/local/bin/mkcert
        ```
        
4. **（他の必要なツール・ライブラリ）**
    - 例：データベース、Docker、その他の依存関係

### エディタ/IDE

推奨開発ツール:

- Visual Studio Code（推奨）
- Cursor

## プロジェクトの取得と実行

### リポジトリのクローン

```bash
# SSHの場合（推奨）
git clone git@github.com:Frog-Creator-Production-Inc/frog-members-hatchup.git

# HTTPSの場合
git clone https://github.com/Frog-Creator-Production-Inc/frog-members-hatchup.git

cd frog-members-hatchup
```

### 依存関係のインストール

```bash
npm install
```

### 環境変数の設定

このプロジェクトでは `dotenv-vault` を使用して環境変数を安全に管理しています。以下の手順で環境変数を設定してください：

1. **dotenv-vaultへのアクセス権取得**
    - プロジェクト企画運営者に連絡し、dotenv-vaultにメンバー登録してもらう必要があります
        - .env.vaultを管理者より受け取り、rootフォルダに格納しておく
    - 招待を受け取り、アカウントを作成/ログインします
2. **環境変数の取得**
    
    ```bash
    # dotenv-vaultにログイン
    npx dotenv-vault login
    
    # 環境変数をプル
    npx dotenv-vault pull
    ```
    
3. **ファイル名の変更**
    - 生成された`.env`ファイルを`.env.local`にリネームしてください
    
    ```bash
    mv .env .env.local
    ```
    
4. **重要:** `.env.local`ファイルはバージョン管理システムで追跡されないよう、`.gitignore`に含まれていることを確認してください

**注意:** このアプリケーションは`.env.local`ファイルなしでは動作しません。必ず上記の手順を完了させてからアプリケーションを起動してください。

### ローカルSSL証明書の設定

開発環境でHTTPSを使用するために、以下の手順でローカルSSL証明書を生成します：

```bash
# ローカルCA（認証局）をインストール
mkcert -install

# localhostのSSL証明書を生成
mkcert localhost

# 生成された証明書ファイルをrootディレクトリに
# - localhost.pem (証明書)
# - localhost-key.pem (秘密鍵)
```

プロジェクトのルートディレクトリに`localhost.pem`と`localhost-key.pem`が生成されていることを確認してください。

### 開発サーバーの起動

```bash
npm run dev
```

- ブラウザで `https://localhost:3000` にアクセスして動作確認
- 注意: 証明書のエラーが表示された場合は、`mkcert -install`が正しく実行されているか確認してください

### ビルドと本番環境での実行

```bash
# ビルド
npm run build
```

## 開発ワークフロー

### ブランチ戦略

- `main`: 本番環境用の安定版コード
- `develop`: 開発環境用のコード
- 機能追加は `feature/機能名` ブランチで開発
- バグ修正は `fix/バグ名` ブランチで修正

### コミットメッセージ規約

```
type(scope): 内容の簡潔な説明

詳細な説明（必要な場合）
```

typeの例:

- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメントのみの変更
- `style`: コードの意味に影響しない変更（空白、フォーマット等）
- `refactor`: バグ修正でも機能追加でもないコード変更
- `test`: テストコードの追加・修正
- `chore`: ビルドプロセスやツール、ライブラリの変更

### プルリクエスト（PR）の作成手順

1. 作業ブランチを最新の `develop` から作成
    
    ```bash
    git checkout develop
    git pull
    git checkout -b feature/新機能
    
    ```
    
2. 変更をコミット
    
    ```bash
    git add .
    git commit -m "feat: 新機能の追加"
    
    ```
    
3. 変更をプッシュ
    
    ```bash
    git push -u origin feature/新機能
    
    ```
    
4. GitHubでプルリクエストを作成
    - ベースブランチ: `develop`
    - 比較ブランチ: あなたの作業ブランチ
    - 詳細な説明を記入
5. コードレビュー後、問題なければマージされます

### テスト

テスト実行方法:

```bash
npm test
```

## コミュニケーション方法

- **課題管理**: GitHub Issues
- **コードレビュー**: GitHub Pull Requests
- **チャット**: Discord
- **ミーティング**: Zoom / Google Meet

## タスク

以下のタスクを完了したら、#project チャンネルで「完了報告」をしてください。

1. このドキュメントを読み、ローカル開発環境を構築する（`npm run dev`まで）
2. `feature/your-name-onboarding` というブランチを作成
3. `README.md` のチーム紹介欄に自己紹介を追加
4. プルリクエストを作成し、他メンバーからLGTMをもらってマージ
5. Architecture Diagram及び、API Documentの作成（Swaggerを使う）

この一連の流れをこなし、まずはチーム同士の簡単なコミュニケーションの流れを作る。

## よくある問題と解決策

1. **環境変数の問題**
    - 症状: アプリケーション起動時に「環境変数が見つかりません」というエラー
    - 解決策:
        - `.env.local`ファイルが正しく作成されているか確認
        - `npx dotenv-vault pull`が正常に完了したか確認
        - dotenv-vaultへのアクセス権があるか確認（企画運営者に連絡）
2. **dotenv-vault認証エラー**
    - 症状: `npx dotenv-vault login`または`pull`時に認証エラー
    - 解決策:
        - dotenv-vaultへの招待が処理されているか確認
        - 再度ログインを試みる
        - 企画運営者に連絡し、アクセス権の確認を依頼
3. **依存関係のエラー**
    - 症状: モジュールが見つからないエラー
    - 解決策: `npm install`を再実行、または`node_modules`を削除して再インストール
4. **SSL証明書の問題**
    - 症状: 「自己署名証明書」の警告、または「安全ではない接続」というエラー
    - 解決策:
        - `mkcert -install`を実行したか確認
        - ブラウザを再起動
        - 証明書が正しい場所に配置されているか確認
        - プロジェクト設定でSSLの設定パスが正しいか確認
5. **HTTPSでのローカルホスト接続問題**
    - 症状: `https://localhost:3000`に接続できない
    - 解決策:
        - 開発サーバーが正しく起動しているか確認
        - ポート3000が他のプロセスで使用されていないか確認
        - プロジェクト設定でHTTPSが有効になっているか確認
6. **その他プロジェクト固有の問題と解決策**

---

このドキュメントは継続的に更新されます。質問や提案があれば、GitHub Issuesに投稿するか、Discordの#projectチャンネルで質問してください。

最終更新日: 2025年5月8日