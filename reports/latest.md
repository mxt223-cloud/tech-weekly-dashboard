# Tech Daily — 2026-12-04

生成日時: 2026-12-04T06:07:22.049546+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

**概要:** AIコーディングエージェントの作業や計画、コードレビュー、HTML成果物の確認をブラウザ上で行い、フィードバックを直接エージェントに送り返すためのローカルツールです。

- 言語: TypeScript
- 今週のスター: 1177
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- プランやスペック、マークダウン、HTMLなどのインタラクティブな成果物に注釈をつけ、エージェントへフィードバックを送信できる。（根拠: Plannotator）

- ローカルの変更やリモートのプルリクエストのコードレビューを行い、差分へのコメントやコードの提案ができる。（根拠: Plannotator）

- プラグイン、フック、コマンドを通じてエージェントと直接連携し、決定事項やメッセージを受け取ってブラウザで確認できる。（根拠: Plannotator）


### 利用例

- AIコーディングエージェントが提案した計画や決定事項を確認し、ブラウザ上で注釈やコメントをつけて差し戻す。（README明記／根拠: Plannotator Inbox）

- Gitなどのリポジトリの変更差分やプルリクエストに対してコメントやコード提案を行い、エージェントに対応を促す。（README明記／根拠: Plannotator）

- ローカルや稼働中のHTMLサイトをブラウザ経由でプロキシ表示し、実際のページを見ながらコメントを残す。（README明記／根拠: HTML artifacts, live sites, and guided reviews）


### 最初に試すこと

Plannotatorをインストールして動作確認を行う

1. curl -fsSL https://plannotator.ai/install.sh | bash


成功の目安: plannotatorバイナリがインストールされ、各エージェント向けのフックやコマンドが設定されること




## 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**概要:** Google Stitch MCPサーバーおよびAgent Skillsオープン標準に対応した、エージェントスキルとプラグインのコレクションです。デザイン作成、コード生成、ユーティリティツールなどのスキルをまとめた16のスキルが含まれています。

- 言語: TypeScript
- 今週のスター: 2668
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Stitch上で画面の生成、編集、バリエーション作成を行うデザインワークフロー機能（根拠: Design (stitch-design)）

- Stitchの画面をReactやReact Nativeなどのコンポーネントに変換するビルド機能（根拠: Build (stitch-build)）

- プロンプトの改善やデザインシステム用のDESIGN.mdファイルを生成するユーティリティ機能（根拠: Utilities (stitch-utilities)）


### 利用例

- フロントエンドのコードをHTML抽出やデザインシステム適用を経てStitchのデザインに変換する（README明記／根拠: Design (stitch-design)）

- StitchのデザインからRemotionを使用してウォークスルー動画を生成する（README明記／根拠: Build (stitch-build)）

- あいまいなUIアイデアをUI/UXキーワードを含む洗練されたプロンプトに変換する（README明記／根拠: Utilities (stitch-utilities)）


### 最初に試すこと

コーディングエージェントを使用してStitch Design Skillsをインストールする

1. Stitch MCPサーバー（https://stitch.googleapis.com/mcp）とAPIキーを設定する

2. 対応するコーディングエージェントにクイックスタート用のプロンプトを貼り付けてインストールを実行する


成功の目安: エージェントによりStitch Design Skillsがインストールされ、Stitch MCPサーバーの設定が確認できること

未確認: リポジトリ内のTopics情報／各スキルの詳細な内部スクリプトの動作内容


## 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

**概要:** GoogleChrome/modern-web-guidance-src は、コーディングエージェントに最新のウェブプラットフォームの専門知識、ベストプラクティス、ブラウザ互換性データを埋め込み、古いパターンの使用を防いで最新のウェブ技術に基づいたソリューションを提案させるためのソースリポジトリです。

- 言語: TypeScript
- 今週のスター: 1420
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- インタラクティブなウィザード形式で Modern Web Guidance をインストールするコマンド提供（根拠: Quickstart）

- 関連するガイドの検索やIDによるガイドの取得機能（根拠: Quickstart）

- コードベースをスキャンしてレガシーなパターンを近代化する機能（根拠: Quickstart）


### 利用例

- コーディングエージェントが古いコードパターンを使用するのを防ぎ、最新のウェブプラットフォームの機能を活用したコードを生成させる（README明記／根拠: Why?）

- エージェントのコンテキストウィンドウに直接、専門家がキュレーションしたターゲット指向のガイドラインを返す（README明記／根拠: Why?）

