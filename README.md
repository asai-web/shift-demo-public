# シフト管理AIエージェント デモ（パスワード保護版）

顧客向けに共有する操作可能デモ。GitHub Pagesで公開され、開く際にパスワード入力が必要です。

## 概要

- `index.html`: staticrypt で AES-256 暗号化されたデモページ（パスワード入力→復号で表示）
- コンテンツは完全にクライアント側で復号、サーバー通信なし

## 元ファイルとの対応

- ソース: `bubble-harness/docs/projects/shift-agent/demo.html`
- 暗号化ツール: [staticrypt](https://github.com/robinmoisson/staticrypt)

## 公開手順（GitHub Pages）

1. GitHub で新規リポジトリ作成（public でOK、コンテンツは暗号化済）
2. このディレクトリからリモート追加して push
3. リポジトリ Settings → Pages → Source に `main` branch を指定
4. 公開URLを顧客に共有（パスワードは別チャネルで）

## セキュリティ

- AES-256 GCM による暗号化、PBKDF2 (600,000 iterations) で鍵導出
- パスワードはソースに存在しない
- URLが漏洩してもパスワードなしでは復号不可
