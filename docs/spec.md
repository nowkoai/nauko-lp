# なうこ LP 仕様書

## 概要

| 項目 | 内容 |
|------|------|
| 対象者 | なうこ（AI VTuber） |
| 公開URL | https://nowkoai.github.io/nauko-lp/ |
| リポジトリ | `nowkoai/nauko-lp`（`main` ブランチのルートを GitHub Pages で配信） |
| ファイル | `index.html` + `style.css` |
| 目的 | 自己紹介・ポートフォリオ |
| 公開形式 | HTML + CSS の2ファイル構成（外部依存: Google Fonts のみ） |

---

## コンセプト

**「NOW LOADING... — 生成AIの今を届けるVTuber」**

ブルー系パレット（ネイビー・シアン・水色）を基調に、VTuber感とポップかわいい雰囲気を両立させたデザイン。キャラクター画像を Hero に2カラムで配置し、CSS-only パーティクルやアニメーションで動きを演出。技術的な親しみやすさとライブ配信の「今」感を表現する。

---

## ページ構成

| セクション | 役割 |
|-----------|------|
| Header | 固定ナビ。名前 + タグライン |
| Hero | キャラ画像（左）＋ テキスト（右）の2カラム。猫耳SVG / 名前 / タグライン / #毎日なうこ |
| Profile | ON AIRバッジ + 自己紹介リード文 + 詳細テキスト |
| Topics | 発信テーマ4分野（2列グリッド） |
| Gallery | キャラクター画像ギャラリー（3列グリッド、ワイドアイテム対応） |
| CTA | YouTubeチャンネル誘導ボタン + Xアカウントリンク（`@nowko_chan`） |
| Footer | コピーライト + ハッシュタグ |

セクション間は `ribbon-divider`（ブルー系グラデーション + ♡アイコン）で区切る。

---

## カラーパレット

| 変数名 | HEX / 値 | 用途 |
|--------|----------|------|
| `--navy` | `#1a3a6e` | 見出しテキスト・アクセント |
| `--sky-pale` | `#d0e8fa` | Hero・CTA背景（ライトブルー） |
| `--cyan` | `#4dd9f0` | 猫耳グロー・スキャンライン |
| `--cyan-deep` | `#00bfe0` | セクションラベル・ヘッダータグ |
| `--paper` | `#f7f7f5` | ページ背景 |
| `--ink` | `#1a1f2e` | 本文テキスト |
| `--ink-soft` | `#5a6070` | サブテキスト |
| `--ink-faint` | `#a8adb8` | 薄いテキスト（topic-desc等） |
| `--blue` | `#4f8eff` | アクセントブルー（ボタン・番号・ドット等） |
| `--blue-soft` | `rgba(79,142,255,0.18)` | ホバーオーバーレイ |
| `--blue-glow` | `rgba(79,142,255,0.45)` | グロー効果 |
| `--sky` | `#a8cfff` | 薄いブルー・パーティクル |
| `--sky-soft` | `rgba(168,207,255,0.18)` | ホバーオーバーレイ |
| `--amber` | `#f2a541` | なうこの瞳の色。ハッシュタグ・Topics番号・ON AIRドット・猫耳の目・ポートレートリングに使用 |
| `--amber-glow` | `rgba(242,165,65,0.5)` | ポートレートリング背後のグロー（blue-glowと混色） |
| `--char-size` | `min(340px, 82vw)` | キャラ画像サイズ（モバイルは `min(260px, 70vw)`） |

---

## タイポグラフィ

| 用途 | フォント | ウェイト |
|------|----------|---------|
| 見出し・Hero名前・CTAボタン | Zen Maru Gothic | 400 / 500 / 700 |
| リード文・本文 | Noto Sans JP | 300 / 400 / 500 |
| UI・ラベル・コード系 | Space Mono | 400 / 700 |

---

## アニメーション

| 名前 | 効果 | 対象 |
|------|------|------|
| `fadeUp` | フェードイン + 上昇 | Hero各要素（遅延付き） |
| `nameGlow` | テキストグロー点滅（シアン+ブルー混合） | hero-name |
| `earGlow` | drop-shadow点滅 | 猫耳SVG |
| `scanline` | 横線が上から下へ流れる | Hero背景 |
| `blink` | カーソル点滅 | `_` カーソル / ON AIRドット |
| `floatChar` | ふわふわ浮遊（-1deg ↔ 1deg, 14px 上昇） | キャラ画像 |
| `popIn` | バウンシー登場 | キャラ画像（初回のみ） |
| `twinkle` | きらめき（拡縮 + 回転） | ★ パーティクル / section-label の ♡ |
| `floatHeart` | ♡・★ が下から上昇してフェードアウト | hero-particles |
| `ribbonWave` | グラデーション左右ゆらぎ | ribbon-line / CTA トップアクセント |
| Scroll reveal | IntersectionObserver でフェードイン | `.reveal` クラス要素 |

---

## Hero 構造

