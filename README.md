# 未景 MIKEI

**日本全国の、まだ知られていない絶景に出会う。**

名所から、地元の人だけが知る穴場まで。行く日は「見え予報」で外さない — 絶景スポットを探して、見に行く日を決めて、予約までできる旅行アプリのデモです。

> [!NOTE]
> デモ版です。予報・混雑・料金・地元公認スポットなどはすべて**サンプルデータ**です（一般公開の名所は実在の場所ですが、説明は一般的な内容にとどめています）。プッシュ通知・メール・保険・決済は未接続です。

![未景 ホーム画面](docs/screenshots/home.png)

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
> - **AI絶景コンシェルジュ**と AI による並べ替えは claude.ai 版でしか動きません。ブラウザ版・ローカル版では、AI を使わない簡易検索・見え予報と距離の順の表示に自動で切り替わります。
> - **パス受付のカメラ読み取り**は https のページ（ブラウザ版）でだけ動きます。claude.ai 版ではカメラが使えないため、QR の写真からの読み取りかパス番号で確認します。

## 主な機能

- **3種類のスポット** — 誰でも行ける「一般公開の名所」、同じ景色を人の少ない場所から見る「名所の穴場」、持ち主の許可を得て人数限定で開放する「地元公認・予約制」
- **見え予報** — 雲量・降水・視界・風から、7日先までと時間帯別（朝・昼・夕方・夜）の見えやすさを ◎〇△✕ で表示
- **今日の見え方** — スポット詳細と予約・パス画面で、今日見えやすい時間、近くで今日見えやすい場所、次に見えやすそうな日を案内
- **探す** — 都道府県・エリア・季節・景色の種類（山、海、雲海、紅葉…）・見え予報で絞り込み
- **現在地** — 都道府県を選ぶか、位置情報から最寄りの県を自動で選択（緯度・経度は保存も送信もしません）
- **地図** — 日本地図のピンからスポットを選び、出発地から近い順に並べ替え。ボタン・ホイール・ドラッグで拡大と移動ができます
- **絶景カレンダー** — 月ごとに見頃のスポットを一覧
- **予約とパス** — 地元公認スポットは日時（駐車場があるスポットは駐車枠も）を選んで予約し、QRコードのパスで入場
- **パス受付** — 地元管理者・現地担当の画面から、カメラ読み取り／QRの写真／パス番号の3通りで受付。スポット・利用日・取り消し・受付済みかを照合して「入場OK」を表示
- **セルフチェックイン** — 入口に貼る看板用QRを印刷し、来た人が自分で読み取って受付
- **臨時閉鎖・悪天候への対応** — 予約に関係する閉鎖・災害情報を警告し、閉鎖期間に入った予約は自動で取り消して全額返金、代わりの絶景を案内
- **その他** — 旅行ルートと予算、お気に入り、お知らせ、地元への還元額、安心・マナーガイド、AI絶景コンシェルジュ
- 日本語・English・中文・한국어 切り替え、スマホ・PC 両対応、ダークモード対応

### デモの試し方（受付）

- 毎日「今日の予約」が自動で用意されるので、すぐにパス受付を試せます。
- 地元管理者（`#admin`）・現地担当（`#check`）の画面はログインが必要です（デモ用アカウントは画面に表示されます）。30分操作がないと自動でログアウトします。

## スクリーンショット

> スクリーンショットは旧名称「初景」のころのものです。画面の構成は同じです。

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

ブラウザで http://localhost:8000 を開きます（`index.html` をダブルクリックして開いても動きます）。カメラは `localhost` か https のページでだけ使えます。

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

- HTML / CSS / JavaScript（フレームワークなし、外部スクリプトなし）
- [Zen Kaku Gothic New](https://fonts.google.com/specimen/Zen+Kaku+Gothic+New)（Google Fonts）
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4（MIT・予約パスの QR コード、埋め込み）
- [jsQR](https://github.com/cozmo/jsQR) 1.4.0（Apache-2.0・BarcodeDetector がない端末での QR 読み取り、埋め込み）
- 地図：国土地理院「地球地図日本」をもとに簡略化
