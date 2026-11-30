# Design Handoff — Codex実装指示テンプレート

関連: [Web制作プロンプト集](WEB_DIRECTION_PROMPTS_JA.md) — 総合依頼と用途別10種類、担当AI・推奨Skills・成果物・完了条件。

## コピー用プロンプト

> 対象: [リポジトリ・画面・既存ルート]
>
> 目的 / 対象ユーザー / 主なタスク: [...]
>
> 参照: [承認済みBrief、ワイヤーフレーム、プロトタイプ、素材]
>
> サイトの種類 / 構成 / コンテンツ: [...]
>
> UIコンポーネントと状態: [通常、hover、focus、disabled、loading、empty、error、successの必要分]
>
> Design Tokens: [背景・文字・主要操作・余白・フォント等]
>
> Motion: [適用箇所、時間、強度、低減モーション、代替表示]
>
> 操作契約: [CTAの実ルート、フォーム、Carousel、Accordion、エラー回復]
>
> レスポンシブ: [狭い画面、PC、文字拡大、Safe Area、キーボード]
>
> 素材: [実画像、代替テキスト、ライセンス、未確認事項]
>
> 変更範囲 / 禁止事項: [...]
>
> Done when: [操作、表示、lint、型チェック、テスト、build、回帰検証]
>
> まずREADME、AGENTS.md、package.json、既存ルーティング・テーマ・CIを必要な範囲で読み、実装計画、変更ファイル、リスク、検証方法を提示してください。存在しない資料は記録してください。
>
> 明示的な実装指示後、既存ルールに沿ってfeatureブランチで最小差分を実装し、検証結果と未確認事項を区別してPRを作成してください。無断でmainへ直接Push、マージ、デプロイ、DB・認証・秘密情報・権限変更をしないでください。

## 利用するSkills

[AIツールの役割と15工程別Skills](AI_WORKFLOW_JA.md)から対象に合うものを選び、実行環境・権限・既存ルールを確認する。未導入のSkillや依存は無断で追加しない。

## 引き継ぎ時に添付する成果物

- Briefと選択済みデザイン、画面幅別の仕様
- UI状態・リンク先・操作結果の仕様
- 確認済みコンテンツ、素材、トークン
- 検証コマンド、受入条件、未決定事項

参考: [目次](README.md) / [Brief](DESIGN_BRIEF_TEMPLATE.md) / [既存プロンプト](../templates/PROMPTS.md) / [Codex実践Tips](../docs/CODEX_TIPS_JA.md) / [公開チェック](WEBSITE_LAUNCH_CHECKLIST.md)
