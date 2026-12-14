# Live Timestamp Terminal

タイムゾーン・日時フォーマットを選べる、オフライン対応のタイムスタンプツールです。

公開ページ: https://tatsukin910-beep.github.io/live-timestamp-terminal/

## 機能

- スマホ／PCレスポンシブUI、ライト／ダーク／端末設定テーマ
- JST、UTC、端末の現地時刻の切り替え
- 24時間、12時間、ISO 8601、DateTime、日本語、Unix秒など8形式
- Prefix付きコピー、一括コピー、クリップボード通知
- 履歴20件の再コピー・編集・個別削除、TXT保存
- 指定日時の変換、URLパラメータによる設定共有
- PWAインストール、Service Workerによるオフライン利用
- キーボード: `C` コピー、`B` 一括、`Esc` 全消去、`Ctrl + Enter` 変換、`?` ヘルプ
- UI言語切替: 日本語 / English。言語設定はURL共有とLocal Storageに保存

## URL共有

現在の設定は `format`、`prefix`、`zone`、`theme` としてURLに保存できます。

例: `?format=iso&prefix=deploy&zone=UTC&theme=dark`

## Language / 言語

画面右上の言語セレクターから日本語とEnglishを切り替えられます。共有URLには `lang=ja` または `lang=en` が含まれます。

## ローカル確認

```bash
python -m http.server 8080
```

`http://127.0.0.1:8080/` を開いてください。PWAとClipboard APIはHTTPSまたはlocalhostで利用できます。

## デプロイ

`main`へのpushでGitHub ActionsがGitHub Pagesへデプロイします。Settings → Pages → SourceはGitHub Actionsにしてください。

## Google Search Console

- 対象: [公開トップページ](https://tatsukin910-beep.github.io/live-timestamp-terminal/)
- 所有権確認: 完了（HTMLファイル方式）
- URL検査: 合格
- Google インデックス: 登録済み（サイト管理者による確認）

## License

MIT

