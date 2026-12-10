# scan-session-manager

> A desktop app that keeps digitization sessions organized: shot lists, automatic file naming and filing, a progress board and reports.

[English](#english) · [日本語](#日本語)

![Demo: scanner pictures are filed and renamed automatically, then approved](docs/demo.gif)

> 🔒 Source code is private. **Available to prospective clients on request.** Contact me through [Magdapio Technology Solutions on GitHub](https://github.com/magdapio-tech).

---

## English

### The problem

Digitizing archives, documents or artworks means hundreds of pictures per day. Operators save files with whatever name the scanner gives, then rename and sort them by hand. Shots get missed, retakes get lost, nobody knows how far a session is, and a wrong name can only be found when someone needs the file.

### The solution

**Scan Session Manager** plans the work before the first scan: a project defines the shot list and the naming convention, a session lists the objects. While scanning, the app watches the scanner's output folder, matches each new picture to the next shot, names it by the convention and files it in the session folder. A board shows what is still to shoot, what waits for review and what is approved; rejected pictures are kept aside and the shot returns to the list. At the end, one click gives a report.

### Features

- **Projects, sessions, objects and shots**, with a per-project shot list
- **Naming conventions** with tokens (`{project}_{item:4}_{shot}_{date}`), validated, with a live example
- **Folder automation:** the inbox is watched; pictures are matched in order, renamed, filed, never overwritten
- **Progress board:** To shoot, Captured, Approved; the next shot is highlighted; filter by object
- **Review:** approve one or all; reject with a reason; retakes are kept in `_retakes` and counted
- **Capture presets:** dpi, colour mode, format, lighting, notes
- **Folder check:** missing files, unlinked pictures and names that break the convention
- **Reports:** a standalone HTML page and a CSV per session
- **Runs offline** and keeps everything on the operator's machine (SQLite and plain folders)
- English and Japanese interface

### Screenshots

| Overview | Project: naming convention and shot list |
|---|---|
| ![Overview](docs/2-overview.png) | ![Project](docs/3-project-naming.png) |

| Session board | Pictures waiting in the inbox |
|---|---|
| ![Board](docs/4-session-board.png) | ![Inbox](docs/6-inbox-waiting.png) |

| After import: filed and renamed | Reject with a reason |
|---|---|
| ![Imported](docs/7-after-import.png) | ![Reject](docs/5-reject-dialog.png) |

| Folder check | Session report (HTML) |
|---|---|
| ![Check](docs/8-folder-check.png) | ![Report](docs/9-report.png) |

| Capture presets | Japanese interface |
|---|---|
| ![Presets](docs/10-presets.png) | ![Japanese](docs/11-session-ja.png) |

_All objects, names and pictures are made up; the "scans" are drawn by the app._

### How it works

```
scanner software ──▶ Inbox folder ──▶ watcher ──▶ next pending shot ──▶ rename by convention
                                                                              │
                          PROJECT/2026-12-09_Box-3/FOL_0003_back.tif ◀────────┘
                                          │
                       SQLite: sessions · objects · shots · activity ──▶ board · report
```

The rules (naming, matching, review, folder check, reports) live in a small library that does not depend on the window, so they are covered by automated tests. The window is Electron with a sandboxed React interface.

### Tech stack

Electron 45 · React 19 · TypeScript · SQLite (`node:sqlite`) · Vite · esbuild · Vitest (27 tests) · Playwright for the screenshots

### My role

Sole developer: workflow design, data model and migrations, naming engine, folder watcher, review flow, reports, interface, tests.

### Need something like this?

I build desktop tools for production workflows: capture and scanning, batch processing, file organization and reporting, with interfaces your operators can use all day. I can adapt this to your naming rules, devices and folders.
**Get in touch:** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

## 日本語

### 課題

アーカイブ資料や文書、美術品のデジタル化では、1日に数百枚を撮影します。スキャナーが付けた名前のまま保存し、あとから手作業で名前を変えて振り分けることになります。撮り漏れや撮り直しが分からなくなり、作業の進み具合も見えず、名前の間違いはそのファイルが必要になるまで気づけません。

### 解決策

**Scan Session Manager** は、最初の1枚を撮る前に作業を計画します。プロジェクトでカット構成と命名規則を決め、セッションで撮影する資料を登録します。撮影中はスキャナーの保存先フォルダを監視し、新しい画像を次のカットに割り当て、命名規則どおりに名前を付けてセッションのフォルダへ振り分けます。ボードには、未撮影・確認待ち・承認済みが並び、却下した画像は別に保管してカットは未撮影に戻ります。終わったらワンクリックでレポートを出力できます。

### 主な機能

- **プロジェクト・セッション・資料・カット**。プロジェクトごとにカット構成を設定
- **命名規則**：トークン（`{project}_{item:4}_{shot}_{date}`）を検証し、例をその場で表示
- **フォルダ自動化**：受信フォルダを監視し、順番に割り当て、名前を付けて振り分け。上書きしません
- **進捗ボード**：未撮影・撮影済み・承認済み。次のカットを強調表示、資料での絞り込み
- **確認作業**：個別またはまとめて承認。理由付きで却下し、撮り直し分は `_retakes` に保管して回数を記録
- **撮影プリセット**：解像度、カラーモード、形式、照明、メモ
- **フォルダ点検**：見つからないファイル、カットに紐づかない画像、命名規則に合わない名前
- **レポート**：セッションごとのHTMLページとCSV
- **オフラインで動作**し、データは操作する端末内（SQLiteと通常のフォルダ）に保存
- 日本語／英語の画面

### 仕組み

命名、割り当て、確認、フォルダ点検、レポートなどのルールは、画面に依存しない小さなライブラリにまとめ、自動テストで確認しています。画面はElectronとサンドボックス化したReactです。

### 技術スタック

Electron 45 · React 19 · TypeScript · SQLite（`node:sqlite`） · Vite · esbuild · Vitest（27件） · スクリーンショットはPlaywright

### 担当

ワークフロー設計、データモデルとマイグレーション、命名エンジン、フォルダ監視、確認フロー、レポート、画面、テストをすべて一人で担当。

### お問い合わせ

撮影・スキャン、バッチ処理、ファイル整理、レポートなど、制作現場のデスクトップツールを、操作する方が一日使える画面まで含めて開発します。命名規則、機器、フォルダ構成に合わせてカスタマイズ可能です。
**ご連絡はこちら：** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

© 2026 Jay Arre Toque. All rights reserved. See [LICENSE](LICENSE).
