# lp_temp

lp_service_temp

## Astro.js 環境

このプロジェクトは [Astro](https://astro.build) で構築されています。

### 必要環境

- **Node.js**: `18.14.1` 以上（推奨: `20` または `22`）
  - 現在 `18.12` の場合は `nvm use` または [nodejs.org](https://nodejs.org/) からアップグレードしてください。
  - nvm 利用時: `.nvmrc` があるので `nvm use` で Node 20 に切り替えられます。

### セットアップ

```bash
npm install
# Node が 18.12 の場合は: npm install --ignore-engines
```

### 開発

```bash
npm run dev
```

開発サーバーは `http://localhost:4321` で起動します。

### ビルド・プレビュー

```bash
npm run build    # 本番ビルド
npm run preview  # ビルド結果のプレビュー
```

### プロジェクト構成

- `src/pages/` — ページ（ファイルベースルーティング）
- `public/` — 静的アセット
- `astro.config.mjs` — Astro の設定
