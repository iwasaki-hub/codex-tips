# Webディレクション実践プロンプト集

総合依頼1件と用途別10件を収録。ChatGPT・Work・Codexを使い分けるためのコピー用資料。

## 使い方

- 対象案件の `[ ]` を置換する。未確定は未確認とする。
- 最初から作る場合は総合依頼、特定工程だけなら01〜10を選択する。
- 参照先は最新版を実際に読み、取得不可なら未確認と記録する。下記リンクは公開資料への参照であり、対象リポジトリの権限を付与しない。
- Skillsは候補であり、実行環境にあるものだけを選ぶ。未導入の場合は代替案を提示し、無断で導入・依存追加をしない。
- 設計・調査は読み取り専用を原則とし、試作は既存アプリと分離する。実装・マージ・公開は対象案件の明示的な承認と既存ルールに従う。必須CI失敗や重大リスクを無視しない。
- 前工程の決定を引き継ぎ、同じ質問を繰り返さない。仮案・事実・未確認を区別する。
- このファイルをURLだけで送信しても既存の単独起動条件は変わらない。利用するプロンプトを明示する。

## 資料索引

[15工程](WEB_DIRECTION_TIPS_JA.md) / [AIの役割・Skills](AI_WORKFLOW_JA.md) / [参考サイト](REFERENCE_SITES_JA.md) / [Brief](DESIGN_BRIEF_TEMPLATE.md) / [Handoff](DESIGN_HANDOFF_TEMPLATE.md) / [公開チェック](WEBSITE_LAUNCH_CHECKLIST.md) / [目次](README.md) / [サイト種類](../components/WEBSITE_TYPES_JA.md) / [UI部品](../components/README.md) / [テーマ](../theme/README.md) / [Figma配色](../theme/FIGMA_PALETTES_JA.md) / [視覚効果](../webgl/README.md) / [UI設計](../docs/UI_DESIGN_TIPS_JA.md) / [Codex実践](../docs/CODEX_TIPS_JA.md) / [セキュリティ](../docs/SECURITY_TIPS_JA.md) / [アプリ脆弱性](../docs/APP_VULNERABILITY_TIPS_JA.md) / [Skills索引](../skills/README.md) / [既存開発プロンプト](../templates/PROMPTS.md)

## 選択表

| 番号 | 用途 | 主担当 | 工程 |
| --- | --- | --- | --- |
| 00 | 総合Web制作ディレクション | ChatGPT | 01–15 |
| 01 | 制作要件・企画 | ChatGPT | 01–02 |
| 02 | 海外参考サイト・競合調査 | Work | 03 |
| 03 | サイト構成・ワイヤーフレーム | Work / ChatGPT | 04–07 |
| 04 | UI・テーマ・視覚効果の選択 | ChatGPT | 08–10 |
| 05 | デザイン案・プロトタイプ制作 | Work | 08–11 |
| 06 | デザインシステム制作 | Work / Figma | 09 |
| 07 | 既存アプリへの実装 | Codex | 12–13 |
| 08 | デザインレビュー・品質検証 | Work / Codex | 14 |
| 09 | 公開前チェック | Codex / Work | 15 |
| 10 | 既存サイトのリニューアル | ChatGPT / Work | 01–15 |

## 00. 総合Web制作ディレクション

- **担当AI:** ChatGPT（主担当）、Work（調査・試作）、Codex（実装・検証）
- **推奨Skills・ツール:** Product Design、UI UX Designer、Frontend Design Premium、react-best-practices（工程に応じ選択）
- **参照資料:** [15工程](WEB_DIRECTION_TIPS_JA.md)、[AIワークフロー](AI_WORKFLOW_JA.md)、[Brief](DESIGN_BRIEF_TEMPLATE.md)、[Handoff](DESIGN_HANDOFF_TEMPLATE.md)、[公開チェック](WEBSITE_LAUNCH_CHECKLIST.md)
- **成果物:** 工程別の意思決定記録、Brief、参考比較、構成、ワイヤーフレーム、デザイン案、Handoff、検証計画
- **完了条件:** 対象・目的・採用デザイン・操作契約・未確認・次工程が明確。実装と公開は別承認。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/tree/main/direction

