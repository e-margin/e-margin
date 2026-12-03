# portfolio（E-margin / 武田昌之 個人ポートフォリオ）

## ホスティング・ドメインに関する前提

- **本番URL: `https://e-margin.jp/`**（Vercel で配信）
- ホスティングは Vercel のみ
- 以前 `https://e-margin.github.io/e-margin/` で配信していたが、これは**ドメイン取得前の過渡的な配信**で、現在は役目を終えている
- 今後 `github.io` 系のURLは**本番URLとして考慮しない**。sitemap・外部サービス登録（Chrome ウェブストア等）・OG情報・SEO関連すべて `e-margin.jp` ベースで扱うこと
- Chrome ウェブストア等に過去 `github.io` 版URLを提出しているものがあれば、`e-margin.jp` 版URLへの差し替えが望ましい

## 公開範囲のルール

- このリポジトリは**個人の公開ポートフォリオ**。社内成果物（会社業務として作ったもの）は載せない
- 社内案件のプラポリ・拡張機能・ドキュメント等は個人の公開物として扱わないこと
- 判別が付かないコンテンツを追加する場合はユーザーに確認する

## 構成メモ

- トップ: `index.html`（`#hero` / `#about` / `#works`(Creative) / `#tools` / `#services` / `#extensions` / `#skills` / `#connect`）
- 拡張機能プラポリ: `extensions/<拡張機能ディレクトリ>/privacy-policy.html`
  - 公開URL例: `https://e-margin.jp/extensions/qr-scanner-extension/privacy-policy.html`
  - 各プラポリは `<meta name="robots" content="noindex">` を付け、sitemap には載せない
- `sitemap.xml` は本番ドメイン（`e-margin.jp`）基準で管理する
- Google Analytics (GA4): `G-MF77RPX1ZW` を `index.html` で設定済み
