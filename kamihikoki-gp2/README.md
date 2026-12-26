# 紙飛行機グランプリ2

ブラウザで遊べる3D紙飛行機ゲームです。うちの子の発想を、Claudeと一緒に形にしました。

Dreamed up by my kid, brought to life with Claude. A 3D paper plane game for your browser. Available in 日本語, English, 中文 and हिन्दी.

**遊ぶ：** https://mismd2026.github.io/game-ai/kamihikoki-gp2/

## 遊び方

1. 機体を選び、ゲージが赤いところで投げます。
2. 輪、上昇気流、羽、追い風をつないで、ゴールまで飛ばします。
3. ゴールするとポータルが開き、ロビーに着きます。武器を選んでボスの世界へ進みます。
4. 光る輪（弱点）をくぐってボスを倒すと、次のステージが開きます。

全6ステージ：子ども部屋、森のトレッキング、赤い渓谷、夕ぐれ雲の上、オーロラの氷原、月のうら側

## 操作

| | スマホ | パソコン |
| --- | --- | --- |
| 投げる | タップ | クリック / スペース |
| 飛行機の操縦 | ドラッグ | ドラッグ / 矢印キー / WASD |
| ロビーで歩く | 画面の左側をドラッグ | 矢印キー / WASD |
| ロビーで見まわす | 画面の右側をドラッグ | ドラッグ |
| ロビーでジャンプ | ジャンプボタン | スペース |
| 一時停止 | 右上のボタン | Esc / P |

## 言語

日本語、英語、中国語（簡体字）、ヒンディー語に対応しています。最初は端末の言語に合わせて表示し、タイトル画面の右上で切り替えられます。言語を指定したリンクも使えます。

- [日本語](https://mismd2026.github.io/game-ai/kamihikoki-gp2/?lang=ja)
- [English](https://mismd2026.github.io/game-ai/kamihikoki-gp2/?lang=en)
- [中文](https://mismd2026.github.io/game-ai/kamihikoki-gp2/?lang=zh)
- [हिन्दी](https://mismd2026.github.io/game-ai/kamihikoki-gp2/?lang=hi)

## 記録の保存

記録は遊んでいるブラウザの中だけに保存されます。別の端末へ移すときや控えを取るときは、「記録帳」の一番下にある引き継ぎコードを使ってください。

## 作り

- HTML1ファイル（ビルド不要）
- 3D描画：[Three.js](https://threejs.org/) r128（cdnjsから読み込み）
- フォント：Google Fonts（Yusei Magic、Zen Maru Gothic、ZCOOL KuaiLe、Noto Sans SC、Baloo 2、Hind）
- AI（Claude）を使って制作
