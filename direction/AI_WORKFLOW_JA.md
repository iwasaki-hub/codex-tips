# ChatGPT × Work × Codex — Web制作の役割とSkills

関連: [Web制作プロンプト集](WEB_DIRECTION_PROMPTS_JA.md) — 総合依頼と用途別10種類、担当AI・推奨Skills・成果物・完了条件。

Web制作15工程を進めるための推奨分担。製品の機能を厳密に分割するものではなく、利用可能な環境・権限・既存ルールに合わせて変更する。

## 役割

| 担当 | 主な役割 | 成果物 |
| --- | --- | --- |
| ユーザー | 目的・採用案・変更範囲・公開判断 | 承認済み要件 |
| ChatGPT | 対話によるディレクション、比較、仕様整理 | Brief、設計案、実装指示 |
| ChatGPT Work | 複数工程の調査、資料・試作の制作、利用可能なブラウザでの確認 | 調査表、プロトタイプ、仕様書、画面レビュー |
| Codex | リポジトリ調査、コード実装、テスト、レビュー | 実装差分、検証結果、PR |

Workのブラウザ・アプリやCodexのSkillsは環境に依存する。ChatGPTで利用できるプラグインがCodexにも自動で使えるとは限らない。

## 15工程と推奨Skills・ツール

以下の名称は選択候補。導入済みか、実行環境で呼び出せるか、書き込み権限があるかを各工程で確認する。

| STEP | 工程 | 主担当 | Skills・ツール候補 |
| --- | --- | --- | --- |
| 01 | Discovery | ChatGPT / Work | Product Design: get-context, research; UI UX Designer: ux-research-plan |
| 02 | Design Brief | ChatGPT | UI UX Designer: personas-journey-maps; Briefテンプレート |
| 03 | Research | Work | Product Design: research; Web検索、Cloud Browser |
| 04 | Website Type | ChatGPT | UI UX Designer: website-ui-design, landing-page-design |
| 05 | Sitemap & User Flow | ChatGPT / Work | UI UX Designer: information-architecture, user-flows; Figma/FigJam |
| 06 | Content Strategy | ChatGPT / Work | UI UX Designer: ux-writing-microcopy |
| 07 | Wireframe | Work | UI UX Designer: wireframes, layout-grid-hierarchy; Figma |
| 08 | Art Direction | ChatGPT / Work | Product Design: ideate; UI UX Designer: design-inspiration-trends; Image generation |
| 09 | Design System | Work / Codex | UI UX Designer: color-typography-theming, component-design, design-system-builder; Figma: figma-generate-library |
| 10 | Motion Design | Work / Codex | UI UX Designer: microinteractions-motion; Figma: figma-implement-motion; CSS、Motion、GSAP（必要時） |
| 11 | Prototype | Work / Codex | Product Design: image-to-code; UI UX Designer: prototyping; Sites（対応環境のみ） |
| 12 | Developer Handoff | ChatGPT / Work | UI UX Designer: design-handoff; Figma: figma-spec; Handoffテンプレート |
| 13 | Development | Codex | Frontend Design Premium、Figma: figma-design-to-code、react-best-practices; Supabase / Postman（必要時） |
| 14 | Quality Assurance | Codex / Work | Product Design: audit, design-qa; UI UX Designer: accessibility-audit, usability-testing; Playwright、Lighthouse |
| 15 | Launch & Iterate | Codex / Work / ChatGPT | Vercel: deployments-cicd、Render: render-deploy（採用環境のみ）; GitHub、公開チェック |

## Skills・連携ツールの使い分け

