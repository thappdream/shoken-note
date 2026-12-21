# 児童所見作成ノート

小学校の担任が、児童ごとの日々の気づき（キーワード・エピソード）を記録し、
通知表の所見（1〜3学期・年間）と、指導要録「総合所見及び指導上参考となる諸事項」を
AIで下書きするための1ファイルのWebアプリ。

## 利用者
- 小学校の日本語指導担当教員。画面の文言は、やさしく丁寧な日本語にする。
- 学校のタブレット・PCのブラウザで使う。スマホ幅（約400px）でも崩れないこと。

## ファイル構成
- `index.html` … HTML・CSS・JavaScript をすべて1ファイルに入れている。外部ライブラリなし（Google Fonts のみ）。

## データ
- ブラウザの localStorage に保存（キー: `shoken-note-v1`）。サーバーには送らない。
- 構造: `{ students:[{id,no,name}], memos:[{id,sid,date,tag,text}], drafts:{"<sid>_<年度>_<1|2|3|all|yoroku>": {text,easy,extra,updated}}, settings:{...}, lastBackup }`
- 年度（4月はじまり）は画面上の「年度」で切りかえる（`curSY`、`setSY()`）。選んだ年度は `shoken-note-v1:sy` に覚える。今年度は `nowSY`。記録・所見・要録は年度ごとに分かれて見える（児童の名簿は年度で分けていない）。
- バックアップは JSON ファイルの書き出し・読みこみ。CSV で所見の一覧を書き出せる。

## AI での文章づくり
- claude.ai の Artifact 上で動くことを前提に、`window.claude.use("sample")` で Claude を呼んでいる。
- ファイルの保存には `window.claude.use("downloads")` を使う。
- Artifact の外（GitHub Pages・ホーム画面のアプリ・ローカル）では AI を直接呼べない（`hasAI()` が false）。そのときは同じ指示文をクリップボードにコピーし（`showManual()`）、先生が claude.ai のチャットに貼って、答えを「claude.ai の答えを貼りつける」欄に貼ると `applyPaste()` で所見の欄に入る。`parseOut()` は前おき・```・** を取りのぞく。
- ファイルの保存（バックアップ・CSV）は、Artifact の外ではブラウザのふつうのダウンロード（`downloadFile()`）で保存する。

## 公開
- GitHub Pages（https://thappdream.github.io/shoken-note/ 、`main` ブランチのルート）。`git push` すると更新される。
- PDF などの資料は `.gitignore` で外している。
- 無料の GitHub Pages なので、サイトはだれでも開ける。`<meta name="robots" content="noindex,nofollow">` で検索に出ないようにしている（児童の記録はサイトには入らない）。

## スマホアプリとして（PWA）
- `manifest.webmanifest`・`icons/`・`sw.js` で「ホーム画面に追加」して使える。`sw.js` は画面をネット優先・オフライン時はキャッシュ、アイコンとフォントはキャッシュ優先。
- アイコンや manifest を変えたときは、`sw.js` の `CACHE` の名前（例：`shoken-note-v2`）も変える（変えないと古いものが残る）。
- ホーム画面から開いたとき（`isStandalone()`）は、バックアップ・CSV を「共有」（`shareOrDownload()`）で保存する。
- iPhone・iPad では、ホーム画面のアプリと Safari の localStorage が別。引きつぎはバックアップの読みこみで行う。
- AI には児童の名前を送らない。送るのは、チェックした記録・学年・先生のひとこと・作成ずみの所見だけ。

## 主な関数
- `statusOf()` … 記録の件数と場面のかたよりから「少ない／もう少し／十分」を判定
- `renderOverview()` … 児童カードの一覧
- `renderSheet()` … 児童ごとの記録と文章づくりの画面
- `buildTsuuchiPrompt()` … 通知表の所見（です・ます調）のプロンプト
- `buildYorokuPrompt()` … 指導要録の総合所見（常体・簡潔・客観的）のプロンプト