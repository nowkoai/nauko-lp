# なうこ LP タスク

完了した作業の詳細は `docs/spec.md` の変更履歴を参照。

## 未完了（ユーザーの判断・作業が必要）

- [ ] YouTubeリンク `https://www.youtube.com/@nowko` が正しいか最終確認
- [ ] X以外のSNS（Instagram / TikTok 等）のリンクを追加するか判断
- [ ] アクセス解析（Google Analytics / Plausible 等）を導入するか判断
- [ ] Google Search Console に `sitemap.xml` を登録
- [ ] 薄い文字色（`--ink-faint`、`--amber` の小さい文字など）のコントラストを上げるか判断（見た目が変わるため保留）

## 完了（2027-01-01）

- [x] リポジトリを `nauko-lp` に一本化、`nauko_lp.html` を廃止
- [x] 画像6枚をWebP化（約11.9MB → 約1.0MB）
- [x] Gallery画像の遅延読み込み、Hero画像の優先読み込み
- [x] `meta description` / `canonical` / `sitemap.xml` を追加
- [x] ファビコンを `favicon.svg` に変更、`apple-touch-icon.png` を追加
- [x] キーボードフォーカスの枠線表示
- [x] `prefers-reduced-motion` 対応
- [x] ホスティング先（GitHub Pages）を仕様書に反映

`robots.txt` は設置しない。検索エンジンが読むのはドメイン直下（`nowkoai.github.io/robots.txt`）だけで、このリポジトリに置いても効果がないため。
