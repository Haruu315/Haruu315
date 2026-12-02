# Waraya Haruki

**ZEN大学 知能情報社会学部 2年** · TypeScript / Web Application Developer

[![GitHub](https://img.shields.io/badge/GitHub-Haruu315-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/Haruu315)
[![Live Demos](https://img.shields.io/badge/Live_Demos-2_Apps-1F6FEB?style=flat-square&logo=githubpages&logoColor=white)](#projects)

---

## About

- ZEN大学 知能情報社会学部 2年
- TypeScript を中心に Web アプリを開発しています
- 学生エンジニアサークル WINC でチーム開発（Next.js）に参加しています
- 個人開発では、日常で自分が実際に使う道具を作っています

---

## Projects

### [agent-kakeibo-viewer](https://github.com/Haruu315/agent-kakeibo-viewer) — AIエージェント前提の家計簿システム

[![オンラインデモを試す](https://img.shields.io/badge/%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E3%83%87%E3%83%A2%E3%82%92%E8%A9%A6%E3%81%99-1F6FEB?style=flat-square&logo=githubpages&logoColor=white)](https://haruu315.github.io/agent-kakeibo-viewer/)
[![Repository](https://img.shields.io/badge/Repository-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/Haruu315/agent-kakeibo-viewer)
`Node.js` `外部依存ゼロ` `モバイル PWA`

人間は「数え方のルール（正本）」を書き、AIエージェントが明細の取得・照合・重複排除・引き落とし予測を運用し、アプリは閲覧に徹する個人用家計簿 Web アプリです（Node.js / 外部依存ゼロ / モバイル PWA）。

> **設計のポイント**  
> 複数の決済手段で同じ取引が二重計上される問題に対し、「1つの支払い経路につき採用する情報源（持ち主）は1つだけ」の原則を台帳ロジックへ落とし込みました。

---

### [片道GO！旅行検索アプリ](https://github.com/Haruu315/katamichi-trip-planner)

[![オンラインデモを試す](https://img.shields.io/badge/%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E3%83%87%E3%83%A2%E3%82%92%E8%A9%A6%E3%81%99-1F6FEB?style=flat-square&logo=githubpages&logoColor=white)](https://haruu315.github.io/katamichi-trip-planner/)
[![Repository](https://img.shields.io/badge/Repository-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/Haruu315/katamichi-trip-planner)
`TypeScript` `React` `Express` `SQLite`

トヨタレンタカー「片道GO！」の掲載車両から、出発地・日程・予算・乗りたい車種で旅行経路を逆算検索できる非公式 Web アプリです（TypeScript / React / Express / SQLite）。

> **設計のポイント**  
> 最大5台の乗り継ぎを時間・距離制約付きで探索する純粋ロジックと取得基盤・UI を分離し、公式に記載のない情報は推測で埋めず「要確認」と明示する設計にしました。

---

### [doubles-scoresheet](https://github.com/Haruu315/doubles-scoresheet) — バドミントン・ダブルス用スコアシート

[![Repository](https://img.shields.io/badge/Repository-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/Haruu315/doubles-scoresheet)

バドミントン・ダブルスの試合経過をブラウザ上で記録できるスコアシートアプリです。

> **設計のポイント**  
> 自分の競技経験をもとに、試合中に迷わず素早く入力できる画面構成と操作手順を優先して作りました。

---

### [winc1980/phase3-teamA](https://github.com/winc1980/phase3-teamA) — WINC チーム開発

[![Repository](https://img.shields.io/badge/Repository-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/winc1980/phase3-teamA)
`Next.js` `TypeScript`

学生エンジニアサークル WINC で取り組んでいるチーム開発プロジェクトです（Next.js / TypeScript）。

> **設計のポイント**  
> 複数人での機能分担・PR レビューを通じて、仕様のすり合わせと読みやすいコードの共有を意識して進めています。

<br>

<details>
<summary>その他の小規模リポジトリ</summary>

- [Asset-formation](https://github.com/Haruu315/Asset-formation)（[デモ](https://haruu315.github.io/Asset-formation/)）：積立投資シミュレーター（React / Vite / Tailwind CSS）

</details>

---

## Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)

**Frontend & Backend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-24292F?style=flat-square&logo=express&logoColor=white)

**Data & Testing**

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
