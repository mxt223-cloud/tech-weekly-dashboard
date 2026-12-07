# Tech Daily — 2026-12-07

生成日時: 2026-12-07T11:47:05.018300+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

**概要:** anthropic/formal-mathは、Anthropic社によって公開された、Lean 4による機械検証済みの数学的形式化プロジェクトを集めたリポジトリです。各サブディレクトリが独立したLakeプロジェクトとなっており、リーマン予想の部分的な結果や計算量理論、量子アルゴリズム、不変部分空間問題などの重要な定理が形式化されています。

- 言語: Lean
- 今週のスター: 949
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- 各サブディレクトリが独立したLakeプロジェクトとして構成され、独自のツールチェーンピンやビルド手順を持つ（根拠: README冒頭）

- Palomarの提出テンプレートに沿った構成を持ち、プロジェクトごとにChallenge.leanやSolution.leanなどを配置できる（根拠: README冒頭）

- 各プロジェクトのツールチェーンピンでlake buildを実行し、信頼されたステートメントファイル外にsorryがないことを確認できる（根拠: CI）


### 利用例

- リーマンのゼータ関数の零点や計算量理論、格子暗号、不変部分空間問題に関する機械検証済みの数学的定理の確認（README明記／根拠: README冒頭）

- Palomarレジストリ向けに独自の研究や数学的証明の形式化プロジェクトを追加する（README明記／根拠: CI）


### 最初に試すこと

各サブディレクトリのプロジェクトをビルドして検証する

1. 対象のサブディレクトリに移動する（例: cd zeta23）

2. サブディレクトリの中からビルドを実行する


成功の目安: lake buildが成功し、comparator-check.shを実行した際に問題なく検証が完了すること

未確認: リポジトリ内の各プロジェクトをローカル環境でビルドする際の具体的なコマンドラインの記述がREADMEの本文中に直接書かれていない（各サブディレクトリ内でビルドを行う旨のみ記載）


## 2. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**概要:** VoltAgent/awesome-design-mdは、有名ブランドや開発者向けWebサイトの網羅的なデザインシステムを分析したDESIGN.mdファイルのコレクションです。プロジェクトに組み込むことで、AIエージェントが視覚的に一貫性のある高品質なUIを生成できるよう支援します。

- 言語: 不明
- 今週のスター: 5939
- ライセンス: MIT
- AI分析状態: ok

### できること

- 有名ウェブサイトから抽出された134件以上のDESIGN.mdファイルを提供します。（根拠: README冒頭）

- AIエージェントがプロジェクトの見た目を理解し一貫性を保つためのプレーンテキストによるデザインシステム定義を提供します。（根拠: What is DESIGN.md?）

- 各サイトのDESIGN.mdに加え、カラーパレットやタイポグラフィ、ボタンなどを確認できるプレビュー用HTMLファイルを含んでいます。（根拠: What's Inside Each DESIGN.md）


### 利用例

- プロジェクトのルートディレクトリにDESIGN.mdを配置し、AIエージェントにデザインに沿ったUIの構築を指示する。（README明記／根拠: Awesome DESIGN.md）

- 特定WebサイトのDESIGN.mdをリクエストして独自のプロジェクトデザインに取り入れる。（README明記／根拠: Request a DESIGN.md）


### 最初に試すこと

プロジェクトにDESIGN.mdをコピーしてAIエージェントにUI生成を指示する

1. お好みのサイトのDESIGN.mdをプロジェクトのルートにコピーする

2. AIエージェントに「build me a page that looks like this」と伝える


成功の目安: デザイン言語に視覚的一貫性を持つ高品質なUIが生成されること

未確認: 主言語


## 3. [p-e-w/heretic](https://github.com/p-e-w/heretic)

**概要:** Hereticは、大規模言語モデルのトレーニング（再学習）を行わずに、検閲の解除や特定動作の抑制などのモデル動作の変更を行うためのツールです。

