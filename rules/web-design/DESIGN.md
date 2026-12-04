# 設計とコンポーネント

設計書と実装の両方で、利用者の目的、採用した設計判断、操作契約を照合します。

[ルール索引](README.md)

## WD-DES-001 ユーザーの目的と主要フロー

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | 画面やフローを追加・変更する |
| ルール | 利用者、利用場面、達成したい行動、成功条件を定義する。 |
| 根拠 | [GOV.UK Design Principles](https://www.gov.uk/guidance/government-design-principles) |
| 検証方法・合格条件 | 設計書の主要タスクを開始から完了まで試し、成功の通知と失敗時の復帰経路を確認する。 |

## WD-DES-002 用途別のデザイントークン

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | 色、余白、文字、境界、動きなどの再利用値を追加する |
| ルール | 既存のトークンを優先し、操作、表面、テキスト、エラーなど用途で参照する。追加理由とテーマごとの値を記録する。 |
| 根拠 | [USWDS Design tokens](https://designsystem.digital.gov/design-tokens/) |
| 検証方法・合格条件 | 差分の再利用値をトークン定義と照合し、各採用テーマで実際の前景・背景の組み合わせを検査する。 |

## WD-DES-003 レイアウトと読み順

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | ページ構造やコンテンツの配置を変更する |
| ルール | 見出しと領域に沿って情報をまとめ、主要な操作を関連コンテンツの近くに配置する。 |
| 根拠 | [GOV.UK Design Principles](https://www.gov.uk/guidance/government-design-principles)、[Apple HIG](https://developer.apple.com/design/human-interface-guidelines.md) |
| 検証方法・合格条件 | 狭幅と広幅で主要操作を見つけられ、DOMの読み順と操作順がタスクの進行を妨げないことを確認する。 |

## WD-DES-004 文字と読みやすさ

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | 文字スタイルや本文領域を変更する |
| ルール | 本文・見出し・補助文の役割を定め、対象言語に合う書体、行間、折り返しを選ぶ。 |
| 根拠 | [USWDS Typesetting](https://designsystem.digital.gov/design-tokens/typesetting/)、[Apple HIG](https://developer.apple.com/design/human-interface-guidelines.md) |
| 検証方法・合格条件 | 対象言語とフォールバック書体で最長の見出しと本文を表示し、文字欠け、重なり、意図しない省略がないことを確認する。 |

## WD-DES-005 可変幅と入力手段

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | レスポンシブな画面や操作を変更する |
| ルール | コンテンツが収まる範囲から切替点を決め、対象端末の入力特性に合わせる。 |
| 根拠 | [Apple HIG](https://developer.apple.com/design/human-interface-guidelines.md)、[Android Developers — Material 3の適応レイアウト](https://developer.android.com/codelabs/adaptive-material-guidance) |
| 検証方法・合格条件 | 各切替点の直前・直後と中間幅で主要タスクを実行し、対象のタッチ、キーボード、ポインターで同じタスクが完了できることを確認する。 |

## WD-DES-006 コンポーネントの操作契約

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | 推奨 ／ 重要 |
| 適用条件 | 既存部品を変更するか新しい部品を導入する |
| ルール | 既存部品とネイティブHTML要素を優先し、該当する通常・フォーカス・無効・読込中・空・エラー・成功状態と遷移を定義する。複合ウィジェットは対応するAPGを参照する。 |
| 根拠 | [APG Patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)、[GOV.UK Design Principles](https://www.gov.uk/guidance/government-design-principles) |
| 検証方法・合格条件 | 各状態を再現して表示と操作を確認する。複合ウィジェットではAPGを基に決めたキー操作、初期・終了時のフォーカス、名前・役割・状態を実機能で確認する。 |

## WD-DES-007 プロジェクトのデザイン設定

| 項目 | 内容 |
| --- | --- |
| 区分・重要度 | プロジェクト設定 ／ 必須 |
| 適用条件 | 共通ルールを導入するか対象環境を変更する |
| ルール | テーマ、トークンの参照先、対象ブラウザ・端末・入力手段・言語を記録する。採用する切替点は根拠を記録する。 |
| 根拠 | [本リポジトリの運用方針](OPERATIONS.md) |
| 検証方法・合格条件 | 設定に参照先と対象環境が揃い、設計書とレビューが同じ条件を参照していることを確認する。 |