- 重いポリフィルやレガシーライブラリの代わりに、軽量で思慮深いフォールバックの使用をエージェントに案内する（README明記／根拠: Why?）


### 最初に試すこと

インストールせずに Modern Web Guidance のガイドを検索する

1. npx modern-web-guidance@latest search "animate a dialog modal backdrop"


成功の目安: 関連するガイドが検索結果として表示されること

未確認: 詳細な内部実装アルゴリズムや具体的なカスタマイズ手順


## 4. [n8n-io/nod](https://github.com/n8n-io/nod)

**概要:** n8n-io/nod は、独自のコンピュータとブラウザを操作して各種タスクを自動実行できる、オープンソースのパーソナルAIエージェントです。ユーザーの選んだAIモデルと連携し、ローカル環境で動作します。

- 言語: TypeScript
- 今週のスター: 2709
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Gmail、Calendar、Slack、Notion、およびWebを横断して作業を遂行します。（根拠: README冒頭）

- 独自のコンピュータとブラウザを持ち、タブやログイン、フォーム入力を伴う複雑な作業を完了させます。（根拠: hard-ones）

- OpenAI、Anthropic、Gemini、OpenRouterなど20種類以上のモデルや、自前のサーバーを利用できます。（根拠: your-rules）


### 利用例

- メッセージやカレンダー、最新ニュースから1ページのコールブリーフ（要約）を作成します。（README明記／根拠: README冒頭）

- 価格表などに基づいてSlackの返信を下書きし、ユーザーの承認を得てから送信します。（README明記／根拠: README冒頭）

- スケジュールに沿ってWebページを定期的にチェックし、変更があった場合のみ通知します。（README明記／根拠: README冒頭）


### 最初に試すこと

ソースコードからnodを起動する

1. git clone https://github.com/n8n-io/nod.git

2. cd nod

3. corepack enable

4. pnpm start


成功の目安: nodがローカル環境で起動し、動作を開始すること

未確認: 完全なビルドおよび実行の前提条件であるDockerやNode.jsの具体的な初期セットアップ手順の詳細／特定のマネージドホスティングや音声通話機能の具体的なリリース時期


## 5. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

**概要:** Open Code Reviewは、確定的なエンジニアリングとLLMエージェントを組み合わせたハイブリッドアーキテクチャを採用する、AI駆動型のコードレビューCLIツールです。

- 言語: Go
- 今週のスター: 1678
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Gitの差分を読み込み、設定したLLMを利用して行単位の精度で構造化されたレビューコメントを生成する（根拠: What is Open Code Review?）

- 変更の無いファイルや不慣れなコードベースを監査するためのファイル全体のスキャン機能を提供する（根拠: What is Open Code Review?）

- OpenAIやAnthropic互換のモデルエンドポイントに対応する（根拠: What is Open Code Review?）


### 利用例

- ワークスペース内の変更（ステージ済み、未ステージ、未追跡の変更）をレビューする（README明記／根拠: Quick Start）

- フィーチャーブランチとメインブランチの差分範囲を指定してレビューを実行する（README明記／根拠: Quick Start）

- Gitの履歴を必要とせず、リポジトリ全体や特定ディレクトリを対象にファイル全体のスキャンを行う（README明記／根拠: Quick Start）


### 最初に試すこと

CLIツールをインストールしてLLMを設定し、レビューを実行する

1. npm install -g @alibaba-group/open-code-review

2. ocr config provider

3. ocr config model

4. ocr review


成功の目安: ocrコマンドによってコードレビューが正常に実行されること

未確認: 詳細な内部プロンプトの実装内容／対応しているすべてのモデルの完全なリスト


## 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** last30days-skillは、Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど複数のプラットフォームを横断して並行検索し、AIエージェントが情報を統合するソーシャル検索エンジン向けのエージェントスキルです。

- 言語: Python
- 今週のスター: 4684
- ライセンス: MIT
- AI分析状態: ok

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


## 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

**概要:** chrome-devtools-mcpは、コーディングエージェントがライブのGoogle Chromeブラウザを制御および検査できるようにするModel-Context-Protocol（MCP）サーバーおよびCLIツールです。信頼性の高い自動化、詳細なデバッグ、パフォーマンス分析を提供します。

- 言語: TypeScript
- 今週のスター: 922
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Chrome DevToolsを使用してトレースを記録し、パフォーマンスに関する洞察を抽出する（根拠: Key features）

- ネットワークリクエストの分析、スクリーンショットの撮影、ブラウザコンソールメッセージの確認を行う（根拠: Key features）

