# Tech Daily — 2026-12-01

生成日時: 2026-12-01T19:07:09.681384+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

**概要:** Plannotatorは、AIコーディングエージェントと人間をつなぐローカルのブラウザベースのレビュー・アノテーションツールです。プラン、仕様書、HTML、コード差分などをレビューしてフィードバックをエージェントに送り返すことができます。

- 言語: TypeScript
- 今週のスター: 1258
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- プランや仕様書、メッセージ、HTMLなどをブラウザ上でアノテーションし、エージェントにフィードバックを送信できる。（根拠: Review documents, plans, and agent messages）

- ローカルの変更やリモートのプルリクエストのコードレビューを行い、差分へのコメントやコードの提案ができる。（根拠: Code Review）

- エージェントのメッセージや質問、ファイル、ガイド付きレビューを受け取るローカルのインボックス機能を提供する。（根拠: Plannotator Inbox）


### 利用例

- エージェントが作成したプランや提案に対してブラウザ上でコメントや承認・却下を行い、エージェントの次の動作に反映させる。（README明記／根拠: Plannotator）

- GitやGitHubなどのコード差分やプルリクエストに対してコメントやコードの提案を行う。（README明記／根拠: Code Review）

- ローカルで稼働しているサイトやレンダリングされたHTMLファイルをブラウザ経由で直接コメント・確認する。（README明記／根拠: Annotate HTML artifacts and live sites）


### 最初に試すこと

Plannotatorのインストーラーを使用してツールをセットアップする

1. curl -fsSL https://plannotator.ai/install.sh | bash


成功の目安: plannotatorバイナリがインストールされ、対応するエージェントの設定が自動で行われること




## 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**概要:** Google Stitchサーバーと連携するためのエージェントスキルおよびプラグインのコレクションです。デザイン、ビルド、ユーティリティの各カテゴリに分かれた機能を提供します。

- 言語: TypeScript
- 今週のスター: 2555
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- フロントエンドコードをHTML抽出やデザインシステム適用を通じてStitchデザインに変換・アップロードする（根拠: Design (stitch-design)）

- Stitchの画面をReactコンポーネントやReact Nativeコンポーネントに変換する（根拠: Build (stitch-build)）

- 曖昧なUIのアイデアを洗練されたStitch最適化プロンプトに変換したり、DESIGN.mdファイルを生成・検証したりする（根拠: Utilities (stitch-utilities)）


### 利用例

- フロントエンドのコードからデザインシステムを抽出し、DESIGN.mdファイルを作成する（README明記／根拠: Design (stitch-design)）

- Stitchプロジェクトの画面からRemotionを使用してウォークスルー動画を生成する（README明記／根拠: Build (stitch-build)）

- 設定ページなどのあいまいなUI作成の指示を、詳細なUI/UXキーワードを含むプロンプトに拡張する（README明記／根拠: Utilities (stitch-utilities)）


### 最初に試すこと

プラグインのヘルプドキュメントを表示して導入を確認する

1. npx plugins --help

2. npx skills --help


成功の目安: プラグインやスキルのヘルプドキュメントが表示されること

未確認: 対応するコーディングエージェントのうちCodexやOpenCode以外の詳細な内部動作／Stitch MCPサーバーの具体的なセットアップ手順の詳細


## 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

**概要:** GoogleChrome/modern-web-guidance-src は、コーディングエージェントに最新のウェブプラットフォームの専門知識、ベストプラクティス、ブラウザ互換性データを埋め込み、古いパターンの使用を防いで最新のウェブ技術に基づいたソリューションを提案させるためのソースリポジトリです。

- 言語: TypeScript
- 今週のスター: 1547
- ライセンス: Apache-2.0
- AI分析状態: ok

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
- 今週のスター: 2264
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

**概要:** OpenCodeReviewは、確実な決定論的パイプラインとLLMエージェントを組み合わせたハイブリッドなアーキテクチャを持つ、AIを活用したコードレビューCLIツールです。

- 言語: Go
- 今週のスター: 1889
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Gitの差分を読み込み、変更されたファイルをLLMエージェントに送信して行単位の正確な構造化レビューコメントを生成する（根拠: What is Open Code Review?）

