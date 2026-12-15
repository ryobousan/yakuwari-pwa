# 役割分担PWA（yakuwari-pwa）— Claude と Claude Code の共通メモ

このファイルが、チャットの **Claude** と **Claude Code** の両方が従う唯一の取り決めです。
決め事が変わったら、このファイルを書き換えてから作業します（片方だけの決め事は作らない）。

- 公開ページ: https://ryobousan.github.io/yakuwari-pwa/
- このメモ（最新）: https://raw.githubusercontent.com/ryobousan/yakuwari-pwa/main/AGENTS.md
- 最新の index.html: https://raw.githubusercontent.com/ryobousan/yakuwari-pwa/main/index.html
- 最新の sw.js: https://raw.githubusercontent.com/ryobousan/yakuwari-pwa/main/sw.js
- 経緯と現在の版: 同じフォルダの `申送り事項_*.md`（いちばん新しい日付のもの）

## 1. 役割

| だれ | やること |
|---|---|
| あなた | 直したい点を Claude に伝える。できた zip を Claude Code に渡す。公開後にスマホで確認する |
| Claude（チャット） | 中身（index.html の文言・並び）を相談して作り、zip にして渡す |
| Claude Code | zip を最新版と比べて取り込み、VERSION を確かめて GitHub に push し、公開ページへの反映を確認する |

## 2. 決定事項（勝手に戻さない）

変えるときは、あなたの指示を受けてからこの表を書き換える。

| 決定日 | 内容 |
|---|---|
| 2026-12-12 | 出品は翌週月曜の夜。土日はスクリプト作り |
| 2026-12-12 | サムネ・画像は **Gemini（ナノバナナ3）** が作る |
| 2026-12-12 | **Antigravity は画像・動画を作らない**（トークン節約のため） |
| 2026-12-13 | SNS の反応分析は土日に Claude と行う |
| 2026-12-15 | デモ動画の編集・GIF/MP4 への変換も **Gemini（Flowなど）**。Gemini は PC のフォルダに保存できないので、media への保存はあなたが行う |
| 2026-12-10 | 会社の図面・データは使わない（デモはダミーの住宅図面） |

## 3. Claude（チャット）が zip を作るときのルール

1. **必ず最新版を元にする。** 作業の前に上の URL から `AGENTS.md`・`index.html`・`sw.js` を読み直す。会話の中に残っている古い版を元にしない。
2. `sw.js` の `VERSION` は **今の番号＋1**（例: `v8-…` → `v9-YYYY-MM-DD`）にする。日付だけ変えて番号を据え置かない。
3. `index.html` の `UPDATED` をその日の日付にする。
4. 2節の決定事項と食い違う内容にしない。変えたいときは、その旨を zip と一緒にはっきり書く。
5. zip の中身は `yakuwari-pwa/` フォルダに index.html / manifest.json / sw.js / icon-192.png / icon-512.png。添える指示ファイル名は ASCII（例: `README_for_ClaudeCode.txt`）にする（日本語名は zip で文字化けする）。
6. 何を変えたかを箇条書きで添える。

## 4. Claude Code が取り込むときのルール

1. 作業フォルダは `C:\dev\00＿PWA出品\yakuwari-pwa`（GitHub `ryobousan/yakuwari-pwa`、main ブランチのルートを Pages で公開）。
2. zip を展開し、公開中の最新版と比べる。**古い版が元になっていて、決定事項や前回の変更が戻る場合は、そのまま入れず、差分を示してあなたに確認する。**
3. `VERSION` の番号が上がっていなければ上げる。
4. push の後、公開ページの index.html・sw.js が手元と一致するまで確認する。
5. 決め事が変わったら、この AGENTS.md の2節と `申送り事項_*.md` を更新して一緒に push する。
6. 公開リポジトリなので、実物件名・顧客名・個人情報・認証情報は入れない。
