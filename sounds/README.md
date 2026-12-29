# ポモドーロ環境音 配布用ファイル

「毎日ちょっとずつ」のポモドーロ環境音ダウンロード用ファイルです。
各90秒ループ・AAC 128kbps・音量は-16 LUFS前後にそろえています。
つなぎ目はクロスフェード加工で、繰り返しても途切れません。

配布先は study-sites リポジトリの `sounds/` フォルダを想定しています
（アプリは `https://ya-builds.github.io/study-sites/sounds/<ファイル名>` を取得します）。
ファイル一覧とハッシュは `manifest.json` にあります。

| ファイル | 種類 | 原音源 |
|---|---|---|
| rain.m4a | 雨 | Freesound 234317 nick121087（CC0） |
| waves.m4a | 波 | Freesound 457740 innorecords（CC0） |
| wind.m4a | 風 | Freesound 459977 florianreichelt（CC0） |
| stream.m4a | 川のせせらぎ | Freesound 433589 jackthemurray（CC0） |
| forest.m4a | 森の音・鳥のさえずり | Freesound 231537 vkproduktion（CC0） |
| white-noise.m4a | ホワイトノイズ | 合成音 |
| campfire.m4a | 焚き火 | Freesound 508110 ahriik（CC0） |
| cafe.m4a | カフェのざわめき | Freesound 579500 mikemoons（CC0） |
| rainy-cafe.m4a | 雨の日のカフェ | 雨とカフェを混ぜたもの |
| library.m4a | 図書館 | Freesound 620683 xkeril（CC0） |
| lively-cafe.m4a | 賑やかなカフェ | Freesound 509950 talitha5（CC0） |

作成スクリプトは `../make-dist.py` です。原音源は変更していません。