- ocr scanコマンドを使用して、変更履歴のないコードベースやディレクトリ全体をスキャンし監査する（根拠: What is Open Code Review?）

- ファイルを選択してレビューするための決定論的なエンジニアリングハード制約と、動的なコンテキスト取得を行うエージェントを組み合わせる（根拠: Core Design: Deterministic Engineering × Agent Hybrid）


### 利用例

- ワークスペースモードですべてのステージ済み、未ステージ、未追跡の変更をレビューする（README明記／根拠: Quick Start）

- メインブランチから分岐した機能ブランチの変更範囲をレビューする（README明記／根拠: Quick Start）

- 特定のディレクトリやファイル全体をスキャンしてコードレビューを行う（README明記／根拠: Quick Start）


### 最初に試すこと

CLIツールをインストールしてモデルを設定し、レビューを実行する

1. npm install -g @alibaba-group/open-code-review

2. ocr config provider

3. ocr config model

4. ocr review


成功の目安: ocr reviewコマンドが正常に実行され、プロジェクトのコードレビュー結果が出力されること

未確認: サポートされている全てのモデルプロバイダーの個別名称や対応しているAPIの完全な仕様／CI/CDインテグレーションの具体的な設定ファイルの詳細


## 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** Reddit、X、YouTube、Hacker News、Polymarket、Webなどを横断してトピックを調査し、AIエージェントが根拠のあるサマリーを生成するAIエージェント向けスキルです。

- 言語: Python
- 今週のスター: 4887
- ライセンス: MIT
- AI分析状態: ok

### できること

- Reddit、X、YouTube、Hacker News、Polymarket、Webなどを並行して検索し調査する（根拠: README冒頭）

- アップボートや「いいね」、実際の資金などに基づいてスコアリングし、AIエージェントがサマリーを統合する（根拠: README冒頭）

- Claude Codeやその他のAgent Skillsホスト向けにプラグインとして追加・インストールできる（根拠: README冒頭）


### 利用例

- ビジネスの直近30日間の動向を営業電話の前に調べる（README明記／根拠: Why this exists）

- 面会する相手の最近のツイートやポッドキャストの文字起こしを読む（README明記／根拠: Why this exists）

- 何かを構築する前に、人々が実際に直面している課題を把握する（README明記／根拠: Why this exists）


### 最初に試すこと

Claude Codeを使用してlast30daysスキルを追加・インストールする

1. /plugin marketplace add mvanhorn/last30days-skill

2. /plugin install last30days


成功の目安: Claude Code環境にlast30daysプラグインが正常に追加およびインストールされること

未確認: インストール手順の全オプションや、CLIツールの具体的な実行コマンド詳細


## 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

**概要:** chrome-devtools-mcpは、コーディングエージェントがライブのGoogle Chromeブラウザを制御および検査できるようにするModel-Context-Protocol（MCP）サーバーおよびCLIツールです。信頼性の高い自動化、詳細なデバッグ、パフォーマンス分析を提供します。

- 言語: TypeScript
- 今週のスター: 1006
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

**概要:** tradermonty/claude-trading-skillsは、株式投資家やトレーダー向けのClaude Codeスキルを活用したワークフローツールキットです。市場分析、リスク管理、取引計画、ジャーナリングなどのプロセスを構造化し、個人投資家の意思決定をサポートします。

- 言語: Python
- 今週のスター: 1300
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 15分間の日次市場チェックなどの運用ワークフローの提供（根拠: Recommended Starting Path）

- 長期ポートフォリオの週間レビュー機能（根拠: Recommended Starting Path）

- クローズした取引の記録と学習機能（根拠: Recommended Starting Path）


### 利用例

- 時間的制約のある個人投資家が日次の市場確認を行う（README明記／根拠: Who This Is For）

- 長期投資家が規律あるスイングトレードのアップサイドを取り入れる（README明記／根拠: Who This Is For）

- 配当・ETF投資家がポートフォリオの構造的なレビューを行う（README明記／根拠: Who This Is For）