- 言語: Python
- 今週のスター: 2057
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- トレーニング不要で言語モデルの動作を変更する機能（検閲の削除、スロップや追従性の抑制など）（根拠: README冒頭）

- ビット演算や量子化（bitsandbytesによる4-bit量子化）を用いてVRAM要件を軽減する機能（根拠: Modify any LLM that you can run on your hardware）

- モデルの再現性情報を管理し、マニフェストファイルを使用して自動的にモデルを再構築する機能（根拠: Reproducibility and the Heretic Grimoire）


### 利用例

- 言語モデルから拒否応答の抑制や検閲の解除を行う（README明記／根拠: Modify any LLM that you can run on your hardware）

- スコアラープラグインや設定ファイルを利用してモデルの挙動をカスタマイズする（README明記／根拠: Controlling what Heretic does using scorer plugins）

- 処理済みモデルの再現情報を作成・共有し、他の環境で同じモデルを迅速に復元する（README明記／根拠: Reproducibility and the Heretic Grimoire）


### 最初に試すこと

Python環境でHereticをインストールし、サンプルモデルの処理を実行する

1. pip install -U heretic-llm

2. heretic Qwen/Qwen3-4B-Instruct-2507


成功の目安: モデルの処理が開始され、エラーなく実行されること

未確認: サポートされるすべてのモデルアーキテクチャの詳細なリスト／独自のカスタムプラグインを作成する際の詳細なAPI仕様


## 4. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** last30days-skillは、Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど複数のプラットフォームを横断して並行検索し、AIエージェントが情報を統合するソーシャル検索エンジン向けのエージェントスキルです。

- 言語: Python
- 今週のスター: 4233
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど15以上のソースやプラットフォームを横断して並行検索を行う。（根拠: README冒頭）

- 検索結果を評価やエンゲージメントに基づいてスコア化し、AIエージェントが1つのブリーフに統合する。（根拠: README冒頭）

- 初回実行時にセットアップウィザードが起動し、追加のソースを利用可能にする。（根拠: README冒頭）


### 利用例

- 商談の前に企業の最近の動向や真実の情報を把握する。（README明記／根拠: Why this exists）

- 会議の前に人物の最近のツイートやポッドキャストのトランスクリプトを読む。（README明記／根拠: Why this exists）

- 何かを構築する前に、人々が実際に直面している問題を知る。（README明記／根拠: Why this exists）


### 最初に試すこと

Claude Codeを使用してスキルを追加する

1. /plugin marketplace add mvanhorn/last30days-skill

2. /plugin install last30days


成功の目安: Claude Code上でプラグインが追加され、利用可能になること

未確認: READMEの途中で文章が途切れており、インストールセクション以降の詳細な全機能やコマンドの網羅的なリストは確認できない。


## 5. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

**概要:** AutoClipは、長時間の動画やリンク、ライブ配信のアーカイブから自動でハイ場面を切り出し、字幕やカバー画像をつけてTikTok、YouTube Shorts、Reels、抖音などのSNS向けに最適化された短編クリップを生成するオープンソースのローカルファーストAI動画編集ツールです。

- 言語: Python
- 今週のスター: 4162
- ライセンス: MIT
- AI分析状態: ok

### できること

- ポッドキャストやインタビューなどの長編動画から最適な瞬間を自動検出し、短尺クリップを生成する（根拠: Overview）

- OBS StudioやTwitch、YouTubeなどのライブ配信リプレイに対応した取り込み機能を提供する（根拠: What's New in v1.6）

- バイラル動画のスタイルを抽出してテンプレート化し、ブランドキットとして共有できるAI Style Cloner機能を備える（根拠: What's New in v1.6）


### 利用例

- ポッドキャストや対談番組のハイライトを自動抽出し、縦型のショート動画として各種SNSに投稿する（README明記／根拠: Overview）

