# Webデザイン設計・実装基準
## MUST
- 対象ユーザー、主要タスク、成功条件、ブランドの方向性を定義する。情報の優先順位と主要CTAを明確にし、不要な装飾や情報を削る。
- 近接・整列・反復・対比を用い、視線誘導と読み順を整える。既存の優れた画面を基準にし、無断で全面再設計しない。
- 色、文字、余白、角丸、影、動き、重なり順を意味のあるトークンとして管理する。既存トークンを再利用し、新規値の理由を記録する。色は背景・文字・操作・状態などの役割で命名する。
- ボタン、入力、カード、ナビゲーション等の共通部品を優先する。必要な通常・hover・focus・pressed・disabled・loading・empty・error・success状態を定義する。機能しない操作を完成扱いしない。
- 柔軟なレイアウトで狭幅から広幅まで対応し、長文、日本語、翻訳、文字拡大、キーボード、Safe Area、固定UIとの重なりを確認する。RTLは対象言語に応じて対応する。
- WebではセマンティックHTMLを優先し、WCAG 2.2 AAを目標にする。通常文字4.5:1、大きな文字3:1、対象となる非テキスト要素3:1のコントラスト、操作ターゲット24×24 CSS px（規格上の例外あり）、キーボード操作、可視フォーカス、ラベル、代替テキスト、エラー回復、色以外の状態表現を確認する。320 CSS px相当のリフロー（規格上の例外あり）、200%文字拡大も確認する。動きを減らす設定を尊重する。
- 画像・フォント・JSを必要量に抑え、画像の寸法を確保する。性能劣化を測定する。
- 参考サイトの素材・ブランドを無断転用しない。操作を誤認させるダークパターンを避ける。
## SHOULD
- 余白は4/8px系、本文16px程度・日本語行間1.6〜1.8、タッチ領域44〜48px程度を出発点とし、製品に合わせる。これらは国際規格の一律必須値ではない。
- 色数や書体を絞り、見出し階層を明確にする。60:30:10や12カラムは任意の設計手法であり強制しない。
- モバイル優先、コンポーネント駆動、段階的拡張を採用する。Atomic Designは必要に応じて使い、過剰な抽象化を避ける。
- 参考画面を複数比較し、採用理由を説明する。実ユーザーのタスク検証で改善する。
## 根拠
規格: [WCAG 2.2](https://www.w3.org/TR/WCAG22/)。
実装指針: [ARIA APG](https://www.w3.org/WAI/ARIA/apg/)、[Responsive Design](https://web.dev/learn/design)、[Core Web Vitals](https://web.dev/articles/vitals)。
参考設計体系: [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/)、[Material Design](https://m3.material.io/)、[GOV.UK](https://design-system.service.gov.uk/)、[USWDS](https://designsystem.digital.gov/)、[NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/)。
Webとネイティブの要件を混同しない。各リンクの最新内容は採用時に確認する。
