# デプロイ手順

## 方法1: Netlify Drop（推奨・最も簡単）

1. **Netlify Dropにアクセス**
   - https://app.netlify.com/drop にアクセス
   - または https://netlify.com から「Deploy manually」を選択

2. **ファイルをアップロード**
   - このフォルダ内の以下のファイルを選択：
     - `index.html`
     - `styles.css`
     - `netlify.toml`
   - ファイルをドラッグ&ドロップまたは「Browse to upload」で選択

3. **デプロイ完了**
   - 自動的にデプロイが開始されます
   - 数分後にランダムなURLが生成されます
   - URLをコピーして共有できます

## 方法2: GitHub経由でのデプロイ

### 1. GitHubリポジトリの作成

1. **GitHubにアクセス**
   - https://github.com にログイン

2. **新しいリポジトリを作成**
   - 「New repository」をクリック
   - Repository name: `test-lp` または任意の名前
   - Public を選択
   - 「Create repository」をクリック

### 2. ローカルからプッシュ

```bash
# リモートリポジトリを追加
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git

# ブランチ名をmainに変更
git branch -M main

# プッシュ
git push -u origin main
```

### 3. Netlifyでデプロイ

1. **Netlifyにアクセス**
   - https://app.netlify.com にログイン

2. **新しいサイトを作成**
   - 「New site from Git」をクリック
   - 「GitHub」を選択
   - 作成したリポジトリを選択

3. **デプロイ設定**
   - Build command: 空白のまま
   - Publish directory: 空白のまま
   - 「Deploy site」をクリック

## 方法3: Vercelでのデプロイ

1. **Vercelにアクセス**
   - https://vercel.com にログイン

2. **プロジェクトをインポート**
   - 「New Project」をクリック
   - GitHubリポジトリを選択
   - または「Browse」でフォルダを選択

3. **デプロイ設定**
   - Framework Preset: Other
   - 「Deploy」をクリック

## カスタムドメインの設定（オプション）

デプロイ後、Netlifyのダッシュボードで：
1. 「Domain settings」をクリック
2. 「Add custom domain」をクリック
3. ドメイン名を入力して設定

## 注意事項

- デプロイ後、URLが変更される可能性があります
- 本番環境では、実際のAPIエンドポイントやデータベース接続を設定してください
- セキュリティ設定は`netlify.toml`で定義されています

## トラブルシューティング

### デプロイが失敗する場合
- `netlify.toml`ファイルが正しく配置されているか確認
- ファイル名に日本語文字が含まれていないか確認
- ブラウザのコンソールでエラーを確認

### スタイルが適用されない場合
- CSSファイルのパスが正しいか確認
- ブラウザのキャッシュをクリア
- ネットワークタブでリソースの読み込み状況を確認