- ゲーム実況などのライブ配信リプレイを取り込み、切り抜き動画を素早く作成する（README明記／根拠: What's New in v1.6）

- Claude CodeなどのAIエージェントやCLIからコマンドを実行し、効率的に動画の切り抜き作業を自動化する（README明記／根拠: Quick Start）


### 最初に試すこと

デスクトップアプリをダウンロードして起動し、サンプル動画からクリップを生成する

1. GitHub Releasesからお使いのOSに合わせたインストーラーをダウンロードする

2. アプリを起動し、必要に応じて設定画面でモデルやプロバイダーの設定を行うか、ビルトインのサンプルを試す

3. 動画のリンク貼り付けやファイル読み込みを行い、生成を実行する


成功の目安: デスクトップアプリが正常に起動し、クリップの生成処理が実行されること




## 6. [stablyai/orca](https://github.com/stablyai/orca)

**概要:** Orcaは、独自のサブスクリプションを利用してClaude CodeやCodexなどのCLIエージェントやボットをデスクトップ、モバイル、リモート環境で実行・管理するためのオープンソースのボットプラットフォームです。

- 言語: TypeScript
- 今週のスター: 15240
- ライセンス: MIT
- AI分析状態: ok

### できること

- Slack、Linear、GitHubからボットにバグ修正を依頼し、テスト済みプルリクエストを作成できる（根拠: Features）

- 大きなタスクを1つのエージェントに渡し、作業を分割して独立したワークスペースでワーカーエージェントを実行できる（根拠: Features）

- デスクトップアプリとペアリングしてモバイルアプリからエージェントの監視や応答ができる（根拠: Features）


### 利用例

- SlackやGitHub上の通知や依頼から自動でAIエージェントにコード修正を行わせ、レビュー済みのPRを作成する（README明記／根拠: Features）

- 外出先やデスクから離れた場所からスマートフォンを使ってエージェントの進行状況を確認し、チャットで指示を出す（README明記／根拠: Features）

- 複数のエージェントを並行して別々の環境で稼働させ、競合を防ぎながら効率的に開発を進める（提案／根拠: Features）


### 最初に試すこと

Orcaをインストールして起動する

1. brew install --cask stablyai/orca/orca


成功の目安: Orcaがデスクトップ環境に正常にインストールされること

未確認: ローカル開発環境における具体的なビルドコマンドおよびテスト実行手順


## 7. [thesysdev/openui](https://github.com/thesysdev/openui)

**概要:** OpenUIは、モデルが生成するUIのためのオープンスタンダードなフルスタック・フレームワーク非依存のフレームワークです。ストリーミングに特化したコンパクトな独自言語OpenUI Langを搭載し、従来のJSON形式と比較して最大67%のトークン削減を実現します。

- 言語: TypeScript
- 今週のスター: 3232
- ライセンス: MIT
- AI分析状態: ok

### できること

- OpenUI Langによるストリーミング出力向けに設計された構造化UI生成言語の提供（根拠: What is OpenUI）

- React、Vue、Svelte、Angularに対応した第一パーティランタイムと、チャートやフォーム、テーブルなどの組み込みコンポーネントライブラリの提供（根拠: What is OpenUI）

- 定義したコンポーネントライブラリからモデル向けのシステムプロンプトやインストラクションを直接生成する機能（根拠: What is OpenUI）


### 利用例

- アシスタントやコピロットなどの会話型UIにおけるチャットおよびアプリサーフェイスの構築（README明記／根拠: What is OpenUI）

- LangChainやLangGraphを活用したエージェントおよびサーバー統合によるストリーミングUIの実装（README明記／根拠: Packages）

- React Emailコンポーネントを用いたモデル生成によるメール生成とHTMLエクスポート（README明記／根拠: Packages）


### 最初に試すこと

OpenUIを使ったアプリケーションの初期構築とストリーミング対応アプリの起動

1. npx @openuidev/cli@latest create --name genui-chat-app


