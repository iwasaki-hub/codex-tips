# UI Components — UIコンポーネント用語集

関連: [Webディレクション実践ガイド](../direction/README.md) — 企画から情報設計、デザイン、実装、公開・改善までの制作フローとテンプレート。

UIの名称を調べ、デザイン例を探し、Codexに具体的な実装指示を出すための日本語リファレンスです。

関連資料: [UIデザイン設計Tips](../docs/UI_DESIGN_TIPS_JA.md) / [テーマ集](../theme/)

- [Webサイトの種類・構成 用語集](WEBSITE_TYPES_JA.md) — サイトの目的別分類、ページ構成、Codexへの指示例

## 参考サイト

| サイト | 用途 |
| --- | --- |
| [The Component Gallery](https://component.gallery/components/) | UI部品の名称・別名・デザイン事例 |
| [Component Gallery（日本語）](https://component-gallery.letty.work/) | 日本語のUI用語・画面パターン |
| [Mobbin Design Glossary](https://mobbin.com/glossary) | モバイルアプリを中心としたUI用語と事例 |
| [FreeDesignMD](https://freedesignmd.com/lexicon) | レイアウト・視覚表現・デザイン用語 |
| [shadcn/ui](https://ui.shadcn.com/docs/components) | React向けコンポーネントと実装例 |
| [デジタル庁デザインシステム](https://design.digital.go.jp/dads/) | 日本語の設計・アクセシビリティ資料 |
| [components.build](https://www.components.build/) | コンポーネント設計の考え方 |
| [UI UX Pro Max](https://uupm.cc/) | AI向け総合UI/UX設計リファレンス。デザインスタイル、配色、フォントの組み合わせ、グラフ、LP構成、UXガイドライン、React等の技術別設計 |

リンクは参考候補です。2026-11-30時点での個別ページの到達性、ライセンス、料金、掲載内容は未再確認。利用前に公式サイトで確認してください。外部サイトのコードや画像を無条件に転載しないでください。

UI UX Pro Maxは2026-11-30に公式サイト本文を確認。サイトの種類や目的に合わせたデザイン候補の選定に利用できる。既存テーマ・アクセシビリティ基準を優先し、提案は実装前に検証する。外部Skillの導入・実行、対応バージョン、ライセンス、デモ動作は未確認。利用時は公式の最新手順を確認する。

## UIコンポーネント

| 英語 | 日本語・用途 | 設計時の注意 |
| --- | --- | --- |
| Card | 情報をまとめるカード | 見出しと操作の階層を明確に |
| Accordion | 開閉式コンテンツ | 展開状態を通知する |
| Tabs | 同じ領域の表示切り替え | 選択状態とキーボード操作 |
| Modal / Dialog | 一時的な対話画面 | フォーカス管理・閉じる操作 |
| Bottom Sheet | 下から現れるパネル | Safe Area・スクロール・閉じる操作 |
| Toast | 一時的な通知 | 重要情報は消える通知だけに頼らない |
| Sidebar | 側面のナビゲーション | モバイルでの代替導線 |
| Carousel | スライド型の表示 | 自動再生の停止・操作手段 |
| Bento Grid | 大小のタイル型配置 | 読み順・狭い画面での再配置 |
| Skeleton | 読み込み中の仮表示 | エラー・空状態と区別する |
| Popover | 要素付近に出る小窓 | 内容に応じたフォーカス管理 |
| FAB | 浮遊する主要操作ボタン | 他の操作や本文を隠さない |
| Button | 操作ボタン | 操作とリンクを使い分ける |
| Input / Textarea | 文字入力 | ラベル・エラー・入力保持 |
| Select / Combobox | 選択入力 | 選択肢・検索・キーボード操作 |
| Checkbox / Radio / Switch | 選択・切り替え | 目的に応じて使い分ける |
| Tooltip | 補足説明 | 必須情報をツールチップだけに置かない |
| Badge | 状態や分類の表示 | 色だけで意味を伝えない |
| Breadcrumb | パンくずリスト | 現在位置を明示 |
| Pagination | ページ分割 | 現在ページと移動先を明示 |

## LP・ECサイトのセクション

| 英語 | 意味 |
| --- | --- |
| Hero Section | ページ冒頭の主訴求領域 |
| Product Showcase | 商品展示 |
| Product Grid | 商品一覧 |
| Floating Navbar | 浮遊型ナビゲーション |
| Sticky Header | スクロール追従ヘッダー |
| Storytelling Section | ブランドの物語・背景 |
| Brand Values | ブランドの価値観 |
| Social Proof | 実在する評価・実績による信頼形成 |
| CTA (Call to Action) | 購入・登録などへの行動喚起 |
| Membership CTA | 会員登録への誘導 |
| FAQ | よくある質問 |
| Footer | ページ末尾の補助情報 |

## デザイン表現・設計用語

| 英語 | 意味 |
| --- | --- |
| Glassmorphism | 半透明・ぼかしを使ったガラス風表現 |
| Liquid Glass | 光沢・屈折感などを伴う液体ガラス風表現（特定製品の実装と同一とは限らない） |
| Quiet Luxury | 控えめで洗練された高級感 |
| Microinteraction | 操作に伴う小さな反応 |
| Parallax | 視差を利用したスクロール演出 |
| Responsive Design | 画面幅などに応じたレイアウト |
| Design Token | 色・余白・文字サイズなどの設計値 |
| Primitive | 基礎的なUI部品 |
| Pattern | 繰り返し使える設計パターン |
| Block | 複数の部品を組み合わせた領域 |

## Codexへの指示例

### 日記アプリ
> 既存テーマのDesign Tokenを使用し、日記一覧をCardで構成してください。モバイルでは1カラム、PCでは適切な複数カラムにし、空状態・読み込み・エラーも設計してください。既存の認証・DBは変更しないでください。

### ラグジュアリーECのLP
> Quiet Luxuryを基調とし、Floating Navbarに控えめなLiquid Glass表現を使ってください。Hero Section、Product Showcase、Storytelling Section、Brand Values、Membership CTAを構成してください。実在しない実績や限定条件は掲載せず、背景のぼかしが使えない場合も文字を読めるようにしてください。

## 実装・レビューの共通チェック

- 既存のコンポーネント・テーマ・開発ルールを優先し、不要な依存を追加しない。
- 通常・ホバー・フォーカス・無効・読み込み・空・エラー・成功のうち必要な状態を定義する。
- キーボード操作、コントラスト、ラベル、スクリーンリーダー、タッチ領域を確認する。
- iPhoneの狭い画面、Safe Area、文字拡大、横スクロールを確認する。
- 動きは prefers-reduced-motion に対応し、ガラス表現には読みやすい代替背景を設ける。
- 外部のデザイン例とアクセシビリティ基準を混同しない。参考: [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/)、[WCAG 2.2](https://www.w3.org/TR/WCAG22/)。
- 実際の表示・操作を確認していない場合は未確認と記録する。

このフォルダは参考資料であり、対象アプリへの自動適用やライブラリのインストールは行いません。
