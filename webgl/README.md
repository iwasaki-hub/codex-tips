# WebGL・3D・視覚効果リファレンス

ReactでWebサイトやLPを開発する際の日本語用語集・参考サイト・Codex指示例。
関連: [UIコンポーネント](../components/README.md) / [テーマ集](../theme/) / [UIデザインTips](../docs/UI_DESIGN_TIPS_JA.md)

## 技術・ライブラリ

| 名称 | 役割 |
| --- | --- |
| WebGL | canvas上でGPUを利用する2D・3D描画API |
| WebGL 2 | OpenGL ES 3.0を基盤とするWebGLの後継API |
| WebGPU | GPU描画・計算向けの別の新しいAPI。対応環境を確認する |
| Three.js | 3Dシーンや描画を抽象化するJavaScriptライブラリ |
| React Three Fiber (R3F) | Three.jsのReactレンダラー |
| Drei | R3F向けの補助コンポーネント |
| GLSL | WebGLのシェーダー言語 |
| WGSL | WebGPUのシェーダー言語 |
| GSAP | JavaScriptアニメーションライブラリ。WebGL必須ではない |
| CSS / SVG | 通常のUI、軽量な装飾や動きに適する |

## 3D・視覚効果の用語

| 用語 | 意味 |
| --- | --- |
| Scene | 物体や照明を配置する空間 |
| Camera | 視点と投影 |
| Mesh | 形状と材質を持つ描画対象 |
| Geometry | 頂点などの形状情報 |
| Material | 表面の描画特性 |
| Texture | 表面等に適用する画像・データ |
| Shader | GPU上で動く描画等のプログラム |
| Vertex Shader | 頂点の位置等を計算 |
| Fragment Shader | フラグメントの色等を計算 |
| Uniform | シェーダーに渡す共通パラメータ |
| PBR | 物理ベースの材質・照明表現 |
| Environment Map / HDRI | 周囲の環境光・反射の表現に使う画像 |
| glTF / GLB | 3Dモデルの交換・配布形式 |
| Reflection | 反射 |
| Refraction | 屈折 |
| Transmission | 光の透過 |
| Fresnel Effect | 視線角度に応じた反射の変化 |
| Post-processing | 描画後に適用する効果 |
| Bloom | 明るい部分の光のにじみ |
| Depth of Field | 被写界深度を模したぼけ |
| Particle System | 多数の粒子を使った演出 |
| Fluid Simulation | 液体の流れを模した計算・演出 |
| Displacement | 頂点等の位置を変える表現 |
| Noise | 不規則な模様や動きの生成 |
| Liquid Glass | 屈折・光沢・透明感を伴うガラス風演出。特定製品の実装と同一とは限らない |
| Glassmorphism | 半透明・背景ぼかしによるガラス風UI |
| Parallax | 視差による奥行きの演出 |
| Scroll-driven Animation | スクロールに連動する動き |

## 参考サイト

確認日: 2026-11-30。確認状態は取得できたページの範囲を示し、全デモの動作やライセンスの確認を意味しない。

| サイト | 用途 | 確認状態 |
| --- | --- | --- |
| [MDN WebGL（日本語）](https://developer.mozilla.org/ja/docs/Web/API/WebGL_API) | APIの基礎 | 本文確認 |
| [MDN WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) | 性能・互換性 | ページ取得 |
| [Three.js Examples](https://threejs.org/examples/) | 3D・シェーダーの実装例 | 一覧確認 |
| [React Three Fiber](https://r3f.docs.pmnd.rs/) | Reactで3Dを実装 | ページ取得・本文未確認 |
| [Drei](https://drei.docs.pmnd.rs/) | R3F補助機能 | ページ取得・本文未確認 |
| [WebGL Fundamentals](https://webglfundamentals.org/) | WebGLの基礎学習 | 本文確認 |
| [GSAP](https://gsap.com/docs/v3/) | アニメーション | 本文確認 |
| [MDN WebGPU](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API) | WebGPUの学習 | ページ取得 |
| [Shadertoy](https://www.shadertoy.com/) | シェーダーの参考例 | 取得不可・未確認 |
| [Codrops](https://tympanus.net/codrops/) | Web演出・チュートリアル | 取得不可・未確認 |
| [Awwwards](https://www.awwwards.com/) | Webデザイン事例 | 取得不可・未確認 |

外部コード・モデル・画像の転載や商用利用は個別のライセンスを確認する。

## CSSとWebGLの選択

| 目的 | 最初に検討する技術 |
| --- | --- |
| カード・ナビゲーション・CTA | HTML / CSS |
| 半透明・背景ぼかし | CSS backdrop-filter と不透明な代替背景 |
| 商品の立体回転 | Three.js / R3F |
| 複雑な光の屈折・反射 | Three.js / シェーダー |
| 粒子・液体の演出 | CSSで足りるか確認し、必要ならWebGL |
| スクロール演出 | CSS / GSAP |

通常のUIはDOMで構成し、WebGLは必要な演出のみに限定する。

## Codex用プロンプト

### ラグジュアリーECのLP
> 既存のReact構成、テーマ、AGENTS.mdを確認してください。Hero SectionまたはProduct Showcaseに限りThree.js / React Three Fiberによる3D商品表示や控えめなLiquid Glass演出を検討してください。通常のUIはHTML/CSSで実装し、商品情報とCTAはcanvasの外に配置してください。既存のReactとの依存互換性を確認し、WebGL非対応時や読み込み失敗時は静止画像を表示してください。iPhone Safari、キーボード操作、低減モーション、lint・型チェック・buildを検証し、未確認事項を報告してください。DBや認証設定は変更しないでください。

### 軽量な日記アプリ
> 既存テーマを維持し、CSSで控えめな背景やガラス風カードを実装してください。WebGLは必須とせず、必要性が確認できない限り依存を追加しないでください。入力と保存の操作性を優先してください。

## 実装・レビューのチェック

- 対象React・Three.js・R3Fの互換性とブラウザ対応を確認する。
- WebGLが初期化できない場合やコンテキスト喪失時にも主要機能が利用できるようにする。
- 3Dモデル・テクスチャを最適化し、遅延読み込み、解像度制限、画面外での描画停止を検討する。
- 不要なGPUリソース、イベント、アニメーションを解放する。共有リソースの寿命にも注意する。
- prefers-reduced-motion に対応し、自動演出を停止できるようにする。
- 商品名、価格、登録・購入ボタンなどはアクセシブルなDOMにも配置する。
- iPhone Safariの実機で表示・操作・発熱・電池負荷を確認する。未実施なら未確認と記録する。
- LCP・INP・CLSやフレーム時間を実測し、対象環境で評価する。固定の性能保証はしない。
- 外部素材のライセンスを確認し、実在しないブランド実績を掲載しない。

本資料は参照用であり、依存追加、実装、デプロイを自動で行うものではない。