成功の目安: ストリーミング、組み込みUI、OpenUI Langをサポートしたエンドポイントのアプリ基盤が正しく作成されること




## 8. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

**概要:** claude-bughunter はバグハンティングや外部レッドチーム作業のための Claude Code スキルバンドルです。85個のスキル、16個のスラッシュコマンド、24の脆弱性クラスにわたる681件の開示レポートパターンを含んでおり、企業のアイデンティティやインフラストラクチャの攻撃マトリクスに対応します。

- 言語: Python
- 今週のスター: 7983
- ライセンス: MIT
- AI分析状態: ok

### できること

- 自動トピック判定により、テスト内容を自然言語で記述するだけで関連するスキルが読み込まれます。（根拠: What is this?）

- 公開されたHackerOneレポートから厳選された58個のhunt-*スキルによるWebアプリケーションのハント機能を提供します。（根拠: What is this?）

- M365/Entra、Okta、vCenter、SSL-VPNアプライアンスなどのエンタープライズプラットフォームチェーンおよび外部ペネトレーションテストをサポートします。（根拠: What is this?）


### 利用例

- バグバウンティハンティングにおけるWebアプリ、API、GraphQL、OAuth、IDOR、SSRF、RCEチェーンの検証（README明記／根拠: Scope — what this bundle is for, and what it isn't）

- 外部レッドチームエンゲージメントにおけるインターネット公開された企業資産への初期アクセス（README明記／根拠: Scope — what this bundle is for, and what it isn't）

- クラウド環境の誤設定と認証情報取得後のエスカレーションの確認（README明記／根拠: Scope — what this bundle is for, and what it isn't）


### 最初に試すこと

Claude Code プラグインとして claude-bughunter をインストールし、動作を確認する

1. Claude Code を起動する

2. /plugin marketplace add elementalsouls/Claude-BugHunter を実行する

3. /plugin install claude-bughunter@elementalsouls を実行する


成功の目安: 85個のスキルと16個のコマンドが claude-bughunter: の名前空間のもとで読み込まれること




## 9. [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)

**概要:** CrossDeskは、デスクトップ、ブラウザ、モバイル、ターミナルなどの多様な環境からコンピュータを接続・操作できる、軽量でクロスプラットフォームなリモートデスクトップソフトウェアです。

- 言語: C++
- 今週のスター: 2822
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- Windows、macOS、Linux、iOS、Androidなどの多様なプラットフォームでのクロスプラットフォームアクセスに対応しています。（根拠: Features）

- LAN内においてクラウドのシグナリングサービスを利用せず、IPアドレスやポート、パスワードを用いて直接接続できます。（根拠: Features）

- DeskHub機能により、複数のデバイスのライブプレビュー、グループ化、一括操作、ファイル配布が行えます。（根拠: Features）


### 利用例

- 複数のリモートデスクトップを同時に監視および一括制御する。（README明記／根拠: Features）

- スマートフォンやタブレットなどのモバイル端末からPCへリモートアクセスする。（README明記／根拠: Features）

- LAN環境内でクラウドサーバーを経由せずにP2Pで直接PCを操作する。（README明記／根拠: Features）


### 最初に試すこと

クイックスタートやインストールに関する最小手順を確認する


成功の目安: README内に有効なQuick Startの具体的なコマンドが記載されていないため、これ以上の手順を実行しない。

未確認: Quick Startセクション以降の詳細なビルド手順や実行コマンド


## 10. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

**概要:** diagram-designは、AIエージェント向けのスキルであり、54種類の図表を単一の自己完結型HTML+SVGファイルとしてブランドカラーやフォントに合わせて作成できます。

- 言語: HTML
- 今週のスター: 4658
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 54種類の図表を自己完結型のHTML+SVGファイルとして出力する（根拠: README冒頭）

- 指定したウェブサイトのデザインからパレットやフォントを抽出し、ブランドに合わせた図表を作成する（根拠: README冒頭）


