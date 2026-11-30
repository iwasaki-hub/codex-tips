# 海外のWebディレクション手法・実践Tips

関連: [Web制作プロンプト集](WEB_DIRECTION_PROMPTS_JA.md) — 総合依頼と用途別10種類、担当AI・推奨Skills・成果物・完了条件。

## 参考フレームワーク

- [Webflow: Web design process](https://webflow.com/blog/the-web-design-process-in-7-simple-steps): 目的、範囲、構造、コンテンツ、ビジュアル、検証、公開を考える制作手順。
- [NN/g: Design Thinking](https://www.nngroup.com/articles/design-thinking-study-guide/): 利用者理解、課題定義、発想、試作、検証、実装を反復する考え方。
- [Design Council: Double Diamond](https://www.designcouncil.org.uk/resources/framework-for-innovation/): 課題と解決策をそれぞれ探索・収束する。
- [GOV.UK Service Manual](https://www.gov.uk/service-manual): Discovery、Alpha、Beta、Liveというサービス開発の段階。

以下は上記を個人開発用に再構成した提案。海外全体の標準・採用率を示すものではない。

## 15ステップ

| Phase | Step | 成果物・完了条件 |
| --- | --- | --- |
| Strategy | 01 Discovery | 課題、対象利用者、主要目的を文章化 |
| Strategy | 02 Design Brief | 範囲・制約・成功条件・非対象を記録 |
| Strategy | 03 Research | 参考3〜5件を目的・導線・構造で比較 |
| Structure | 04 Website Type | LP、サービスサイト等の種類を決定 |
| Structure | 05 Sitemap & User Flow | ページ階層と主要タスクの導線 |
| Structure | 06 Content Strategy | 見出し、本文、画像、CTA、事実確認 |
| Structure | 07 Wireframe | モバイルとPCの情報優先順位・骨組み |
| Design | 08 Art Direction | ムードボード・表現方針・採用理由 |
| Design | 09 Design System | トークン、UI部品、状態、レスポンシブ仕様 |
| Design | 10 Motion Design | 効果の目的・対象・強度・代替表示 |
| Design | 11 Prototype | 主要導線を試作し操作と読みやすさをレビュー |
| Development | 12 Developer Handoff | 実装指示・変更範囲・検証・Done when |
| Development | 13 Development | 既存構成を尊重した最小実装 |
| Development | 14 Quality Assurance | CI、画面、操作、安全性の確認結果 |
| Development | 15 Launch & Iterate | 明示承認後の公開、測定、改善・復旧計画 |

順序は目安。技術検証やユーザー調査は必要に応じて並行・反復する。

## 実践Tips 10選

| Tip | 実践 |
| --- | --- |
| Purpose First | 主要CTAと成功条件を先に決める |
| Reference Research | 3〜5例を比較し、模倣でなく採用理由を記す |
| Content First | 仮コピーと確認済み事実を区別する |
| Wireframe First | 色より先に階層と導線を検討する |
| Mobile First | 狭い画面・文字拡大・タッチ・キーボードを確認 |
| Design Tokens | 意味ベースで配色・余白・文字を管理 |
| Component-Based Design | 部品と操作状態を再利用可能にする |
| Progressive Enhancement | 基本機能を先に成立させ、演出に代替を用意 |
| Design Handoff | 実装範囲、状態、仕様、完了条件を明文化 |
| Test & Iterate | 実際の操作・画面・計測を根拠に改善 |

## 日記サービスサイトの例

目的は利用者に価値を伝え登録につなげること。対象は気軽に記録したい人。Service Website、Storytelling、Editorial Design、Quiet Luxuryを候補とする。Hero、Story、Features、Showcase、How to Use、FAQ、CTA、Footerを配置。実アプリの画面・機能・料金・登録ルートは確認後に掲載する。

既存の6ステップを維持しつつ、前に目的・調査・コンテンツ、後にプロトタイプ・QA・公開後改善を加える。

ChatGPTは企画・比較・設計・Handoff、ChatGPT Workは調査・試作・資料制作・利用可能な環境での画面確認、Codexは既存コード確認・実装・検証を担当し、人が採用・公開を判断する。[15工程別の役割とSkills](AI_WORKFLOW_JA.md)を参照。

関連: [目次](README.md) / [参考サイト](REFERENCE_SITES_JA.md) / [Brief](DESIGN_BRIEF_TEMPLATE.md) / [UI設計](../docs/UI_DESIGN_TIPS_JA.md) / [Handoff](DESIGN_HANDOFF_TEMPLATE.md)
