# なうこ LP

AI VTuber **なうこ** のランディングページ。GitHub Pages でホスティングしています。

**URL**: https://nowkoai.github.io/nauko-lp/

## ファイル構成

- `index.html` — ページ本体（これが唯一のHTML）
- `style.css` — 全スタイル（ビルド不要、素のCSS）
- `favicon.svg` — ファビコン
- `sitemap.xml` — サイトマップ
- `images/` — 画像（表示用WebP、SNSシェア用 `ogp.jpg`、`apple-touch-icon.png`）
- `docs/spec.md` — 仕様書
- `docs/task.md` — タスク管理

## 開発

ビルド不要。`index.html` をブラウザで直接開いてプレビューできます。

`main` ブランチにプッシュすると自動デプロイされ、1〜2分で反映されます。

```bash
git add -A
git commit -m "..."
git push origin main
```

詳細なルールは [CLAUDE.md](CLAUDE.md)、デザインや構成は [docs/spec.md](docs/spec.md) を参照してください。
