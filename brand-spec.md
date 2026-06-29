# ブランド仕様メモ

参照元: `mqz0gkah-LP画像.png`、`mqz0gkam-image1.png`、`mqz0gkau-image2.png`、`mqz0gkaz-image3.png`、`mqz0gkb4-image4.png`

## カラートークン

```css
:root {
  --bg: oklch(11.0% 0.076 264.1);
  --surface: oklch(19.5% 0.062 279.0);
  --fg: oklch(97.7% 0.011 274.9);
  --muted: oklch(75.7% 0.135 290.5);
  --border: oklch(33.4% 0.152 282.0);
  --accent: oklch(74.6% 0.137 221.7);
}
```

補助アクセントは紫発光 `oklch(61.8% 0.239 297.5)`。本文のアクセント乱用を避け、CTA・重要語・発光線のみに限定する。

## フォントスタック

```css
:root {
  --font-display: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", system-ui, sans-serif;
  --font-body: "Hiragino Sans", "Yu Gothic", "Noto Sans JP", system-ui, sans-serif;
  --font-mono: "SFMono-Regular", "Menlo", "Consolas", ui-monospace, monospace;
}
```

## レイアウト姿勢

- 背景は黒寄りネイビー。夜景・発光ライン・グリッドを薄く重ね、中心の文字情報を邪魔しない。
- 見出しは太く大きく、数字だけ紫青グラデーションで強調する。本文は白と淡い紫を使い分ける。
- カードは8〜14px程度の角丸、1pxの青紫ボーダー、内側に暗い半透明面を置く。
- セクション境界は細い水平線とセンター見出し。斜めカットや六角形のモチーフを一部で使う。
- CTAは紫からシアンへの横グラデーション。発光はCTAとフッターの波形に絞る。
