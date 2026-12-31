# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

AI VTuber **なうこ** のランディングページ。GitHub Pages でホスティング。
URL: `https://nowkoai.github.io/nauko-lp/`

## ファイル構成

- `index.html` — ページ本体（唯一のHTML。複製は作らない）
- `style.css` — 全スタイル（ビルド不要、素のCSS）
- `favicon.svg` / `sitemap.xml`
- `images/` — 表示用WebP、`ogp.jpg`（SNSシェア用）、`apple-touch-icon.png`
- `docs/spec.md` — 仕様書（コード変更時は合わせて更新する）
- `docs/task.md` — タスク管理ドキュメント

## 行動指針

ユーザーの入力が曖昧な場合は AskUserQuestion ツールを積極的に使ってください。

## 重要なルール

**画像はWebPで追加する。** `width` / `height` を指定し、Hero以外は `loading="lazy"` を付ける。

**OGP画像URLは絶対URLにする。** `https://nowkoai.github.io/nauko-lp/images/...` の形式で指定。相対パスではSNS・iMessageのプレビューで画像が表示されない。

**ビルド不要。** HTMLファイルをブラウザで直接開いてプレビュー可能。`main` ブランチにプッシュすると自動デプロイされる。

## デザインシステム

カラーは `style.css` の `:root` にCSS変数で定義。主な色は `--blue`（`#4f8eff`）、`--sky`（`#a8cfff`）、`--navy`、差し色の `--amber`。主要フォント：**Zen Maru Gothic**（見出し・UI）、**Noto Sans JP**（本文）、**Space Mono**（ラベル・コード系）。

## デプロイ

```bash
git add -A
git commit -m "..."
git push origin main
```

`main` ブランチのルートから配信。プッシュ後1〜2分で反映される。
