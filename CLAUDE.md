# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git運用ルール

- コードに変更を加えたら、その都度コミットしGitHubにプッシュすること。変更を溜め込んでまとめてプッシュしない。
- コミットメッセージは変更内容が分かるように簡潔に記述する。
- プッシュ前に `git status` / `git diff` で変更内容を確認する。
- force pushやhookのスキップなど破壊的な操作は、ユーザーの明示的な許可がない限り行わない。

## デプロイ先

https://junkitoyama-create.github.io/task-board/

- `main` ブランチへの push をトリガーに GitHub Actions (`.github/workflows/deploy.yml`) が自動でビルド・デプロイする。
- リポジトリ名がパスに含まれるため、`vite.config.js` の `base` は `/task-board/` に設定している。

## 技術スタック

- React 19 + Vite (プレーンな `react` テンプレート、TypeScriptなし)
- Lint: oxlint (`npm run lint`)
- 状態管理はReactの `useState` / `useEffect` のみ。外部の状態管理ライブラリは未導入。
- データ永続化はブラウザの `localStorage`(`src/App.jsx` の `STORAGE_KEY`)。バックエンド/DBは存在しない。

### よく使うコマンド

```
npm install     # 依存関係インストール
npm run dev     # 開発サーバー起動 (http://localhost:5173/)
npm run build   # 本番ビルド (distに出力)
npm run preview # ビルド結果をローカルでプレビュー
npm run lint    # oxlintによるlint
```

## コンポーネントの命名規約

- コンポーネントファイルは `PascalCase.jsx`(例: `App.jsx`)。1ファイル1コンポーネントを基本とする。
- 対応するスタイルは同名の `.css` ファイルを同じディレクトリに置く(例: `App.jsx` ↔ `App.css`)。
- CSSクラス名は `kebab-case`(例: `task-form`, `delete-button`)。状態を表すクラスは要素本体のクラスに追加する形にする(例: `task` + `completed`)。
- イベントハンドラは `handleXxx`(フォーム送信など)、状態変更を行う関数は `動詞+対象` の関数名(例: `toggleTask`, `deleteTask`)にする。