### 最初に試すこと

プロバイダーキーなしでオフラインクイックスタートを試す

1. Offline Quick Startドキュメントを参照する


成功の目安: 架空のレポートとナビゲーターを確認できること

未確認: 具体的なインストールコマンドや実行コマンドの詳細／API要件の具体的なリスト


## 9. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

**概要:** AG-UIは、AIエージェントとユーザー向けアプリケーションを接続するためのオープンで軽量なイベントベースのプロトコルです。フレームワークに依存せず、双方向のイベントストリームを用いてエージェントの出力をクライアントで描画できるようにします。

- 言語: TypeScript
- 今週のスター: 947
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
- 今週のスター: 1655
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

- [3D Gaussian Splatting の学習アルゴリズムを理解する](https://zenn.dev/abist_inno/articles/f37b3e90678e05) — おおひら

- [Android エミュレータの「3D の部屋」の壁にバーコードを貼って、AI にスキャン画面を動作確認させる](https://zenn.dev/zaico/articles/f5eb7e8eb07909) — ともたか

- [Web 標準動向 2026年11月版](https://zenn.dev/cybozu_frontend/articles/web_standards_trends_202611) — saku

- [「ローカルで再現しません」の前に疑うこと ── QAが実際に踏んだ“環境の差”5選](https://zenn.dev/sdb_blog/articles/ooba-blog-009) — おおば

- [OSS貢献はプルリクだけじゃない！1ヶ月でOpenTelemetryのTriagerになるまで](https://zenn.dev/satoshikamiyama/articles/otel-advent-calendar-2026) — Satoshi Kamiyama

- [AIエージェント時代のE2E自動テストフレームワーク "e2e" について](https://zenn.dev/tsuemura/articles/81194bee65de6a) — tsuemura

- [並列開発していたら http.ServeMux の二重登録で panic した話](https://zenn.dev/handy_inc/articles/5328a133042b68) — FumiyaNakamura

- [M5Stack StopWatchで作る自作スマートウォッチ](https://zenn.dev/jigjp_engineer/articles/m5stack-stopwatch-watch) — take20m

- [ESP32のFreeRTOSを使いこなすための小さなタスクフレームワークを公開しました](https://zenn.dev/bishi/articles/20261130a_article) — びし

- [アウトプットをアウトカムに昇華させる覚悟](https://zenn.dev/kubell/articles/9d10af80187fd4) — mizutani

- [Vim と Neovim で遊べるローグライクゲーム goda-rogue.vim を作った](https://zenn.dev/shougo/articles/goda-rogue-vim-beta) — Shougo

- [Background Agentのharoです。朝会やリリースノートなど色々任されて、言われるたびに賢くなっています](https://zenn.dev/layerx/articles/20261126-haro-clm-automation) — TAK848

- [エージェントと画面の間に AG-UI を推す理由](https://zenn.dev/chot/articles/agui-between-agent-and-ui) — Tsuboi

- [フロントエンドもバックエンドもなくなる。これからはプロダクトエンジニアの時代だと思う話](https://zenn.dev/mugend_ai/articles/9d3fd3d5f5f3f7) — ペレス ケルビン

- [AI Slop登壇を、温かく見守ると状況が良くなるのだろうか](https://zenn.dev/watany/articles/c71f53f8c99002) — watany

- [作って学ぶ Void のしくみ](https://zenn.dev/morinokami/books/how-void-works) — Shinya Fujino

- [ITエンジニア採用広報入門](https://zenn.dev/tbpgr/books/5c603f123db36d) — てぃーびー

- [Claude Data を使ってリソース管理ダッシュボードを作成してみた](https://zenn.dev/sonicmoov/articles/d9e6e71eabbf2a) — chacreate

- [新卒データエンジニア向けのおすすめ書籍など](https://zenn.dev/dmmdata/articles/data-engineer-recommended-books-roadmap) — takaha4k

- [Claude Code の判断を育てる仕組み：確認に推奨を付けさせ、後で答え合わせする](https://zenn.dev/activecore/articles/ai-ask-recommend-answer-check) — Sei


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。