- puppeteerを使用してChrome内のアクションを自動化し、アクション結果を自動的に待機する（根拠: Key features）


### 利用例

- Webページのパフォーマンスを確認し、トレーシングデータを記録する（README明記／根拠: Getting started）

- コマンドラインからページを操作し、スクリーンショットを保存する（README明記／根拠: CLI）

- アクセシビリティの問題やクッキー、メモリリークなどのデバッグを行う（README明記／根拠: Skills）


### 最初に試すこと

MCPクライアントからブラウザを起動し、指定したURLのパフォーマンスを確認する

1. MCPクライアントに設定を追加する

2. MCPクライアントにプロンプト「Check the performance of https://developers.chrome.com」を入力する


成功の目安: MCPクライアントがブラウザを開き、パフォーマンスのトレースを記録すること




## 8. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

**概要:** tradermonty/claude-trading-skillsは、時間のない個人投資家が市場分析、リスク管理、取引計画、振り返りのプロセスを構造化するためのClaude Skillsベースのツールキットです。

- 言語: Python
- 今週のスター: 1076
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 15分間の日次市場チェックなどの運用ワークフローを提供します。（根拠: Recommended Starting Path）

- コアポートフォリオの週次レビューをサポートします。（根拠: Recommended Starting Path）

- 取引ごとの記録や月次パフォーマンスのレビュー機能を提供します。（根拠: Recommended Starting Path）


### 利用例

- 長期投資家や配当・ETF投資家が規律あるスイング取引やポートフォリオの見直しを行うために活用できます。（README明記／根拠: Who This Is For）

- 取引候補を探す前にリスク管理を行いたいトレーダーが利用できます。（README明記／根拠: Who This Is For）

- 売買の判断をAIに丸投げするのではなく、意思決定プロセスを改善するための振り返りを行うために活用できます。（README明記／根拠: README冒頭）


### 最初に試すこと

プロバイダキーなしで架空のレポートとナビゲーターを試す

1. Offline Quick Startを確認する


成功の目安: 架空のレポートを確認し、ナビゲーターを利用できるようになること

未確認: 具体的なインストールコマンドやセットアップの全手順／APIキーが必要なスキルにおける詳細な設定手順


## 9. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

**概要:** AG-UIは、AIエージェントとユーザー向けアプリケーションを接続するためのオープンで軽量なイベントベースのプロトコルです。フレームワークに依存せず、双方向のイベントストリームを用いてエージェントの出力をクライアントで描画できるようにします。

- 言語: TypeScript
- 今週のスター: 808
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- フレームワークやアプリケーションに関わらず、AIエージェントを接続する双方向イベントストリームの提供（根拠: README冒頭）

- TypeScript、Python、.NETなど公式SDKを用いたエージェントとクライアントの実装（根拠: SDKs）

- ストリーミングチャット、生成AIによるUI表示、共有状態管理、ヒューマン・イン・the・ループなどの多様な機能の構築（根拠: Features: what you can build）


### 利用例

- 同一のAIエージェントを用いてウェブアプリ、モバイルアプリ、ターミナル、Slackなどの多様なクライアントを駆動させる（README明記／根拠: README冒頭）

- LangChain、CrewAI、Microsoft Agent Frameworkなどの各種エージェントフレームワークとの連携（README明記／根拠: Integrations）

- AIエージェントの思考プロセスやサブエージェントの動作をイベントとしてストリーミング表示する（README明記／根拠: Features: what you can build）


### 最初に試すこと

CLIを使用して新しいAG-UIアプリケーションの雛形を作成する

1. npx create-ag-ui-app@latest

2. export OPENAI_API_KEY="sk-..."


成功の目安: CLIによるアプリのテンプレート生成と環境変数の設定が完了すること

未確認: CLIで生成されるテンプレートの具体的な動作検証結果／コミュニティSDKの細かな実装差異


## 10. [meta/astryx](https://github.com/meta/astryx)

**概要:** Metaで開発されたオープンソースのデザインシステムであり、150以上のアクセシブルなコンポーネント、テーマ機能、CLIを提供し、人間とAIアシスタントの両方が同じツールと規約でUIを構築できるように設計されています。

- 言語: TypeScript
- 今週のスター: 1429
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 150以上のアクセシブルなコンポーネント、ブランドレベルのテーマ、ダークモード、テンプレート、CLIを単一のシステムとして提供する（根拠: Overview）

