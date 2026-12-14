# 初景 HATSUKEI

**日本全国の、まだ知られていない絶景に出会う。**

名所から、地元の人だけが知る穴場まで。行く日は「見え予報」で外さない — 絶景スポットを探して、見に行く日を決めて、予約までできる旅行アプリのデモです。

> [!NOTE]
> デモ版です。予報・混雑・料金・地元公認スポットなどはすべて**サンプルデータ**です（一般公開の名所は実在の場所ですが、説明は一般的な内容にとどめています）。

![初景 ホーム画面](docs/screenshots/home.png)

## アプリを開く

### 👉 **[ブラウザでアプリを開く](https://kdt26aie40004-crypto.github.io/application/)**

https://kdt26aie40004-crypto.github.io/application/

インストール不要。スマホでも PC でもそのまま使えます（GitHub Pages で公開しています）。

| | リンク |
|---|---|
| 🌄 **アプリ（ブラウザ版）** | **https://kdt26aie40004-crypto.github.io/application/** |
| 🤖 claude.ai 版（AI 機能つき） | https://claude.ai/artifact/8m4NtD5wR67e16pJ9Ardfi ※共有された人のみ |
| 💻 ローカルで開く | 下の「[ローカルで動かす](#ローカルで動かす)」を参照 |

> [!IMPORTANT]
> **AI絶景コンシェルジュ**と AI による並べ替えは claude.ai 版でしか動きません。ブラウザ版・ローカル版では、AI を使わない表示に自動で切り替わります。

## 主な機能

- **3種類のスポット** — 誰でも行ける「一般公開の名所」、同じ景色を人の少ない場所から見る「名所の穴場」、持ち主の許可を得て人数限定で開放する「地元公認・予約制」
- **見え予報** — 雲量・降水・視界・風から、7日先までと時間帯別（朝・昼・夕方・夜）の見えやすさを ◎〇△✕ で表示
- **探す** — 都道府県・エリア・季節・景色の種類（山、海、雲海、紅葉…）・見え予報で絞り込み
- **地図** — 日本地図のピンからスポットを選び、出発地から近い順に並べ替え
- **絶景カレンダー** — 月ごとに見頃のスポットを一覧
- **予約とパス** — 地元公認スポットは日時を選んで予約し、QRコードのパスで入場
- **その他** — 旅行ルートと予算、お気に入り、お知らせ、地元への還元額、安心・マナーガイド、AI絶景コンシェルジュ
- スマホ・PC 両対応、ダークモード対応

## スクリーンショット

### 有名な景色の、すぐ近くへ
名所を選ぶと、周りの静かな展望地や地元が開けてくれる場所が出てきます。

![ホームの穴場セクション](docs/screenshots/home-sections.png)

### スポット詳細と見え予報
![スポット詳細](docs/screenshots/spot.png)

### 絶景を探す
![探す画面](docs/screenshots/search.png)

### 地図から探す
![地図画面](docs/screenshots/map.png)

### 絶景カレンダー
![絶景カレンダー](docs/screenshots/calendar.png)

### スマホ表示

<p>
  <img src="docs/screenshots/mobile-home.png" alt="スマホ版ホーム" width="300">
  <img src="docs/screenshots/mobile-local.png" alt="スマホ版 地元公認の穴場" width="300">
</p>

## ローカルで動かす

ビルドは不要です。`index.html` 1ファイルで動きます。

```bash
git clone https://github.com/kdt26aie40004-crypto/application.git
cd application
python -m http.server 8000
```

ブラウザで http://localhost:8000 を開きます（`index.html` をダブルクリックして開いても動きます）。

`main` ブランチに push すると、数分でブラウザ版（GitHub Pages）にも反映されます。

## ファイル構成

```
application/
├── index.html          アプリ本体（HTML / CSS / JavaScript）
├── img/
│   ├── fuji-sunrise.jpg
│   └── fuji-night.jpg
└── docs/screenshots/   README 用のスクリーンショット
```

## 使っているもの

- HTML / CSS / JavaScript（フレームワークなし）
- [Zen Kaku Gothic New](https://fonts.google.com/specimen/Zen+Kaku+Gothic+New)（Google Fonts）
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（予約パスの QR コード）