```
.hero
  .hero-scanline           // スキャンライン
  .hero-particles          // CSS-only パーティクル（♡×5, ★×5）
  .hero-inner              // 2カラム flex-row ラッパー
    .hero-char             // 左：キャラ画像エリア
      .char-glow-ring      // conic-gradient リング + floatChar + popIn
        img.char-img       // images/nauko.webp
    .hero-text             // 右：テキストエリア
      .hero-ears           // 猫耳 SVG
      .hero-loading        // "NOW LOADING_"
      h1.hero-name         // "なうこ"
      .hero-tagline        // サブタイトル
      .hero-hashtag        // "#毎日なうこ"
  .hero-scroll             // "scroll ↓"
```

---

## レスポンシブ

| ブレークポイント | 変更内容 |
|----------------|---------|
| `≤ 768px` | hero-inner を縦積み（col）、テキスト中央揃え、`--char-size: min(260px, 70vw)`、gallery-grid を 2列、wide アイテムは span 1 |
| `≤ 600px` | header padding 縮小、topics-grid を 1列、gallery-grid を 1列、footer を縦積み |

---

## HTML構造のルール

- 見出しは `h1`（なうこ）→ `h2`（各セクション）→ `h3`（Topicsの各項目）の順にする
- 幅と余白の共通スタイルは `.section` クラスで付ける（`section` タグ自体にはスタイルを付けない）
- 装飾だけの要素には `aria-hidden="true"` を付ける
- 共通のフォントとイージングは `--font-round` / `--font-body` / `--font-mono` / `--ease-bounce` を使う

---

## 画像ファイル

| パス | サイズ | 用途 |
|------|--------|------|
| `images/nauko.webp` | 720×959 | Hero キャラクター画像 |
| `images/nauko_stream.webp` | 1086×976 | Gallery ワイド（ストリーム） |
| `images/nauko_happy.webp` | 896×1193 | Gallery（表紙） |
| `images/nauko_expressions.webp` | 1086×976 | Gallery（表情パック） |
| `images/nauko_comic.webp` | 896×1200 | Gallery（コミック） |
| `images/nauko_design.webp` | 1086×976 | Gallery ワイド（キャラデザイン） |
| `images/ogp.jpg` | 1200×630 | SNSシェア用（`nauko_stream` から切り抜き） |
| `images/apple-touch-icon.png` | 180×180 | スマホのホーム画面用アイコン |

- 追加する画像はWebP（品質84前後）にし、`width` / `height` を必ず指定する
- Hero画像は `fetchpriority="high"`、Gallery画像は `loading="lazy"` を付ける
- 変換前のPNGはGit履歴（2026-09-10以前のコミット）に残っている

---

## SEO・SNSシェア

- `meta description`、`canonical`、OGP、Twitter Card を設定
- OGP画像は絶対URLで指定する（相対パスだとSNSで表示されない）
- `sitemap.xml` を設置。`robots.txt` はドメイン直下でしか効かないため置かない

---

## アクセシビリティ

- リンクはキーボード操作時（`:focus-visible`）に `--navy` の枠線を表示
- 端末で「動きを減らす」（`prefers-reduced-motion`）が有効なら、全アニメーションを停止し、スクロール表示の要素も最初から表示
- JavaScriptが無効でも全セクションが表示される（`html.js` のときだけ `.reveal` を隠す）

---

## 外部リンク

| リンク | URL |
|--------|-----|
| YouTube | `https://www.youtube.com/@nowko`（要最終確認） |
| X | `https://x.com/nowko_chan` |

未対応の項目は `docs/task.md` で管理する。

---

## 変更履歴

| 日付 | 内容 |
|------|------|
| 2026-03-15 | 初版作成。シンプル・ミニマル方針でHTML生成 |
| 2026-03-15 | なうこのVTuberビジュアルに合わせカラー・コンテンツ全面改訂 |
| 2026-03-15 | ポップかわいい系にリデザイン。Hero 2カラム化、Gallery セクション追加、style.css 分離、パーティクル・リボン等追加。仕様書をコード実装に合わせ更新 |
| 2026-03-15 | SVGファビコン追加（`favicon.svg`）、OGP / Twitter Card メタタグ追加（アイキャッチ: `nauko_stream.png`） |
| 2026-07-12 | CTAセクションにXアカウント（`https://x.com/nowko_chan`）へのリンクを追加 |
| 2026-07-12 | なうこの瞳の色（amber, `#f2a541`）を差し色として追加。構成・レイアウトは変えず、ハッシュタグ・Topics番号・ON AIRドット・猫耳の目・ポートレートリングに配色 |
| 2027-01-01 | リポジトリを `nauko-lp` に一本化し `nauko_lp.html` を廃止。実際の色と合わない変数名（`--pink` 等）を変更、未使用CSSを削除、見出し構造を整理。画像のWebP化、OGP専用画像、SEO、アクセシビリティ対応。YouTubeリンクを `@nauko` から `@nowko` に変更 |
