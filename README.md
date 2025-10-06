# テストLP - Figmaデザイン原則に基づくランディングページ

## 概要

Figmaのデザイン原則に基づいて作成された、モダンで美しいランディングページです。レスポンシブデザイン、アクセシビリティ、そしてプロフェッショナルなUI/UXを実現しています。

## 特徴

### 🎨 デザインシステム
- **CSS Custom Properties**: 一貫したデザイントークン
- **カラーパレット**: Primary、Secondary、Success、Warning、Errorカラー
- **タイポグラフィ**: 8段階のフォントサイズと適切な行間
- **スペーシング**: 8pxグリッドシステム

### 📱 レスポンシブデザイン
- **モバイルファースト**: あらゆるデバイスに対応
- **ブレークポイント**: 480px、768px、1024px
- **フレキシブルレイアウト**: CSS GridとFlexboxを活用

### ♿ アクセシビリティ
- **ARIA属性**: 適切なrole属性とaria-label
- **キーボードナビゲーション**: フォーカス管理とキーボード操作
- **スクリーンリーダー対応**: セマンティックなHTML構造
- **WCAG準拠**: 適切なコントラスト比

### 🚀 パフォーマンス
- **最適化されたCSS**: 効率的なスタイル構造
- **アニメーション**: Intersection Observer APIを使用
- **フォント最適化**: Google Fontsのpreconnect設定

## セクション構成

1. **ヘッダー**: ナビゲーションメニューとブランドロゴ
2. **ヒーローセクション**: メインキャッチコピーとダッシュボード風ビジュアル
3. **特徴セクション**: 6つの主要機能をカード形式で表示
4. **料金セクション**: 3つの料金プラン（ベーシック、プロ、エンタープライズ）
5. **お問い合わせセクション**: コンタクトフォームと連絡先情報
6. **フッター**: リンクとソーシャルメディア

## 技術スタック

- **HTML5**: セマンティックマークアップ
- **CSS3**: Custom Properties、Grid、Flexbox、アニメーション
- **JavaScript (ES6+)**: モダンなJavaScript機能
- **Font Awesome**: アイコンライブラリ
- **Google Fonts**: Inter、Noto Sans JP

## ファイル構成

```
/
├── index.html          # メインHTMLファイル
├── styles.css          # スタイルシート
├── netlify.toml        # Netlify設定ファイル
└── README.md           # このファイル
```

## デプロイ方法

### Netlifyでのデプロイ

1. **GitHubリポジトリを作成**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/test-lp.git
   git push -u origin main
   ```

2. **Netlifyでデプロイ**
   - [Netlify](https://netlify.com)にアクセス
   - "New site from Git"を選択
   - GitHubリポジトリを選択
   - デプロイ設定は自動で認識されます

### ローカルでの実行

```bash
# ローカルサーバーを起動（Python使用例）
python -m http.server 8000

# または Node.js使用例
npx serve .

# ブラウザでアクセス
open http://localhost:8000
```

## カスタマイズ

### カラーの変更
`styles.css`の`:root`セクションでCSS Custom Propertiesを編集：

```css
:root {
  --color-primary-500: #0ea5e9;  /* プライマリカラー */
  --color-secondary-500: #d946ef; /* セカンダリカラー */
  --color-warning-500: #f59e0b;   /* アクセントカラー */
}
```

### コンテンツの編集
`index.html`で各セクションのテキストやリンクを編集できます。

### フォントの変更
Google Fontsのリンクを変更し、CSS変数を更新：

```css
:root {
  --font-family-primary: 'Your-Font', sans-serif;
}
```

## ブラウザサポート

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 貢献

プルリクエストやイシューの報告を歓迎します。

## 連絡先

ご質問やサポートが必要な場合は、お気軽にお問い合わせください。

---

**作成日**: 2024年
**バージョン**: 1.0.0
**作者**: TestLP Team
