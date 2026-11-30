# Tech Daily — 2026-11-30

生成日時: 2026-11-30T11:52:59.040199+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

**概要:** AIコーディングエージェントの作業を確認、計画、注釈づけ、コードレビューを行うためのローカルかつブラウザベースのワークスペースです。エージェントと連携してフィードバックを直接送り返すことができます。

- 言語: TypeScript
- 今週のスター: 1370
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- ローカルの変更やリモートのプルリクエストのコードレビュー、差分へのコメントやコード提案が行えます。（根拠: Code Review）

- 計画、仕様、マークダウン、HTML、インタラクティブな成果物に注釈をつけ、エージェントにフィードバックを送信できます。（根拠: Review documents, plans, and agent messages）

- レンダリングされたHTMLファイルやマシン上で実行中のサイトを開き、ライブプロ経由で実際のページにコメントを追加できます。（根拠: Annotate HTML artifacts and live sites）


### 利用例

- エージェントが提案した計画や決定事項を確認し、ブラウザ上で直接注釈やフィードバックを送る。（README明記／根拠: Plannotator）

- Gitなどのバージョン管理システムの変更差分やプルリクエストに対してコメントやコードの提案を行い、エージェントへ反映させる。（README明記／根拠: Code Review）

- 開発中のローカルのHTMLサイトやレンダリング済みHTMLをブラウザ上で直接プレビューしながらコメントをつける。（README明記／根拠: Annotate HTML artifacts and live sites）


### 最初に試すこと

ブラウザベースのインターフェースからエージェントのメッセージや差分に対するレビューを体験する

1. curl -fsSL https://plannotator.ai/install.sh | bash を実行してバイナリとエージェント連携をインストールする

2. /plannotator-last コマンドを実行してエージェントの最後の返答に注釈をつける


成功の目安: ブラウザ上でレビュー画面が開き、エージェントへのフィードバックや注釈が送信できる状態になること




## 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**概要:** Google Stitchサーバーと連携するためのエージェントスキルおよびプラグインのコレクションです。デザイン、ビルド、ユーティリティの各カテゴリに分かれた機能を提供します。

- 言語: TypeScript
- 今週のスター: 2387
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

**概要:** コーディングエージェント向けに最新のウェブ標準のベストプラクティスやブラウザ互換性データを提供するツールです。レガシーなパターンを避け、モダンなウェブプラットフォームの機能や高性能な解決策を活用できるようエージェントを誘導します。

- 言語: TypeScript
- 今週のスター: 1662
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- インタラクティブなウィザードを使用して Modern Web Guidance をインストールする（根拠: Quickstart）

- インストールせずに、関連するガイドの検索やIDによるガイドの取得、コードベースのレガシーパターンスキャンを行う（根拠: Quickstart）

- ユーザーエクスペリエンス、CSSレイアウト、パフォーマンスなどのコアディシプリンに関する専門的でトークン効率の良いガイドラインをエージェントに提供する（根拠: What's Included?）


### 利用例

- コーディングエージェントがレガシーなパターンを生成するのを防ぎ、モダンなウェブプラットフォーム機能を利用したコードを書くように誘導する（README明記／根拠: Why?）

- CLIツールを使用して関連するガイドを検索し、エージェントのコンテキストウィンドウに直接ターゲットを絞った専門的なガイドラインを返す（README明記／根拠: Quickstart）

- コードベースをスキャンして古いパターンを見つけ出し、最新化する作業を支援する（README明記／根拠: Quickstart）


### 最初に試すこと

インストールせずにコマンドを実行して機能を試す

1. npx modern-web-guidance@latest search "animate a dialog modal backdrop"


成功の目安: 関連するガイドの検索結果が表示されること

未確認: 詳細なインストール後の設定項目やカスタマイズ方法


## 4. [n8n-io/nod](https://github.com/n8n-io/nod)

**概要:** n8n-io/nod は、独自のコンピュータとブラウザを操作して各種タスクを自動実行できる、オープンソースのパーソナルAIエージェントです。ユーザーの選んだAIモデルと連携し、ローカル環境で動作します。

- 言語: TypeScript
- 今週のスター: 2065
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
- 今週のスター: 1958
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

**概要:** Reddit、X、YouTubeなどの複数プラットフォームを横断して情報を検索し、AIエージェントが評価・統合して要約を作成するAIエージェントスキルです。

- 言語: Python
- 今週のスター: 4898
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- Reddit、X、YouTube、Hacker News、Polymarketなどの複数プラットフォームを並行して検索します。（根拠: README冒頭）

- アップボートやいいね、実際の資金といったユーザーのエンゲージメントに基づいて情報をスコアリングします。（根拠: README冒頭）


### 利用例

