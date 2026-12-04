# アプリアイコンの季節切り替え

- `default/` : 通常のアイコン(緑の芽)。**元に戻すときはここのファイルをルートへコピー**
- `xmas/`    : クリスマス版の元絵(`xmas-source.png` 1254px)。いまルートにあるのは、これを正方形に整えて書き出したもの(角の白いすきま対策で約12%拡大)

## 元に戻す手順(クリスマス後)
```
cp assets/icons/default/icon-192.png assets/icons/default/icon-512.png \
   assets/icons/default/icon-512-maskable.png assets/icons/default/apple-touch-icon.png .
```
そのあと `index.html` と `manifest.json` の画像URLの `?v=xmas2026` を `?v=default2027` のように変えて、`npm run build`。
(クエリ文字列を変えないと、ブラウザが古い画像を使い続けることがあります)

## 注意
ホーム画面に追加済みのアイコンは、iPhone/iPadでは自動で変わりません。変えるには、いったん削除して「ホーム画面に追加」し直します。

`manifest.json` の icons は、クリスマス中はPNGのみ(SVGは緑の芽のままで絵が合わないため外した)。戻すときに `icon.svg` の項目を戻す:
`{"src": "icon.svg?v=...", "sizes": "any", "type": "image/svg+xml", "purpose": "any"}`

## アプリ内の「飛び出す」アイコン
`assets/icon-popout.png`(透明背景・帽子と芽が枠から飛び出す絵)を、アプリの読み込み画面と「ようこそ」画面で使う。
`okozukai-v9.jsx` の `XMAS_NOW`(12/1〜12/26のみtrue)で自動に出し分けるので、期間が過ぎれば今までの表示に戻る。
