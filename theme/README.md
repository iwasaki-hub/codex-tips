# カラーパレット

関連: [Webディレクション実践ガイド](../direction/README.md) — 企画から情報設計、デザイン、実装、公開・改善までの制作フローとテンプレート。

template-collection で使用している3テーマのカラーパレットです。
出典: [client/src/theme.ts](https://github.com/iwasaki-hub/template-collection/blob/main/client/src/theme.ts)
保存日: 2026-11-30

## 参考パレット集

- [Figma公式100種類の配色 — 分類・用途別索引](FIGMA_PALETTES_JA.md)

## 配色一覧

| 用途 / トークン | Sunset Beach (`warm`) | Crystal Blue (`blue`) | Royal Gold (`gold`) |
| --- | --- | --- | --- |
| 背景 / background | `#FFF6EF` | `#F3FAFF` | `#141C29` |
| メイン / primary | `#427B8D` | `#247AB5` | `#D4AF37` |
| 補助 / secondary | `#DCECEF` | `#D4EAF8` | `#263244` |
| アクセント / accent | `#EFAD92` | `#76D5E0` | `#F0D88A` |
| 文字 / text | `#344A53` | `#193B57` | `#F6F0E3` |

既定のテーマは Sunset Beach です。

## コピー用データ

```json
{
  "warm": {
    "background": "#FFF6EF",
    "primary": "#427B8D",
    "secondary": "#DCECEF",
    "accent": "#EFAD92",
    "text": "#344A53"
  },
  "blue": {
    "background": "#F3FAFF",
    "primary": "#247AB5",
    "secondary": "#D4EAF8",
    "accent": "#76D5E0",
    "text": "#193B57"
  },
  "gold": {
    "background": "#141C29",
    "primary": "#D4AF37",
    "secondary": "#263244",
    "accent": "#F0D88A",
    "text": "#F6F0E3"
  }
}
```

## Chakra UI の Semantic Tokens 対応

| Semantic Token | パレットのトークン |
| --- | --- |
| brand.solid | primary |
| brand.contrast | background |
| brand.fg | text |
| brand.subtle | secondary |
| brand.muted | secondary |
| brand.emphasized | accent |
| brand.focusRing | primary |

ページ全体の背景には background、文字には text を使用します。
色の組み合わせを変更・再利用する際は、対象画面でコントラストとフォーカスの視認性を確認してください。


## Figma参考パレット — Golden Hour（ゴールデンアワー）

出典: [Figma — 色の組み合わせ #22](https://www.figma.com/ja-jp/resource-library/color-combinations/#_22)（[100種類の配色一覧](https://www.figma.com/ja-jp/resource-library/color-combinations/)）
確認日: 2026-11-30

夕暮れの温かさを感じさせる配色。写真、旅行、クリエイティブなポートフォリオの候補として使える。

| 色（説明用の名称） | 原典画像の表記 |
| --- | --- |
| アンバー | `#FFBF00` |
| ゴールド | `#CFB53B` |
| ライトモーブ | `#E0B0FF` |
| 淡い黄系 | `#CC550`（5桁のため無効なCSS HEX値。正確な値は未確認） |

[原典のパレット画像](https://cdn.sanity.io/images/599r6htc/regionalized/7424c97289fc144a8859c8efa0ed9e43aabf3157-1440x868.png?auto=format&fit=max&h=868&q=75&w=1440)

4色目は原典の表記に不整合があるため、推測で補完しない。実装時は正しい色値を確認するか、別途明示した代替色を採用する。既存の3テーマとは別の参考パレットであり、background / primary / secondary / accent / text への割り当ては未確定。コントラストを検証してからテーマ化する。
