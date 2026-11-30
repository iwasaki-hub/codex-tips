# Webディレクション実践ガイド

ChatGPTで企画・設計し、Codexで実装する個人開発向けの制作資料。海外の公開フレームワークを参考にした独自の統合手順であり、普及率ランキングや唯一の正解ではない。

## 読む順番

| 資料 | 用途 |
| --- | --- |
| [WEB_DIRECTION_TIPS_JA.md](WEB_DIRECTION_TIPS_JA.md) | 15工程と実践Tips 10選 |
| [REFERENCE_SITES_JA.md](REFERENCE_SITES_JA.md) | 工程別の海外参考サイト・検索語 |
| [DESIGN_BRIEF_TEMPLATE.md](DESIGN_BRIEF_TEMPLATE.md) | 目的・対象・制作範囲の定義 |
| [DESIGN_HANDOFF_TEMPLATE.md](DESIGN_HANDOFF_TEMPLATE.md) | Codexへの実装仕様の引き継ぎ |
| [AI_WORKFLOW_JA.md](AI_WORKFLOW_JA.md) | ChatGPT・Work・Codexの役割と15工程別Skills |
| [WEB_DIRECTION_PROMPTS_JA.md](WEB_DIRECTION_PROMPTS_JA.md) | 総合依頼と用途別10種類のコピー用プロンプト |
| [WEBSITE_LAUNCH_CHECKLIST.md](WEBSITE_LAUNCH_CHECKLIST.md) | 公開前後の品質確認 |

## 全体フロー

企画・戦略（1–3）→ 情報設計（4–7）→ デザイン（8–11）→ 開発・公開（12–15）。小規模サイトでは工程をまとめてよい。技術的な不確実性は早期に小さく検証し、必要に応じて前工程に戻る。

1. 目的・対象・参考サイトを整理し、Briefを作る。
2. サイトの種類、情報構成、文章、ワイヤーフレームを決める。
3. 世界観、UI部品、配色、視覚効果を選び、プロトタイプを確認する。
4. Handoffを作成し、Codexで計画・実装・検証する。
5. 実画面をレビューし、公開承認後に公開・継続改善する。

## 既存資料との使い分け

- [トップREADME](../README.md)
- [サイトの種類・構成](../components/WEBSITE_TYPES_JA.md)
- [UIコンポーネント](../components/README.md)
- [テーマ](../theme/README.md) / [Figma配色索引](../theme/FIGMA_PALETTES_JA.md)
- [視覚効果・WebGL](../webgl/README.md)
- [UI設計Tips](../docs/UI_DESIGN_TIPS_JA.md)
- [Codex実践Tips](../docs/CODEX_TIPS_JA.md)
- [セキュリティTips](../docs/SECURITY_TIPS_JA.md) / [アプリ脆弱性対策](../docs/APP_VULNERABILITY_TIPS_JA.md)
- [既存プロンプト](../templates/PROMPTS.md)
- [Skills索引](../skills/README.md)

従来の6ステップは工程4・5・9・10・12〜13付近の設計・実装選択として活用する。URL単独起動条件は既存の3実践編のみで変更しない。資料の参照は対象アプリへの書き込み・公開を承認するものではない。
