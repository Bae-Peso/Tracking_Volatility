# 予報変動トラッカー (Tracking Volatility)

[한국어](README.md) | [English](README.en.md) | **日本語**

**「14日前の天気予報は、どこまで信じられるのか？」** を確かめるためのセルフホスト型ツールです。
同じ日付の予報が14日前から当日までどう変わったかを毎日記録し、0〜1のスコアで比べます。

> 企画・データの持ち方・スコアの計算式は自分で考え、コードの作成には生成AIを使いました。

<img width="2306" height="1327" alt="画面" src="https://github.com/user-attachments/assets/32da26bd-03be-4aa3-a4a9-5d7eeb0c3a5c" />

(データが貯まる前の画面です)

## できること

- 世界24都市の15日予報を、各都市の現地22時に毎日自動で記録
- 「n日前(1〜14)の予報が、当日の予報とどれだけ違ったか」をスコア化
- カレンダー・グラフで日・週・月・年ごとに比較(日本語・韓国語・英語)

## 技術

Python(収集は標準ライブラリのみ) / Flask / SQLite / Docker Compose / Open-Meteo API / 自宅サーバー(Ubuntu)で常時稼働 / テスト約70件

## 工夫したこと

- **スコアの項目を「人が受ける影響」で分けた**: 気温・体感温度・降水確率・降水量・天気の5項目。同じ外れを二重に減点しないようにした
- **天気の重みをデータで決め直した**: 天気コードの数字の差では体感とずれたため、24都市・28日分のデータから「移動・安全への影響」を0〜1で決めた(例: 霧は弱い雨より大きい)。値は暫定で、データが増えたら見直す
- **都市ごとに現地時刻で収集**: 全都市を同時刻に取ると「当日の予報」の意味が都市ごとにずれるため

計算式の詳細は [docs/SCORING.jp.md](docs/SCORING.jp.md)、設計の経緯は [PLAN.md](PLAN.md)(韓国語)にあります。

<details>
<summary>動かし方(Docker)</summary>

```bash
mkdir -p data
printf 'UID=%s\nGID=%s\n' "$(id -u)" "$(id -g)" > .env
docker compose run --rm collector setup   # 都市を追加
docker compose up -d --build              # 収集 + Web を起動
```

Web 表示: `http://<このPCのアドレス>:8080`。テストは `python3 -m unittest`。

</details>

## データの出典・ライセンス

気象データ: [Open-Meteo.com](https://open-meteo.com/)(CC BY 4.0) / グラフ: Chart.js 4.5.1(MIT) / 本リポジトリ: [MIT](LICENSE)