このWebディレクションガイドに沿って、[サイト名・目的・対象リポジトリまたはURL] の制作を進めてください。
AI_WORKFLOW_JA.mdを参照し、15ステップごとに目的、担当AI、利用可能な推奨Skills、参考サイト、成果物、完了条件を提示してください。
Discovery → Design Brief → Research → Website Type → Sitemap & User Flow → Content Strategy → Wireframe → Art Direction → Design System → Motion Design → Prototype → Developer Handoff → Development → Quality Assurance → Launch & Iterate の順を基本とし、必要なら反復・簡略化してください。
components、theme、webgl、docs、skillsも参照し、各工程で選択肢と採用理由を示してください。確認済みの要件は維持し、重要な未決定事項だけ確認してください。
Workへの調査・試作依頼とCodexへの実装指示を作成してください。利用できないSkillsは代替を示してください。
設計段階では既存コードを変更せず、デザイン確定後に統合Handoffを作成してください。実装・公開は別途承認します。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 01. 制作要件・企画

- **担当AI:** ChatGPT
- **推奨Skills・ツール:** UI UX Designer: personas-journey-maps、Product Design: get-context
- **参照資料:** [Brief](DESIGN_BRIEF_TEMPLATE.md)、[15工程](WEB_DIRECTION_TIPS_JA.md)
- **成果物:** Design Brief、対象・非対象・成功指標・制約
- **完了条件:** 主要タスク、対象ユーザー、成功条件、確認事項が整理される。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[製品名・現状・目的] のWeb制作Briefを作成してください。
利用者、課題、主要CTA、成功指標と測定方法、制作範囲・非対象、予算や技術制約、承認者を整理してください。実測値がない指標を捏造せず仮説と明記してください。
既に決定済みの情報を再質問せず、不足する重要な条件のみ確認してください。
成果物はDesign Briefと次の調査課題です。既存コードや設定は変更しないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 02. 海外参考サイト・競合調査

- **担当AI:** Work
- **推奨Skills・ツール:** Product Design: research、UI UX Designer: design-inspiration-trends、Web検索・Browser
- **参照資料:** [参考サイト](REFERENCE_SITES_JA.md)、[Brief](DESIGN_BRIEF_TEMPLATE.md)
- **成果物:** 参考3〜5件の比較表、採用・非採用理由、出典
- **完了条件:** 実際に確認したページ・日付・未確認を区別し、設計への示唆がある。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[承認済みBrief] に合う海外の参考サイト・競合を3〜5件調査してください。
実際に取得できたURL、確認日、目的、対象、情報構成、主要CTA、モバイル導線、デザイン、採用できる点と避ける点を比較してください。
必要に応じて閲覧可能な画面のスクリーンショットを確認し、見ていない画面を見たと主張しないでください。
参考サイトの画像・コードを無条件で転載せず、利用許諾や料金の未確認を記録してください。調査結果を次の情報設計に引き継いでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 03. サイト構成・ワイヤーフレーム

- **担当AI:** Work / ChatGPT
- **推奨Skills・ツール:** UI UX Designer: information-architecture、user-flows、wireframes、layout-grid-hierarchy、Figma
- **参照資料:** [サイト種類](../components/WEBSITE_TYPES_JA.md)、[Brief](DESIGN_BRIEF_TEMPLATE.md)、[UI部品](../components/README.md)
- **成果物:** サイトマップ、User Flow、PC・モバイルのワイヤーフレーム、コンテンツ表
- **完了条件:** 主要タスクの導線・読み順・実在するリンク先または未定が明確。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[Brief・参考比較] を基にサイト種類と構成を提案してください。
ページ階層、セクション順序、主要CTA、登録・ログイン等の導線、見出しとコンテンツを整理し、モバイルとPCのワイヤーフレームを作成してください。
色や装飾より情報優先順位を先に決め、選択肢と推奨理由を示してください。既存機能は実際の仕様に合わせ、未実装は仮表示と明記してください。
Figma等が使えない場合はテキストまたは簡易図で代替し、既存アプリは変更しないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 04. UI・テーマ・視覚効果の選択

- **担当AI:** ChatGPT
- **推奨Skills・ツール:** UI UX Designer: color-typography-theming、component-design、microinteractions-motion
- **参照資料:** [UI部品](../components/README.md)、[テーマ](../theme/README.md)、[Figma配色](../theme/FIGMA_PALETTES_JA.md)、[視覚効果](../webgl/README.md)、[UI設計](../docs/UI_DESIGN_TIPS_JA.md)
- **成果物:** UI部品リスト、配色トークン、書体、演出仕様、採用理由
- **完了条件:** ユーザーが候補を比較して選べ、状態・低減モーション・代替表示を定義。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[確定構成] に合うUI部品、テーマ、Art Direction、フォント、視覚効果を順に選べるように提案してください。
各候補に名称、用途、参考例、利点・注意点を添え、可能なら配色やレイアウトのプレビューを用意してください。
既存テーマと新規提案を区別し、色値・コントラスト・ライセンスの確認状況を記録してください。
演出の強度は時間・移動量・適用箇所に落とし込み、CSS/SVG優先で低減モーションと代替表示を設計してください。
決定内容を設計記録へまとめ、既存アプリのテーマは無断で変更しないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 05. デザイン案・プロトタイプ制作

