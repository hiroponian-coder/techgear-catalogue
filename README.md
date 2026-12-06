# techgear-catalogue: BtoB 製品カタログサイト（デモ）

**架空のFA機器メーカー「TechGear Solutions」のカタログサイトです。実在の企業・製品とは関係ありません。** 画面の下には常に「デモサイト」の帯が出ます。

制作：ミハトWEB制作

- 公開URL: https://techgear-catalogue.vercel.app/
- 技術: Next.js 16（App Router）/ React 19 / TypeScript / Tailwind CSS 4
- 内容: トップ、製品一覧（カテゴリーで絞り込み）、製品詳細、会社案内、お問い合わせ（画面のみ・送信はしません）の7ページ。製品データは `src/data/products.json`（架空の6製品）です。

## 動かし方

```bash
npm install
npm run dev
```

ブラウザで http://localhost:3001 を開きます。公開用のビルドは `npm run build` です。

製品を足すときは `src/data/products.json` に1件足します。

**English summary**

A demo B2B product catalogue site built with Next.js 16 (App Router), React 19, TypeScript and Tailwind CSS 4. The company and products are fictional; a "demo site" bar is always shown. It has a top page, a product list filtered by category, product detail pages, a company page and a contact page (UI only; the form does not send anything). Product data lives in a JSON file (`src/data/products.json`, 6 fictional products).

- Live demo: https://techgear-catalogue.vercel.app/
- Run locally: `npm install` then `npm run dev` (http://localhost:3001)
