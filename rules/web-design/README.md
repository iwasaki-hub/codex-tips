# 共通Webデザインルール

**版 1.1.0** · [変更履歴](CHANGELOG.md)

Webサイト・WebアプリのUI設計、実装、レビュー、保守に使用します。導入先で適用画面、採用版、対象環境、WCAGの適合目標を明示します。このルール集のアクセシビリティの目標は **WCAG 2.2 レベルAA** です。AA適合を表明するには、対象のページ全体と一連の手続きを含め、規格の適合要件を満たす必要があります。 [WCAG 2.2 適合要件](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#conformance-reqs)

## 参照先

| 作業 | 文書 |
| --- | --- |
| AIで着手・引き継ぎ | [AI運用](AI.md) |
| 画面設計、トークン、レイアウト、文字、レスポンシブ、部品 | [設計](DESIGN.md) |
| UX心理学、継続利用、倫理的デザイン | [UX・行動デザイン](UX.md) |
| WCAG達成基準の確認 | [アクセシビリティ](ACCESSIBILITY.md) |
| 性能、国際化、テスト、完了判定 | [品質検証](QUALITY.md) |
| 導入、版固定、更新、例外 | [運用](OPERATIONS.md) |
| 記録用テンプレート | [設計書](templates/DESIGN_SPEC.md) · [UIレビュー](templates/UI_REVIEW.md) · [PRチェックリスト](templates/PR_CHECKLIST.md) · [例外申請](templates/EXCEPTION_REQUEST.md) |

## 区分と重要度

- **規格要件**は、採用した適合レベルと適用条件に応じて達成基準本文で判定します。各ルールに達成基準番号とA・AA・AAAの区分を示します。
- **推奨**は、公式ガイドなどに基づく設計・検証の指針です。採否と理由を変更の影響に応じて記録します。
- **プロジェクト設定**は、導入先で決める値や運用です。採用した内容は導入先のPRレビュー基準に反映します。
- **必須**は適用範囲の完了判定項目です。**重要**は設計・レビュー時に採否を判断する項目です。**改善**は利用者や状況に合わせて検討します。

既存の [UIデザインTips](https://github.com/iwasaki-hub/codex-tips/blob/6ea28aea751fee362e14f04aa8345faa9b447cca/docs/UI_DESIGN_TIPS_JA.md) は設計上の選択肢と参考例、[Webディレクションガイド](https://github.com/iwasaki-hub/codex-tips/blob/6ea28aea751fee362e14f04aa8345faa9b447cca/direction/README.md) は企画・引き継ぎ・公開の工程に活用できます。共通ルールのテンプレートには、既存成果物へのリンクと検証証跡を記録できます。

## 公式資料

| 資料 | 使用範囲 |
| --- | --- |
| [W3C WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) | 2024年12月12日版のW3C勧告と達成基準 |
| [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/) | ウィジェットの操作パターンと実装例 |
| [U.S. Web Design System](https://designsystem.digital.gov/design-tokens/) | トークンとタイポグラフィの考え方 |
| [GOV.UK Design Principles](https://www.gov.uk/guidance/government-design-principles) | 利用者ニーズ、検証、反復 |
| [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines.md) | Appleプラットフォームの設計上の参考 |
| [Google Material Design 3](https://m3.material.io/) | 本サイト本文の取得は未確認。[Android Developersの公式資料](https://developer.android.com/codelabs/adaptive-material-guidance)で確認できた適応レイアウトの考え方を参照 |
| [Google web.dev Web Vitals](https://web.dev/articles/vitals) | 性能指標の目安と計測 |
| [W3C Internationalization](https://www.w3.org/International/quicktips/) | 言語、文字コード、書式、方向 |
| [W3C WAI Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/) | 人による評価とツールの位置づけ |