### 利用例

- アプリのフロントエンド、バックエンド、データベース、Redisキャッシュを含むアーキテクチャ図を作成する（README明記／根拠: README冒頭）

- 影響度と工数を軸にしたQ2プロジェクトの象限図を作成する（README明記／根拠: README冒頭）

- 401エラー時のトークンリフレッシュを含むBearer認証のシーケンス図を作成する（README明記／根拠: README冒頭）


### 最初に試すこと

diagram-designスキルをインストールして使い始める

1. npx skills add cathrynlavery/diagram-design を実行する


成功の目安: スキルが正常にインストールされること

未確認: Quickstartセクションのコードブロック以降の詳細な手順や例／Claude Desktop用のZIPビルドスクリプト以降の具体的な手順



## Zenn

- [GoのドメインモデルをRustに変換してLeanで形式検証してみました](https://zenn.dev/polysoft/articles/7ae6a5f8386fcc) — poly_soft

- [「パッチが出てから守る」では遅い。フロンティアAI時代のセキュリティ設計を考える](https://zenn.dev/nttdata_tech/articles/4df5c4e7577f64) — 越川 祐@NTTDATA

- [AWS Context をマネジメントコンソールでひと通り触ってみた](https://zenn.dev/aws_japan/articles/f150a96c913d8a) — Takayuki Ikeda

- [発表当日の朝30分で丸ごと作り直せる ― AIネイティブなスライド・動画資料づくり](https://zenn.dev/nttdata_tech/articles/0e5de22811c1a3) — Yacht

- [履歴学習を実現するニューラルかな漢字変換モデル「nagamochi-v1」](https://zenn.dev/azookey/articles/1f566c7167b6e4) — Miwa

- [各社 ontology プロダクトの思想を比較する](https://zenn.dev/aishift/articles/22a98ea5311bed) — em_portero

- [仕様書を、AI が読める形にした：取得・整形・振り分けの設計](https://zenn.dev/mediba/articles/8ac621d40b67da) — cb400sp2

- [AIに任せて作った個人ツールたち](https://zenn.dev/babyjob/articles/introduction-to-personal-tools) — BABY JOB 開発部

- [脆弱性検知ツール作ってみた](https://zenn.dev/wwwave/articles/25eedc6bb7a468) — saz

- [Functional Vertical Slice Architecture というフロントエンドアーキテクチャのすすめ](https://zenn.dev/imaimai17468/articles/c786a7991bc272) — いまいまい

- [Skill / MCP と計測でたわむれる](https://zenn.dev/google_cloud_jp/articles/8a7c677525092b) — RyuSA

- [自分で作ったものをやめた話](https://zenn.dev/genda_jp/articles/35b17f3aa32b76) — kenshiro

- [Claude Code のサブスクリプションで e2e を動かす](https://zenn.dev/ubie_dev/articles/ec5badae9082af) — tsuemura

- [脆弱性判断AI Agentのおかげで安眠できる](https://zenn.dev/wwwave/articles/9ceb0469e24c1e) — どらやき

- [コーディングエージェントのハーネスは自作せよ（このように）](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41) — 隅田 敦

- [フロントエンドリプレイスのつまずきから考える、AI時代のテスト設計](https://zenn.dev/hacobell_dev/articles/frontend-replace-ai-test-design) — isosea

- [マンションの屋上にStarlinkを置かせてもらった話](https://zenn.dev/oukoda/articles/d3f7bfa8771698) — おうこだ

- [47年前のPCでLLM](https://zenn.dev/churadata/articles/f1d7b6de0ee52e) — mu

- [RustでLaravel作んな、PHPで所有権作んぞ](https://zenn.dev/uzuraming/articles/31049cd841c436) — uzuraming

- [LLMアプリケーション評価のアンチパターン7選](https://zenn.dev/aishift/articles/7246500ac3064f) — u-hyszk


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。