# Live Timestamp Terminal

タイムゾーン・日時フォーマットを選べる、オフライン対応のタイムスタンプツールです。

## タイムスタンプの使い方 / Timestamp guide

無料で使えるタイムスタンプツールです。現在時刻や入力した日時をJST・UTC・世界各地のタイムゾーンで確認し、時刻記録、開発ログ、研究メモなどにコピーできます。

1. タイムゾーンと表示形式を選びます。
2. 現在時刻をコピーするか、日時を入力して世界各地の時刻に変換します。
3. 結果をテキストとしてコピーしたり、TXTで保存したり、共有URLを作成したりできます。

**キーボード操作:** `C`で現在時刻をコピー、`B`で複数形式を一括コピー、`Ctrl + Enter`で日時を変換します。`Esc`でコピー履歴を消去します。

**無料で使えますか？** はい。ブラウザーで無料で利用できます。インストール対応ブラウザーではPWAとして追加でき、TXT保存やコピーも利用できます。

### Timestamp guide (English)

This free timestamp tool shows the current time or a date you enter in JST, UTC, and time zones around the world. Copy results for timestamp records, development logs, and research notes.

Choose a time zone and format, then copy the live time or convert an entered date across cities. Copy the results as text, save them as a TXT file, or share a URL.

**Keyboard:** Press `C` to copy the current time, `B` to copy all formats, or `Ctrl + Enter` to convert a date. Press `Esc` to clear copy history.

公開ページ: https://tatsukin910-beep.github.io/live-timestamp-terminal/

## こんなときに便利 / Use cases

- **海外チームとの会議調整** — 東京・ロンドン・ニューヨークなど複数都市の時刻を並べて確認し、同じ結果を共有できます。
- **開発ログや研究メモ** — ISO 8601またはUnix秒のタイムスタンプをコピーして、記録やデバッグに使えます。
- **移動中やネットワークのない場所** — インストール後はオフラインでも時計と保存済み機能を利用できます。

- **Schedule across time zones** — Compare Tokyo, London, New York, and other cities, then share the same conversion.
- **Logs and research notes** — Copy ISO 8601 or Unix timestamps for debugging and records.
- **Travel and offline use** — Install the app for quick access when connectivity is limited.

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

## 世界時刻 / World time

- 「現地時刻（自動）」では端末の時計とタイムゾーンに追従します。端末側でタイムゾーンの自動設定が有効なら、旅行先で設定が切り替わったときも表示に反映されます。
- JST・UTCのほか、ブラウザーが対応する各地域のタイムゾーンを選択できます。夏時間は指定した日時に応じて反映されます。
- 指定日時の入力は端末の現地時刻として扱い、選択した地域の時刻へ変換します。
- 言語の「自動」は端末の優先言語から日本語または英語を選びます。対応する優先言語がなければ、東京のタイムゾーンでは日本語、それ以外では英語を使います。位置情報の許可は不要です。

Select **Local (auto)** to follow the device clock and time zone, or choose a destination time zone. Enter a date and time in your device time zone to convert it to the selected zone. **Auto** language uses device preferences and supports Japanese and English.

## URL共有

現在の設定は `format`、`prefix`、`zone`、`theme`、`lang` としてURLに保存できます。

例: `?format=iso&prefix=deploy&zone=UTC&theme=dark`

## Language / 言語

画面右上の言語セレクターから日本語とEnglishを切り替えられます。共有URLには `lang=auto`、`lang=ja`、または `lang=en` が含まれます。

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

