# Waraya Haruki

## About

- ZEN大学 知能情報社会学部 2年
- TypeScript を中心に Web アプリを開発しています
- 学生エンジニアサークル WINC でチーム開発（Next.js）に参加しています
- 個人開発では、日常で自分が実際に使う道具を作っています

## Projects

### [agent-kakeibo-viewer](https://github.com/Haruu315/agent-kakeibo-viewer) — AIエージェント前提の家計簿システム
[オンラインデモを試す](https://haruu315.github.io/agent-kakeibo-viewer/)

人間は「数え方のルール（正本）」を書き、AIエージェントが明細の取得・照合・重複排除・引き落とし予測を運用し、アプリは閲覧に徹する個人用家計簿 Web アプリです（Node.js / 外部依存ゼロ / モバイル PWA）。
- 設計のポイント：複数の決済手段で同じ取引が二重計上される問題に対し、「1つの支払い経路につき採用する情報源（持ち主）は1つだけ」の原則を台帳ロジックへ落とし込みました。

### 片道GO！旅行検索アプリ（公開準備中）
<!-- TODO: リポジトリ公開後に URL を差し替え（例: https://github.com/Haruu315/<repo-name>） -->

トヨタレンタカー「片道GO！」の掲載車両から、出発地・日程・予算・乗りたい車種で旅行経路を逆算検索できる非公式 Web アプリです（TypeScript / React / Express / SQLite）。
- 設計のポイント：最大5台の乗り継ぎを時間・距離制約付きで探索する純粋ロジックと取得基盤・UI を分離し、公式に記載のない情報は推測で埋めず「要確認」と明示する設計にしました。

### [doubles-scoresheet](https://github.com/Haruu315/doubles-scoresheet) — バドミントン・ダブルス用スコアシート

バドミントン・ダブルスの試合経過をブラウザ上で記録できるスコアシートアプリです。
- 設計のポイント：自分の競技経験をもとに、試合中に迷わず素早く入力できる画面構成と操作手順を優先して作りました。

### [winc1980/phase3-teamA](https://github.com/winc1980/phase3-teamA) — WINC チーム開発

学生エンジニアサークル WINC で取り組んでいるチーム開発プロジェクトです（Next.js / TypeScript）。
- 設計のポイント：複数人での機能分担・PR レビューを通じて、仕様のすり合わせと読みやすいコードの共有を意識して進めています。

<details>
<summary>その他の小規模リポジトリ</summary>

- [Asset-formation](https://github.com/Haruu315/Asset-formation)（[デモ](https://haruu315.github.io/Asset-formation/)）：積立投資シミュレーター（React / Vite / Tailwind CSS）

</details>

## Tech Stack

- **Languages**：TypeScript / JavaScript / HTML / CSS
- **Frontend & Backend**：React / Next.js / Vite / Node.js / Express
- **Data & Testing**：SQLite / Vitest / Playwright / Git
