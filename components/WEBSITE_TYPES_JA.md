# Webサイトの種類・構成 用語集

関連: [Webディレクション実践ガイド](../direction/README.md) — 企画から情報設計、デザイン、実装、公開・改善までの制作フローとテンプレート。

Webサイトを企画するとき、目的に合うサイトの種類を選び、必要な画面・セクション・コンポーネントをCodexに指示するための資料です。

参考候補: [fumufumuUI — UI・Webデザイン用語集【サイトの種類＆構成編】](https://fumufumuui.com/posts/ui-web-design-glossary-site-types-structure)
確認日: 2026-11-30。指定記事はページ名を確認できたものの本文を取得できなかったため、以下は記事の要約・転載ではなく、一般的なWeb設計知識に基づく独自の整理です。原記事との照合は未確認です。

関連: [UIコンポーネント用語集](README.md) / [テーマ集](../theme/) / [WebGL](../webgl/) / [UIデザイン設計Tips](../docs/UI_DESIGN_TIPS_JA.md)

## 1. サイトの種類

| 日本語 | 英語 | 主な目的 | 代表的な構成 | 主なCTA |
| --- | --- | --- | --- | --- |
| コーポレートサイト | Corporate Website | 企業の信頼形成・情報提供 | 企業概要、事業、ニュース、問い合わせ | 問い合わせ |
| サービスサイト | Service Website | サービス理解・利用獲得 | 特徴、利用例、料金、FAQ | 申し込み |
| ランディングページ | Landing Page (LP) | 特定の行動への誘導 | Hero、価値提案、根拠、FAQ、CTA | 登録・購入 |
| ECサイト | E-commerce Website | 商品販売 | 商品一覧、詳細、カート、決済、注文履歴 | カートに入れる |
| ブランドサイト | Brand Website | ブランド認知・世界観の訴求 | コンセプト、コレクション、ストーリー | 商品・サービスを見る |
| キャンペーンサイト | Campaign / Microsite | 特定企画の告知・参加促進 | 企画概要、参加条件、期間、応募 | 応募する |
| 採用サイト | Careers / Recruitment Website | 応募者の獲得 | 仕事紹介、社員紹介、募集要項、選考 | 応募する |
| ポートフォリオサイト | Portfolio Website | 制作実績・能力の提示 | 作品一覧、事例詳細、プロフィール | 相談する |
| ブログ | Blog | 継続的な情報発信 | 記事一覧、記事詳細、カテゴリ | 記事を読む |
| オウンドメディア | Owned Media | 自社情報発信・読者との接点 | 特集、記事一覧、検索、カテゴリ | 関連記事を読む |
| ポータルサイト | Portal Website | 情報・サービスへの入口 | 検索、カテゴリ、リンク集 | 探す |
| コミュニティサイト | Community Website | 利用者同士の交流 | 投稿、コメント、プロフィール、通報 | 投稿する |
| 会員サイト | Membership Website | 会員限定サービスの提供 | 登録、ログイン、会員ページ、設定 | 登録・ログイン |
| Webアプリ | Web Application | ユーザーの作業・課題解決 | 認証、ホーム、入力、一覧、設定 | 主要タスクを実行 |
| 管理画面 | Admin Dashboard | 運用・管理業務 | KPI、テーブル、フィルター、編集 | 管理操作 |
| ヘルプサイト | Help Center / Knowledge Base | 自己解決の支援 | 検索、カテゴリ、記事、問い合わせ | 解決方法を探す |
| ドキュメントサイト | Documentation Website | 技術・利用手順の提供 | サイドバー、検索、ガイド、APIリファレンス | 手順を読む |

これらは排他的な分類ではない。ECサイト内にLPやブランドページ、Webアプリに公開サービスサイトを置くこともできる。LPは広告などの到達先という広い意味でも使われるが、ここでは特定の行動を促すページを指す。

## 2. サイト構成の用語

| 用語 | 意味 |
| --- | --- |
| Sitemap | ページと階層の設計図 |
| Information Architecture (IA) | 情報の分類・構造・探しやすさの設計 |
| User Flow | ユーザーが目的を達成するまでの画面・操作の流れ |
| Homepage / Top Page | サイトの主要な入口 |
| Category Page | 分類別に情報をまとめるページ |
| Listing Page | 商品・記事などの一覧 |
| Detail Page | 個別の情報を示す詳細ページ |
| Global Navigation | サイト全体の主要な移動手段 |
| Local Navigation | 特定領域内の移動手段 |
| Breadcrumb | 階層上の現在位置を示すナビゲーション |
| Header | ページ上部の共通領域 |
| Hero / First View | 冒頭の主訴求領域。First Viewはスクロール前に見える範囲 |
| Main Content | ページの主要な内容 |
| Sidebar | 補助情報や操作を配置する側面領域 |
| Section | テーマごとに分けた内容のまとまり |
| CTA | 行動喚起 |
| Footer | ページ末尾の共通領域 |
| Wireframe | 情報配置と導線を示す設計図 |

サイトの目的による分類と、画面構成・技術による分類を混同しない。SPA、MPA、SSG、SSRは実装方式に関する用語であり、ECやLPとは別の観点で選択する。

## 3. 目的別の構成例

- 登録獲得型LP: Header → Hero → Benefits → How it works → FAQ → Signup CTA → Footer
- ECサイト: Home → Product Listing → Product Detail → Cart → Checkout → Order Confirmation
- 日記Webアプリ: Landing Page → Signup / Login → Diary Home → Entry Editor → History → Settings
- コーポレートサイト: Home → About → Services → News → Contact

## 4. Codexへの指示テンプレート

> サイトの種類: [LP / EC / Webアプリなど]
> 目的: [ユーザーが達成する行動]
> 対象: [想定利用者・端末]
> 構成: [必要なページ・セクション]
> テーマ: [既存のテーマ・Design Token]
> UI部品: [Card / Tabs / Dialogなど]
> 制約: 既存の開発ルールと認証・DBを優先。未実装機能や架空の実績を掲載しない。
> 完了条件: 主要導線、モバイル表示、キーボード操作、エラー・空・読み込み状態、既存のlint・型チェック・buildを検証し、未確認事項を報告する。

### SimpleDiaryの場合

公開LP（登録獲得）とログイン後のWebアプリ（日記の入力・閲覧）は目的が異なるため、画面構成を分ける。Goldなど既存テーマを共有し、登録後は最初の日記を書ける導線を優先する。認証・DBの実装状況は対象リポジトリで確認する。

### ラグジュアリーECの場合

ブランドサイトの世界観とECの購買導線を組み合わせる。Hero、Product Showcase、Storytelling、Brand Values、Membership CTAを候補にし、商品価格、購入条件、決済への導線を明確にする。WebGLは必要な演出に限定し、静止画像の代替表示を用意する。

本資料は設計用の参考情報であり、アプリの実装や設定変更を自動で実行しない。