- コンポーネントの完全なソースコードをプロジェクト内に抽出して所有できるスウィズル機能を持つ（根拠: Overview）

- React 19以降とStyleXを基盤とし、TailwindやCSSモジュールなどの既存のスタイル手法でオーバーライドできる（根拠: Overview）


### 利用例

- 人間とAIアシスタントが同じ参照情報とツールを使用してUIを構築する（README明記／根拠: Overview）

- CSSカスタムプロパティのオーバーライドによって、コンポーネントのソースコードをフォークせずにカスタムテーマを適用する（README明記／根拠: Overview）

- CLIツールを使用してコンポーネントのドキュメント参照や初期化を行う（README明記／根拠: Getting Started）


### 最初に試すこと

Astryxのコアパッケージ、テーマ、ピア依存関係、およびCLIをインストールする

1. npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex

2. npm install -D @astryxdesign/cli

3. npx @astryxdesign/cli init


成功の目安: 初期化コマンドが実行され、ガイドファイルが保存されること

未確認: Next.jsやViteなどの個別フレームワークでの詳細な統合手順（外部のコアREADMEへのリンクとなっているため本README内では未記載）



## Zenn

- [Antigravity で始めるエージェントスウォーム開発（後編）：12 時間ベンチマークと agy swarm playbook](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2) — kazunori279

- [Antigravity で始めるエージェントスウォーム開発（前編）：なぜスウォームなのか、/swarm で何ができるか](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1) — kazunori279

- [LLM RL 学習が崩壊する場合にまず調査すべきこと](https://zenn.dev/noetra_techblog/articles/3a812979343f05) — Hiroki Okuyama

- [Kaggleコンペ紹介：Google - The Gemma 4 Developer Agent Competition](https://zenn.dev/rktm/articles/bc8bcc604d431c) — Rick

- [Claude TagのようなAI社員botを作って社内の一部業務を肩代わりさせる](https://zenn.dev/kauche/articles/f8ca28fa05885f) — tsukaby

- [AI時代の開発が陥る「自己消費ループ」をどう防ぐか？──速く作れる時代だからこそ「終わらせることを始める」](https://zenn.dev/wn_engineering/articles/2165b3f83a9288) — mikiya kitahara

- [Orca使ってないやつおるか？](https://zenn.dev/kra8/articles/777dd3cd435e89) — kra8

- [Next.js App RouterでCookie操作制約について — Server ActionとRoute Handlerの使い分け](https://zenn.dev/wn_engineering/articles/99acbb3b5c6d17) — kinshist

- [マネジメントされる側の仕事は「文句」を言うこと](https://zenn.dev/dinii/articles/890aaffdf0dfeb) — Riya Amemiya

- [状態を上書きするか、操作を記録するかで変わるデータモデリング](https://zenn.dev/hacobell_dev/articles/crud-vs-event-based-modeling) — ほりしょー

- [NotebookLM を Claude Code で使う：公式 MCP でメモを入れ、原本は Git に残す](https://zenn.dev/motowo/articles/notebooklm-mcp-claude-code) — タカシ

- [AIに直接バイナリを編集させたら、コンパイラの-O3よりも早くなり、その正しさもLean 4で証明できた話](https://zenn.dev/koukyosyumei/articles/c12422d128b9c6) — Koukyosyumei

- [LLMアプリケーション評価のアンチパターン7選](https://zenn.dev/aishift/articles/7246500ac3064f) — u-hyszk

- [無料のCloudflareでMinecraftサーバーを動かす](https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202) — yadokani

- [管理画面の Markdown プレビューを公開サイトと同じ見た目にする（iframe + createPortal）](https://zenn.dev/my_vision/articles/b6a59833ef2356) — オクムラダイキ

- [【Claude Code パフォーマンス向上】キーワード→ファイルパスマップを配置したら、ファイル特定が約25秒→約8秒に短縮した](https://zenn.dev/happy_elements/articles/ba33693ccc1228) — ko.+

- [Orca Botsが便利すぎたので色々作ってみた](https://zenn.dev/contrea/articles/8f46067b3071da) — てるてる

- [AIエージェント時代のE2E自動テストフレームワーク "e2e" について](https://zenn.dev/tsuemura/articles/81194bee65de6a) — tsuemura

- [AI Slop登壇を、温かく見守ると状況が良くなるのだろうか](https://zenn.dev/watany/articles/c71f53f8c99002) — watany

- [作って学ぶ Void のしくみ](https://zenn.dev/morinokami/books/how-void-works) — Shinya Fujino


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。