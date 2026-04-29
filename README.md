# AE X Tool HTML v0.1

A〜EのX運用管理ツールを、GitHub Pagesに載せやすい静的HTML版へ移植したものです。

## ファイル構成

- `index.html`
- `style.css`
- `app.js`
- `default_accounts.json`（確認用。アプリ本体は app.js 内の初期値も持っています）

## 使い方

1. GitHub Pagesにこのフォルダの中身を置く
2. iPhoneやPCのブラウザで `index.html` を開く
3. 「データ」タブで、Python版 v2.2 のバックアップJSONを貼って読み込む
4. 以後はブラウザ内の localStorage に保存されます

## データ移行

Python版で「データ → バックアップJSON」を作成し、HTML版の「データ → 読み込み」に貼り付けます。

HTML版から別端末へ移す場合も、「データ → バックアップJSONを作る」または「JSONをダウンロード」を使ってください。

## 注意

- このHTML版はWeb検索をしません。
- フォロー候補は、ChatGPTへ貼る検索依頼文を作る方式です。
- Xへの自動投稿・予約投稿は行いません。
- データはブラウザの localStorage に保存されます。ブラウザのデータ削除で消えるため、定期的にバックアップJSONを保存してください。