- **担当AI:** Work
- **推奨Skills・ツール:** Product Design: ideate、image-to-code、UI UX Designer: prototyping、Sites（利用可能時）
- **参照資料:** [Brief](DESIGN_BRIEF_TEMPLATE.md)、[15工程](WEB_DIRECTION_TIPS_JA.md)、[UI設計](../docs/UI_DESIGN_TIPS_JA.md)
- **成果物:** デザイン比較案、採用案の試作、画面・操作レビュー
- **完了条件:** 主要導線が試作で確認できる。静的案と動く試作を区別し、未検証を明記。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[承認済みBrief・構成・テーマ] を基に、方向性の異なる3つのデザイン案を作成してください。
各案の世界観、情報階層、モバイルでの使いやすさ、長所・注意点を比較し、採用案をユーザーが選べるようにしてください。
選択後に既存アプリから分離したプロトタイプを制作し、主要導線、レスポンシブ、操作状態を確認してください。
画像のみのモックを動作するサイトと扱わず、試作で実装していない機能は明示してください。利用できるブラウザで確認し、制約を報告してください。公開や本番変更は行わないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 06. デザインシステム制作

- **担当AI:** Work / Figma
- **推奨Skills・ツール:** UI UX Designer: design-system-builder、component-design、Figma: figma-generate-library、figma-spec
- **参照資料:** [テーマ](../theme/README.md)、[UI部品](../components/README.md)、[UI設計](../docs/UI_DESIGN_TIPS_JA.md)、[Handoff](DESIGN_HANDOFF_TEMPLATE.md)
- **成果物:** 意味ベースのトークン、部品・Variants・状態一覧、実装対応表
- **完了条件:** トークンとUI状態が再利用可能で、既存テーマとの関係・アクセシビリティが明確。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[採用デザイン・既存トークン] からデザインシステムを設計してください。
色、文字、余白、角丸、影、モーション、ブレークポイントの意味ベースのトークンを整理し、ボタン、カード、入力等のVariantsと通常・focus・disabled・loading・error等の必要な状態を定義してください。
既存のデザインシステムを優先し、重複や無断置換を避けてください。Figmaを使う場合は対象ファイルと編集権限を確認し、未承認の共有ライブラリを変更・公開しないでください。
成果物はトークン表、部品仕様、アクセシビリティ確認、コードとの対応表です。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 07. 既存アプリへの実装

- **担当AI:** Codex
- **推奨Skills・ツール:** Frontend Design Premium、react-best-practices、Figma: figma-design-to-code、Supabase/Postman（必要時）
- **参照資料:** [Handoff](DESIGN_HANDOFF_TEMPLATE.md)、[Codex実践](../docs/CODEX_TIPS_JA.md)、[UI設計](../docs/UI_DESIGN_TIPS_JA.md)、[セキュリティ](../docs/SECURITY_TIPS_JA.md)
- **成果物:** 実装計画、最小差分、テスト結果、PR
- **完了条件:** 承認範囲内の実装・既存機能の回帰・必須CIが確認され、未確認を報告。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[対象リポジトリ・承認済みHandoff・変更範囲] を確認してください。
まずREADME、AGENTS.md、package.json、既存ルート、テーマ、CI、必要な認証導線を読み取り、変更予定ファイル・リスク・検証方法を示してください。存在しない資料は記録してください。
実装の承認を得ている範囲のみfeatureブランチで変更し、既存認証・DB・保存機能・テーマを維持してください。実在するリンク先と操作を接続し、不要な依存追加を避けてください。
lint、型チェック、関連テスト、build、画面と主要導線の回帰確認を実施し、コマンドと結果を記録してください。
既存ルールに沿ってPRを作成してください。mainへの直接Push、承認外のマージ・デプロイ、DB・秘密・権限変更は行わないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 08. デザインレビュー・品質検証

