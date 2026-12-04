# アプリアイコンの季節切り替え

- `default/` : 通常のアイコン(緑の芽)。**元に戻すときはここのファイルをルートへコピー**
- `xmas/`    : クリスマス版の元絵(SVG)。いまルートにあるのはこの絵を書き出したもの

## 元に戻す手順(クリスマス後)
```
cp assets/icons/default/icon.svg assets/icons/default/icon-192.png assets/icons/default/icon-512.png \
   assets/icons/default/icon-512-maskable.png assets/icons/default/apple-touch-icon.png .
```
そのあと `index.html` と `manifest.json` の `?v=xmas2026` を `?v=default2027` のように変えて、`npm run build`。
(クエリ文字列を変えないと、ブラウザが古い画像を使い続けることがあります)

## 注意
ホーム画面に追加済みのアイコンは、iPhone/iPadでは自動で変わりません。変えるには、いったん削除して「ホーム画面に追加」し直します。
