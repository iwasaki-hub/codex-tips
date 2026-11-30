# カラーパレット

template-collection で使用している3テーマのカラーパレットです。
出典: [client/src/theme.ts](https://github.com/iwasaki-hub/template-collection/blob/main/client/src/theme.ts)
保存日: 2026-11-30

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
