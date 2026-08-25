# wakabayashi.co.jp トップページ再現デモ

若林佛具製作所（https://www.wakabayashi.co.jp/ ）トップページの挙動を学習・デモ目的で再現したもの。

## 公開URL

https://yudaiishii585.github.io/wakabayashi-clone/

## 取り扱い

- 本デモは若林佛具製作所から公開許可を得て公開している
- 写真・動画・バナー・ロゴマーク・お知らせ文言の権利は同社（および各権利者）に帰属する
- 元の作業リポジトリとは分離した、公開用リポジトリで管理している

## 素材の扱い

- 素材ファイルは**一切コピーしていない**。すべて元サイトのURLを直接参照（ホットリンク）
  - キービジュアル5枚: `assets/images/{homeuse,temples,craftsman,project,corporate}/index/keyvisual@large.webp`
  - イントロ動画: `assets/videos/index/intro.mp4`
  - ロゴマーク: `assets/icons/safari-pinned-tab.svg`（文字ロゴはファイルが存在しないためテキストで代替）
  - メニューのバナー7枚: `assets/images/banner/*`
- そのため**ネット接続がないと画像・動画は表示されない**
- コード（HTML/CSS/JS）は全部書き下ろし。本家のコードはコピーしていない

## 動かし方

`index.html` をダブルクリックで開くだけ。または:

```
python -m http.server 8931
```

→ http://localhost:8931/

## 再現している動き（実機計測に基づく）

- 読み込み明け・ページ遷移: clip-path polygon の斜めワイプ2枚重ね（白先行・薄グレー追走）＋ロゴマーク8%フェード
- イントロ: intro.mp4 ループ再生＋タイトル、Skipでフェードアウト
- スライド遷移: 入る面 `translateY(100%) rotateX(-16deg) scale(1.16)` → 定位置、出る面は逆方向＋フェード。quartInOut 2.0秒、親に `perspective:550px`
- マウスパララックス: 写真に `perspective(1000px) + translate(±1.92vw/vh) + rotateY/X(移動px÷8 deg)` をlerp追従
- ケンバーンズ: 表示中の面は CSS transition で `scale(1)→1.4` を16秒
- 巨大透かし文字: 30rem Libre Caslon に `background-clip:text` で本体画像を流し込み＋白8%
- ロール式カウンター・プログレスバー自動送り（約5.2秒＋遷移2秒）
- カスタムカーソル（点⇔輪、More/Skipラベル）、文字が1字ずつ巻き上がるホバー
- 全画面メニュー（斜めワイプ・実データのTopics/Works/バナー）、クッキーバー

疑似ページ遷移: メニューや「詳細はこちら」クリックでオーバーレイ演出→該当スライドに切替（1ページ内で完結）。外部リンク（SNS・関連サイト）は実サイトが開く。
