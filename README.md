# 今日のコーデ - デプロイ手順

## ファイル構成
```
outfit-pwa/
├── index.html       ← メインアプリ
├── manifest.json    ← PWA設定
├── sw.js            ← Service Worker（オフライン対応）
├── vercel.json      ← Vercel設定
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

---

## GitHub にアップロード

1. [github.com](https://github.com) でアカウント作成（または既存アカウントでログイン）
2. 「New repository」→ 名前を `outfit-app` などにして作成（Publicでいい）
3. 「Upload files」からこのフォルダの中身を**全部**ドラッグ＆ドロップ
4. 「Commit changes」をクリック

---

## Vercel にデプロイ

1. [vercel.com](https://vercel.com) にGitHubアカウントでログイン
2. 「Add New Project」→ 先ほど作ったリポジトリを選択
3. 設定は全部デフォルトでOK → 「Deploy」
4. デプロイ完了後、`https://outfit-app-xxx.vercel.app` のようなURLが発行される

---

## iPhoneのホーム画面に追加

1. iPhoneのSafariで上記URLを開く
2. 下の共有ボタン（四角に↑）をタップ
3. 「ホーム画面に追加」を選択
4. 名前はそのまま「今日のコーデ」→「追加」

これでアプリアイコンがホーム画面に追加され、タップするとフルスクリーンで起動します。

---

## 更新したいとき

index.html を編集して GitHub にアップロードし直すと、Vercel が自動で再デプロイします。