- 営業の商談前に企業の直近30日間の状況を調査する。（README明記／根拠: Why this exists）

- 会議の前に人物の最近のツイートやポッドキャストのトランスクリプトを読む。（README明記／根拠: Why this exists）

- 旅行の前にアトラクションの状況やコミュニティの意見を調べる。（README明記／根拠: Why this exists）


### 最初に試すこと

Claude Codeを使用してスキルを追加し、インストールする

1. /plugin marketplace add mvanhorn/last30days-skill

2. /plugin install last30days


成功の目安: Claude Code環境にプラグインが追加・インストールされること

未確認: 詳細な設定手順やAPIキーの具体的な入力方法（READMEの後半部分が途切れているため）


## 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

**概要:** chrome-devtools-mcpは、コーディングエージェントがライブのGoogle Chromeブラウザを制御および検査できるようにするModel-Context-Protocol（MCP）サーバーおよびCLIツールです。信頼性の高い自動化、詳細なデバッグ、パフォーマンス分析を提供します。

- 言語: TypeScript
- 今週のスター: 1061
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
- 今週のスター: 1220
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
- 今週のスター: 1035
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
- 今週のスター: 1803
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

- [ECS on EC2は管理が面倒なだけだと思っていた：レガシーアプリをリプラットフォームして見えた使い道](https://zenn.dev/yoss_k3/articles/138243d2bea924) — kyoochan

- [Proxmox内で802.1Xの検証を完結させよう (CML/Windows VM)](https://zenn.dev/5x4x7/articles/d02753e9a6974d) — 5x4x7

- [Kiroと Lambda MicroVMs で Software Factory を作る（実践編）：IssueからPRまで任せる](https://zenn.dev/aws_japan/articles/kiro-factory-manual-first-try) — Takumi Saito

- [Kiroと Lambda MicroVMs で Software Factory を作る（準備編）：AWSへのデプロイ](https://zenn.dev/aws_japan/articles/kiro-factory-manual-aws-setup) — Takumi Saito

- [Claude Code の判断を育てる仕組み：確認に推奨を付けさせ、後で答え合わせする](https://zenn.dev/activecore/articles/ai-ask-recommend-answer-check) — Sei

- [図解でわかるOpenShift入門](https://zenn.dev/gachigachi/books/openshift-visual-guide) — ガチ丸🌟学びとシェアを大切にするPM & インフラエンジニア🚀

- [ルールを増やすな、検証を自動化しろ](https://zenn.dev/karamage/articles/506ee10c5fdc59) — karamage

- [Kubernetesをどれで動かすか - 選択肢を比べてみる](https://zenn.dev/r4ynode/articles/kubernetes-distributions) — Ray

- [Amazon CloudFrontで固定IPあるいは証明書を持つユーザーのみのアクセスを許可する構成](https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert) — Hikotty / Hikoto Iseda

- [1時間で作るPerlOS: Yet Another Perl Computer](https://zenn.dev/takesako/articles/8623cbed6c1bb6) — takesako

- [パスキーは最強で美しいよ、正しく実装すればね](https://zenn.dev/kantacky/articles/b5a03eab70c7b1) — Kanta Oikawa

- [GitHub ActionsからPATもGitHub App Private Keyも駆逐する](https://zenn.dev/tmknom/articles/github-app-token-exchange-system) — tmknom

- [禁止しても止まらないClaudeの「欲」を飼いならしてみる](https://zenn.dev/rescuenow/articles/9d1e89a941f4f1) — しもち

- [自宅PCを格安ファイルサーバーとして構築してみた](https://zenn.dev/nextbeat/articles/7c820845a91d7d) — HiCurl

- [迷惑メール対策をしているのに、なぜ詐欺メールは届くのか](https://zenn.dev/akagumi/articles/catch-all-phishing-invisible-chars) — えだまめ

- [作業を止めずに進めるClaude Codeの/btw・/fork・/rewindなどの使い分け](https://zenn.dev/nextbeat/articles/b0ccca979da06b) — sato222

- [アウトプットの「質」ってじゃあなんなんだよ](https://zenn.dev/watany/articles/1efe3adea67dd5) — watany

- [結局「オントロジー」って何なのさ 〜概念と良さを4つのレイヤーで整理する〜](https://zenn.dev/algomatic/articles/ece749a7e3cb24) — ひさふる

- [【自動化】Muse のサイドチャットへ Webhook を届ける MuseKnock の仕組み](https://zenn.dev/codehex/articles/33bc6ee330b880) — codehex

- [なんとなくgrill-meしている人に伝えたい、作者本人から学んだSkillsの使い方](https://zenn.dev/mediaforce/articles/27df1f22a00546) — Kosuke Ikeda


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。