- **担当AI:** Work / Codex
- **推奨Skills・ツール:** Product Design: audit、design-qa、UI UX Designer: accessibility-audit、usability-testing、Playwright
- **参照資料:** [UI設計](../docs/UI_DESIGN_TIPS_JA.md)、[公開チェック](WEBSITE_LAUNCH_CHECKLIST.md)、[Handoff](DESIGN_HANDOFF_TEMPLATE.md)
- **成果物:** 画面・操作の検証表、優先度付き指摘、再現条件・修正案
- **完了条件:** 主要導線、代表幅、操作状態、アクセシビリティの証拠と未確認が記録される。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[Preview URL・採用デザイン・対象コミット] を比較して読み取り専用レビューをしてください。
利用できるブラウザで320/390/768/1440 CSS px等を確認し、主要CTA、登録・ログイン、フォーカス、文字拡大、低減モーション、エラー・空状態、横はみ出しを検証してください。
各指摘に重要度、根拠となる画面・コード、再現条件、最小修正案、再検証方法を付けてください。実機とエミュレーション、実測と推測を区別してください。
必須CIと既存機能の回帰結果はCodexの実行記録を照合し、未実施をPASSにしないでください。この依頼だけでは修正・公開しないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 09. 公開前チェック

- **担当AI:** Codex / Work
- **推奨Skills・ツール:** react-best-practices、Playwright、Lighthouse、採用環境のVercel deployments-cicd / Render render-deploy
- **参照資料:** [公開チェック](WEBSITE_LAUNCH_CHECKLIST.md)、[セキュリティ](../docs/SECURITY_TIPS_JA.md)、[アプリ脆弱性](../docs/APP_VULNERABILITY_TIPS_JA.md)
- **成果物:** 公開判定、検証証拠、未解決リスク、復旧計画
- **完了条件:** 公開可否を根拠付きで判断し、必須CI失敗・重大リスクを公開阻止条件とする。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[対象コミット・Preview・公開先] の公開前チェックを実施してください。今回は公開・設定変更を行わないでください。
WEBSITE_LAUNCH_CHECKLIST.mdを用い、コンテンツ、CTA、レスポンシブ、アクセシビリティ、性能、SEO、認証・認可、秘密情報、利用許諾、必須CIを対象範囲に応じ確認してください。
各項目をPASS / FAIL / 未確認 / 対象外に分け、根拠、環境、日付、残リスクを記載してください。
公開手順、復旧手順、公開後の確認項目を提示し、重大な未解決問題があれば公開不可としてください。公開・課金・DNS・本番DB変更は別途承認します。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

## 10. 既存サイトのリニューアル

- **担当AI:** ChatGPT / Work（調査・設計）、Codex（承認後の実装）
- **推奨Skills・ツール:** Product Design: audit、research、ideate、UI UX Designer: redesign-makeover、react-best-practices
- **参照資料:** [15工程](WEB_DIRECTION_TIPS_JA.md)、[Brief](DESIGN_BRIEF_TEMPLATE.md)、[UI設計](../docs/UI_DESIGN_TIPS_JA.md)、[Handoff](DESIGN_HANDOFF_TEMPLATE.md)
- **成果物:** 現状監査、課題と優先度、改善案、比較試作、移行・検証計画
- **完了条件:** 維持する機能・URL・コンテンツと改善対象が明確で、移行リスクと再検証方法がある。

コピー用プロンプト:

```text
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/WEB_DIRECTION_PROMPTS_JA.md
https://github.com/iwasaki-hub/codex-tips/blob/main/direction/AI_WORKFLOW_JA.md

[既存サイトURL・対象リポジトリ・リニューアル目的] を基に、まず現状の画面と主要フローを読み取り専用で監査してください。
利用者の課題、情報階層、モバイル、アクセシビリティ、性能、既存ブランドを確認し、根拠のある改善案を優先度付きで3件以内にまとめてください。
維持する機能、URL、SEO、認証、コンテンツと変更範囲を整理し、複数のデザイン案・必要な試作を比較してください。閲覧できない画面は未確認としてください。
採用案確定後にHandoffと移行・回帰・復旧計画を作成してください。既存コード、公開設定、本番データはこの段階では変更しないでください。
共通ルール: 参照資料と利用可能なSkillsを確認し、取得不可・未検証は明記してください。対象案件の既存ルールと承認範囲を優先してください。
```

関連: [Webディレクション目次](README.md) / [AIワークフロー](AI_WORKFLOW_JA.md) / [既存開発プロンプト](../templates/PROMPTS.md)
