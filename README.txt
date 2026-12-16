海況マップ PWA v1.0（iPhone用）

【GitHub Pages公開】
1. GitHubで新規Publicリポジトリ marine-map を作成（既存の職人ツールBOXとは別）。
2. ZIPを解凍し、index.html、app.js、manifest.webmanifest、service-worker.js、icon.png の5ファイルをルートへアップロード（README.txtは任意）。
3. Settings → Pages → Deploy from a branch → main、/(root) → Save。
4. 公開URLをSafariで開き、共有 → ホーム画面に追加。初回はオンライン起動してください。

【操作】
海域を移動、レイヤー・予報モデル・開始日と終了日を選び「この海域のデータを取得」を押します。期間は1〜7日間、約90日前から7日先の範囲（実際はモデルの対応期間に依存）。時刻スライダー・再生・刻み15/30/60分・速度で閲覧できます。正時以外は時間補間。提供モデルによっては元データ自体も補間されています。
地図をタップして地点を選択し、地点の予報を取得、名前を入力して「登録」。モデル比較では同じ地点・同じ時刻で利用可能なモデルを比較します。登録地点はバックアップと復元が可能です。

【データ・制約】
Open-Meteo の無料非商用APIを使用。気象：気象庁 MSM/GSM、ECMWF IFS、NOAA GFS、DWD ICON。波浪：ECMWF WAM、NOAA GFS Wave、Météo-France MFWAM、DWD GWAM。うねりはWAMを除く3モデル。海流：Météo-France SMOC、海水温：Open-Meteo 自動選択。各モデルの欠測・予報期間・格子間隔は異なります。気象庁波浪GPVの直接取得は未対応で、気象庁公式海上予報・波浪情報へのリンクを設置しています。
地図は国土地理院の淡色地図（出典表示あり）。取得した20〜28地点のモデル格子値を描画し、連続的な面的補間は行いません。ズームしても元のモデル精度は向上しません。地点別データはモデルの実際の格子座標を表示します。方向の矢印は進行方向です。
過去データもモデル値であり実測ではありません。出船・航行の判断には気象庁公式の警報予報と船長の判断を優先してください。
地点名は端末内に保存し、データ取得の際は座標が提供元に送信されます。ネットが必要な機能：地図・最新予報。直近の取得済みデータ5件は同じ取得条件で再読込可能な場合があります。オフライン起動はPWAキャッシュに依存します。ストレージ消去等に備え、登録地点をバックアップしてください。

【データ出典】
https://open-meteo.com/en/docs/marine-weather-api
https://open-meteo.com/en/docs
https://maps.gsi.go.jp/development/ichiran.html
https://www.jma.go.jp/bosai/map.html?contents=seawarning