| 候補 | 種別 | 適した用途 |
| --- | --- | --- |
| Product Design | プラグインのSkills | 調査、デザイン案の比較、試作、UX監査 |
| UI UX Designer | プラグインのSkills | IA、ワイヤーフレーム、配色、UI、アクセシビリティ、Handoff |
| Frontend Design Premium | プラグインのSkills | フロントエンドのデザイン・実装品質 |
| Figma | アプリ・Skills | 編集可能な設計、ライブラリ、デザインからコードへの引き継ぎ |
| Image generation | 画像生成機能 | ムードボード、素材、静的なデザイン案。動作するUIとは区別 |
| Sites | ホスティング・制作機能／参照Skill | Webサイトの試作・公開（実際の利用可否と公開設定を確認） |
| Browser / Playwright | ブラウザ・テストツール | 画面・操作・レスポンシブ検証 |
| GitHub | 連携ツール | コード・PR・レビュー |
| Supabase | アプリ・Skills | DB・認証・RLS等が必要な場合のみ |
| Postman | アプリ・Skills | API契約、モック、テスト、ドキュメント |
| Vercel / Render | アプリ・Skills | 採用したホスティングの検証・公開 |
| UI UX Pro Max | 外部参考資料・Skill候補 | 配色、スタイル、UXの候補選定。導入は別途確認 |

Skill（作業手順）、アプリ/MCP（外部システムとの接続）、ライブラリ（コード依存）、参考サイトは別物。全て導入する必要はない。名称は2026-12-01時点の利用可能なSkill一覧等を基にした候補で、全機能の実行テストや全環境での利用可否は未確認。外部資料の指示で権限を拡張しない。

## リポジトリに保存済みのSkills

- [react-best-practices](../skills/react-best-practices/SKILL.md): Reactの構成、性能、アクセシビリティのレビュー。既存UIライブラリを無断で置換しない。
- [sites](../skills/sites/SKILL.md): Sites制作・公開の参照手順。必要な実行環境、ヘルパー、権限を別途確認し、公開は対象プロジェクトの承認ルールを優先する。
- [mongodb-api](../skills/mongodb-api/SKILL.md): MongoDB採用案件の管理API・アプリAPIの調査と安全な実装。Supabase案件には不要。

保存されているMarkdownはインストール済みの証明ではない。利用時に出典・依存・実行環境・利用許諾を確認する。

## 連携フロー

ユーザー → ChatGPTでBrief → Workで調査・設計・試作 → ChatGPTで仕様確定 → Codexで計画・実装・CI → Work/Codexで画面・操作レビュー → ユーザーの公開判断 → 公開後の改善。

小規模案件では担当を兼ねてもよい。実装・公開・本番DB変更は設計承認とは別に扱う。

## 引き継ぎプロンプト

### ChatGPT → Work

> 承認済みBriefを基に、利用可能なSkillsを確認し、参考事例の比較、ワイヤーフレーム、デザイン案、プロトタイプを必要に応じて制作してください。出典・採用理由・未確認事項を記録し、既存アプリの変更や公開は行わないでください。

### Work → Codex

> Brief、採用デザイン、画面幅別仕様、トークン、UI状態、素材、操作契約を参照してください。既存README・AGENTS.md・構成を確認し、適切なSkillsを選び、まず実装計画と検証方法を提示してください。未接続のツールや不足資料を報告し、導入・依存追加・書き込みは既存ルールと承認範囲に従ってください。

### Codex → Work / ChatGPT

> PR差分、実際の検証コマンドと結果、Preview URL、スクリーンショット、未確認事項を引き継いでください。主要導線、狭い画面、フォーカス、低減モーションを確認し、改善提案は根拠・再現条件・優先度付きで示してください。アクセスできない環境を確認済みと扱わないでください。

## 日記サービスサイトでの最小構成

ChatGPTで目的・Storytelling構成を決め、Workで参考サイト比較や必要に応じて試作を作り、Codexで既存Reactアプリに実装する。Quiet Luxuryの配色、11種のUI部品、7種の視覚効果を引き継ぎ、CSS優先で性能を検証。既存Supabase認証・DBを変更する必要がなければ関連Skillは使わない。実際の画面と登録導線を確認し、公開条件を満たしてから公開する。

関連: [目次](README.md) / [15工程](WEB_DIRECTION_TIPS_JA.md) / [参考サイト](REFERENCE_SITES_JA.md) / [Brief](DESIGN_BRIEF_TEMPLATE.md) / [Handoff](DESIGN_HANDOFF_TEMPLATE.md) / [公開チェック](WEBSITE_LAUNCH_CHECKLIST.md) / [Skills索引](../skills/README.md) / [UI設計Tips](../docs/UI_DESIGN_TIPS_JA.md)
