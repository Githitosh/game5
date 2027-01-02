# 駅データの出典とライセンス

`index.html` に入っている駅の一覧（`ST_DATA`、`ST_SOON`、`ST_LINES`）は、次のデータを加工して作成しました。国土交通省などの提供元が、このアプリを保証・推奨するものではありません。

## 駅名・路線

- 国土交通省「国土数値情報（鉄道データ）」2025年度版（N02-25、2025年12月31日時点）
  https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N02-2025.html
- ライセンス：CC BY 4.0　https://creativecommons.org/licenses/by/4.0/
- 取得元：上のデータを整形して公開している次の2つ。両方の駅名と路線が一致することを確かめて使いました。
  - https://github.com/takumi-dev/jp-station-data （17c91b0）
  - https://github.com/mwalker/japan-railway-stations （8312667）
- 加工の内容：事業者名と路線名を、ふだん使われる呼び名に直しました。廃止・開業・改称の反映は README に書いています。

## 都道府県

- 国土交通省「国土数値情報（行政区域データ）」をスマートニュース メディア研究所が加工したもの（https://github.com/smartnews-smri/japan-topography ）をもとに、jp-station-data が推定した値です。すずかけ台駅だけ、所在地に合わせて東京都に直しました。

## 読み

- Wikidata（CC0）　https://www.wikidata.org/ （japan-railway-stations、jp-station-data 経由）
- TrainLCD StationAPI　https://github.com/TrainLCD/StationAPI （MIT License、下記）
- 一部は手で補いました。

### TrainLCD StationAPI のライセンス

MIT License

Copyright (c) TinyKitten

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
