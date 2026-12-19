# てんぷるモザイク

写真の顔を自動で見つけて、モザイク・ぼかし・塗りつぶし・スタンプ（ニコ・ねこ・くま・てんぷる）で隠せるWebアプリです。
写真は端末の中だけで処理され、どこにも送信されません。

公開URL: https://tk3-hash.github.io/tempru-MZIK/

## 中身

| ファイル | 役割 |
| --- | --- |
| index.html | アプリ本体 |
| lib/face-api-1.7.15.js | 顔検出ライブラリ（face-api, MIT License。TensorFlow.js を含む） |
| model/ssd.json | 顔検出のデータ（約7.5MB） |
| manifest.webmanifest, icons/ | ホーム画面に追加したときの名前とアイコン |
| sw.js | 2回目から通信なしで動くようにするための仕組み |
| lib/LICENSES.txt | 使っているライブラリのライセンス |

## 更新するとき

`sw.js` の `CACHE = 'tenpuru-mosaic-v1'` の数字を上げてください（v2, v3…）。
上げないと、ホーム画面から開いたスマホに古い版が残ることがあります。
