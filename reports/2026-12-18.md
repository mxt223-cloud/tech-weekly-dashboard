# Tech Daily — 2026-12-18

生成日時: 2026-12-18T09:55:01.398170+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、レッドチームのペネトレーションテストや攻撃チェーンの実行を自動化するためのPython製自律型ハッキングエージェントプラットフォームです。

- 言語: Python
- 今週のスター: 8324
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- 16の専門エージェントをキルチェーンのフェーズごとに配置し、コンテキストウィンドウを維持しながら実行（根拠: Agents）

- 永続的なtmuxセッションと自動プロンプト検出により、対話型シェルツールを自動操作（根拠: Why Decepticon?）

- Kali Linuxを使用したサンドボックス環境による分離されたコマンド実行（根拠: Why Decepticon?）


### 利用例

- 自動化された攻撃チェーンの実行による脆弱性やキルチェーンの検証（README明記／根拠: What is Decepticon?）

- ターミナルCLIやDocker Composeを用いたローカル環境でのレッドチーム作業の実施（README明記／根拠: Install）


### 最初に試すこと

Decepticonのインストールと初期セットアップを行い、CLIを起動する

1. curl -fsSL https://decepticon.red/install | bash

2. decepticon onboard

3. decepticon


成功の目安: ターミナルCLIが起動し、対話型環境にアクセスできること

未確認: デスクトップアプリや自ホスト型WebワークスペースのOSSリリース予定時期の具体的な詳細


## 2. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、図集、動画、音声、小説、ゲームなどの成人向けコンテンツを横断的に検索、閲覧、管理できるクロスプラットフォーム対応のクライアントアプリです。

- 言語: TypeScript
- 今週のスター: 13305
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- 二次元、三次元、メディア別の絞り込みや複数サイトからの横断検索、リンク・番号の直接入力による作品検索に対応しています。（根拠: 功能概览）

- 漫画の閲覧、動画の再生・倍速・続編再生、小説のブックマークや朗読など、多彩な形式のコンテンツに対応しています。（根拠: 功能概览）

- お気に入りのグループ分け、進捗の保存、新着チャプターの確認、作者やキーワードのサブスクライブが行えます。（根拠: 功能概览）


### 利用例

- 複数の成人向けコンテンツサイトから、目的の作品やタグ、番号をひとつのアプリでまとめて検索したいとき。（README明記／根拠: 功能概览）

- お気に入りの作品や動画をダウンロードして、インターネット接続がない環境でもオフラインで楽しみたいとき。（README明記／根拠: 功能概览）

- アプリロックや無痕（シークレット）ブラウジング、カバーのぼかし機能などを用いてプライバシーを保護したいとき。（README明記／根拠: 功能概览）


### 最初に試すこと

「発見」からコンテンツを閲覧・検索し、お気に入りやダウンロードを試す

1. アプリの「発見」で内容カテゴリを選択し、サイトを閲覧するか作品・タグ・リンク・番号を検索する

2. 作品を開いて読書や再生を行い、「收藏」に追加する

3. 必要に応じてダウンロードを選択し、メイン画面の「继续看 → 全部」や「收藏 → 更新」を確認する


成功の目安: 目的の作品が検索・表示され、閲覧やダウンロード、お気に入り登録の操作が行えること

未確認: macOS向け原生クライアントの詳細なリリース時期／各プラットフォームのビルドや開発の完全な手順


## 3. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**概要:** Context Modeは、コーディングエージェントのコンテキストウィンドウを肥大化させないための無料のローカルプラグインです。ツール出力をローカルのサンドボックスやSQLiteインデックスに保存し、エージェントが必要な部分だけを取得できるようにすることで、コンテキスト内のバイト数を大幅に削減します。

- 言語: JavaScript
- 今週のスター: 6461
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- ローカルのサンドボックスとSQLiteインデックスを使用して、ツール出力をエージェントのコンテキスト外に保持する（根拠: Why）

- プロジェクトごとにローカル（~/.context-mode）にデータベースを保存し、データが手元から外に出ないようにする（根拠: Security and privacy）

- コードモードにより、エージェントが短いスクリプトを書いて必要な部分だけを出力させることで、小さな返信を実現する（根拠: Why）


### 利用例

- GitHub CLIを使って大量のIssueやプルリクエストを一覧表示する際の出力を効率化する（README明記／根拠: Use cases）

- Vitestなどのテストツールを実行した際の膨大なテスト結果の出力を削減する（README明記／根拠: Use cases）

- Biomeなどのリンターによるソースコードの静的解析結果の出力を最適化する（README明記／根拠: Use cases）


### 最初に試すこと

プラグインのインストール方法を確認する

1. install.mdを参照してエージェントにプラグインをインストールする


成功の目安: プラグインがインストールされ、コーディングエージェントで利用可能になること

未確認: 具体的なインストールコマンドやセットアップの全手順はREADME内に記述がなく、install.mdに委ねられている


## 4. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

**概要:** LangBotは、様々なチャットアプリにAIエージェントやワークフローを統合するためのオープンソースプラットフォームです。Discord、Slack、Telegram、WeChatなどのアプリに対応し、独自のモデルやDify、Coze、n8nなどの外部ツールと連携して、コミュニティの管理や定型業務の自動化を行うことができます。

- 言語: Python
- 今週のスター: 4378
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Discord、Telegram、Slack、LINE、WeChatなどの多様なチャットアプリに対応しています。（根拠: Supported Chat Apps）

- OpenAI、Anthropic Claude、Google Gemini、DeepSeekなどのクラウドモデルや、Ollamaなどのローカルモデルを接続できます。（根拠: Supported AI Models and Tools）

- Dify、Coze、n8n、Langflowの既存アプリや、MCP経由の外付けツールをプラグインできます。（根拠: Supported AI Models and Tools）


### 利用例

- Discord、Telegram、QQグループなどでコミュニティの質問に答えたり議論に参加したりする。（README明記／根拠: What LangBot Can Do）

- Slack、Lark、DingTalk、WeComなどのチャット内で社内ドキュメントの検索や定型リクエストの処理を行う。（README明記／根拠: What LangBot Can Do）

- 製品ガイドやFAQをナレッジベースに登録し、顧客からの質問に自動で回答させる。（README明記／根拠: What LangBot Can Do）


### 最初に試すこと

Docker Composeを使用してLangBotをローカル環境で起動する

1. git clone https://github.com/langbot-app/LangBot

2. cd LangBot/docker

3. docker compose --profile default up -d


成功の目安: Dockerコンテナが正常に起動し、サービスにアクセスできる状態になること

未確認: 詳細な内部実装やコードの動作仕様／拡張機能マーケットプレイスで提供されるすべての個別プラグインの詳細


## 5. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Magnitudeは、GPU、RAM、SSDにモデルを分散させることで、日常的なMacやPC上で強力なオープンモデルを実行できるようにするオープンソースの推論エンジンです。

- 言語: Rust
- 今週のスター: 5835
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- GPU、RAM、SSDの階層にモデルを分散して実行（根拠: README冒頭）

- Apple Silicon、NVIDIA、AMD、Intel、またはCPU単体で動作（根拠: README冒頭）

- Pi、OpenCode、Hermes、Codexなどの既存のエージェントと接続（根拠: README冒頭）


### 利用例

- 手持ちのハードウェア環境（MacやPC）で強力なオープンモデルを実行する（README明記／根拠: README冒頭）

- お使いのAIエージェントとワンクリックで接続して利用する（README明記／根拠: README冒頭）


### 最初に試すこと

CLIをインストールしてMagnitudeを使い始める

1. curl -fsSL https://magnitude.dev/install.sh | sh

2. irm https://magnitude.dev/install.ps1 | iex


成功の目安: CLIのインストールスクリプトが正常に実行されること

未確認: 詳細なパフォーマンスのベンチマーク数値／対応しているすべてのモデルファミリの完全なリスト


## 6. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**概要:** worldmonitorは、AIを活用したリアルタイムのグローバル情報ダッシュボード、REST API、MCPサーバーを提供するオープンソースプロジェクトです。地政学、紛争、海運、市場動向などを統合されたインターフェースで監視できます。

- 言語: TypeScript
- 今週のスター: 3418
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- AIによる要約や地理空間レイヤーを含むリアルタイムのニュースおよびOSINTフィードの集約機能（根拠: What It Does）

- 3DグローブとWebGL平面マップの両方に対応したデュアルマップエンジン（根拠: What It Does）

- MCPサーバーおよびREST APIを通じたプログラムからのアクセスとエージェント連携機能（根拠: Programmatic Access）


### 利用例

- ブラウザを用いたサインアップ不要のリアルタイムなグローバル情報の閲覧（README明記／根拠: Ways to Use It）

- Dockerやローカル開発環境を利用したセルフホスト環境の構築（README明記／根拠: Quick Start）

- ターミナル上でのコマンド実行によるダッシュボードやリスク情報の確認（README明記／根拠: Programmatic Access）


### 最初に試すこと

ローカル開発環境でアプリケーションを起動する

1. git clone https://github.com/koala73/worldmonitor.git

2. cd worldmonitor

3. npm install

4. npm run dev


成功の目安: localhost:3000 にアクセスしてアプリケーションが動作することを確認する




## 7. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 2209
- ライセンス: 不明
- AI分析状態: ok（キャッシュ）

### できること

- プラグインの構成として必須のmanifestや、スキル、コマンド、フックなどの補助ファイルを配置できる。（根拠: README冒頭）

- マーケットプレイス定義ファイルを通じて標準のプラグインディレクトリやAPIキーログインユーザー向けの設定を行える。（根拠: README冒頭）

- Figma、Notion、iOS/macOS/Webアプリ開発、Expo、Netlifyなどの多様なプラグインサンプルが含まれている。（根拠: README冒頭）


### 利用例

- Figmaプラグインを利用してデザインシステムやコード生成の連携を行う。（README明記／根拠: README冒頭）

- Notionプラグインを活用して計画立案やナレッジキャプチャを行う。（README明記／根拠: README冒頭）

- iOSやmacOS向けのアプリ開発においてSwiftUIの実装やデバッグ支援を受ける。（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリの構造を確認する

1. リポジトリの内容をローカルにクローンまたは確認し、plugins/ディレクトリ以下の構成を眺める。


成功の目安: plugins/ディレクトリの中に各種プラグインのフォルダが存在することを確認できる。

未確認: 詳細なインストールコマンドや実行コマンドはREADMEに記載されていない。


## 8. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

**概要:** MiniMax-AI/minimax-codeは、ターミナルTUI、ヘッドレスCLI、TypeScriptおよびPythonのSDK、ACPサーバー、Bunnyマルチワークラインコーディネーターを提供するオープンソースのエージェント型コーディングハーネスおよびローカルランタイムです。

- 言語: TypeScript
- 今週のスター: 940
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- インタラクティブなターミナルTUIやヘッドレスCLIなどのマルチサーフェイスランタイムを提供します。（根拠: README冒頭）

- TypeScriptおよびPythonのSDKやACP（Agent Client Protocol）エディターサーバーをサポートしています。（根拠: README冒頭）

- SQLiteの作業状態台帳を背後にもつBunny Coordinatorプレビュー機能を含みます。（根拠: README冒頭）


### 利用例

- インタラクティブなターミナルからコーディングエージェントとして利用する。（README明記／根拠: README冒頭）

- CIパイプラインでヘッドレスCLIランタイムを実行する。（README明記／根拠: README冒頭）


### 最初に試すこと

CLIのインストールとクイックスタートの確認

1. READMEのQuick startセクションを参照する


成功の目安: クイックスタートの手順が確認できること

未確認: Quick startセクションの具体的なインストールコマンドがREADMEに含まれていないため不明


## 9. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

**概要:** 数字生命卡兹克によるオープンソースのAI Skills（エージェント向け構造化指令集）の合集です。Claude Code、Codex、Cursorなどの40以上のAgentに対応しており、多模型协作（agent-cast）、リーダーによる目標定義、ストレージ分析・クリーンアップ、AI情報取得、ドキュメント・記憶の同期（neat-freak）、横縦分析による調査レポート作成、独自スタイルの文章執筆など、実用的な7つのスキルを提供します。

- 言語: Python
- 今週のスター: 952
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- Claude CodeやCodexなどの対応Agentから、ローカルの他のAIツールを呼び出して並行作業やクロスチェックを行わせる（agent-cast）（根拠: agent-cast（多模型协作））

- Mac、Windows、Linuxの整机磁盘をスキャンし、3段階（緑・黄・赤）で整理・クリーンアップの判定をブラウザのインタラクティブなHTMLレポートで表示する（storage-analyzer）（根拠: storage-analyzer（清理垃圾））

- APIキー不要でaihot.newsのAI HOTデイリーレポートや最新トレンド情報をAgentに取得・解説させる（aihot）（根拠: aihot（AI HOT 资讯查询））


### 利用例

- あいまいな要望を明確な目標（ゴールのタスク書）に変換し、AIに数時間にわたって自律的に作業させる（README明記／根拠: leader（领导））

- コーディング作業完了後にプロジェクトのドキュメントやCLAUDE.md、AIの記憶を自動で同期・整理する（README明記／根拠: neat-freak（洁癖））

- 特定的产品、公司或概念进行纵向（歴史的経緯）と横向（同期的競品比較）の分析を行い、PDF形式などの研究レポートを作成する（README明記／根拠: hv-analysis（横纵分析法））


### 最初に試すこと

Claude Codeなどの対応ツールでスキルをインストールする

1. Claude CodeやCodexなどの対応ツールを開く

2. 「帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>」と入力する（<skill-name>には対象のスキル名を指定する）


成功の目安: Agentが指定したスキルを自動的に対応ディレクトリにクローンし、利用可能になること

未確認: 各スキルの内部スクリプトの具体的な動作実装の詳細／プラグインマーケットプレイスを通じた自動更新時の個別環境における挙動


## 10. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** claude-code-best-practiceは、Claude Codeを活用するためのベストプラクティスやエージェント、コマンド、スキル、ワークフローなどの構成要素をまとめたリポジトリです。

- 言語: HTML
- 今週のスター: 2256
- ライセンス: MIT
- AI分析状態: ok

### できること

- Subagents、Commands、Skills、Workflows、Hooks、MCP Serversなどの概念や実装を提供します。（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeを用いたエージェントエンジニアリングやワークフローの設計に活用する。（提案／根拠: README冒頭）


### 最初に試すこと

リポジトリのCONCEPTSセクションを確認する

1. READMEのCONCEPTSセクションを参照し、提供されている機能や設定のリンクを確認する。


成功の目安: 各構成要素の配置場所や関連ドキュメントを確認できること。

未確認: 具体的なインストール方法やクイックスタート手順は、提供されたREADMEの抜粋内には記載されていません。



## Zenn

- [Revitを使わずに、IFCをPythonで読んで設備の部材を数えてみる](https://zenn.dev/hitomi_mep/articles/ifc-python-mep-quantity) — 瞳

- [Cloudflare Workers の OIDC Bindings を試してみる](https://zenn.dev/mierune/articles/cloudflare-workers-oidc-bindings) — NEKOYASAN

- [ローカルLLMのコーディングエージェントを試してみた](https://zenn.dev/mediba/articles/bda41840a0f52f) — mdbr92

- [Cloudflare 公式 MCP サーバーを Claude につないで、不正アクセスの調査を一度の質問で済ませる](https://zenn.dev/nanasess/articles/cloudflare-mcp-claude) — Kentaro Ohkouchi

- [その個人情報、手放せます。住所を持たずに配送できる設計](https://zenn.dev/pandanoir/articles/payment-token-official-name) — クロパンダ

- [Fly.io の Free plan で Nostr リレーを 24 時間 365 日動かし続ける](https://zenn.dev/mattn/articles/64c542ce84e5db) — mattn

- [自作RDBで学ぶストレージ管理](https://zenn.dev/sumasate_tec/articles/learn-rdb-storage-management) — スマサテ株式会社

- [HCP Terraform のインシデントを受けて、やっておいて良かったこと、やっておけば良かったこと](https://zenn.dev/aishift/articles/4cca1dab7c3ee6) — KEY60228

- [GitHub の新機能 PR artifacts を色々試してみた](https://zenn.dev/peoplex_blog/articles/github-pr-artifacts) — Aki 🚀 Product Engineer @ PeopleX

- [今年使ったGo周りの技術スタック](https://zenn.dev/aqyuki/articles/2026-go-tech-stack) — しろね

- [平成13年生まれの僕が、赤ちゃんの時にChatGPTを作るなら](https://zenn.dev/bocek/articles/037e2b8c79b53c) — OhVIton

- [今年計算機に使った費用が100万円くらいになってしまった話](https://zenn.dev/fufufukakaka/articles/1a58f70c776555) — fufufukakaka

- [疲れを知らないAIエージェントに置いていかれないために、任せる前に考えていること](https://zenn.dev/mkj/articles/dc7444d3bfb33e) — umeno

- [会議の終了5分前に光るランプをRaspberry Piで作った](https://zenn.dev/safie_inc/articles/ddf42729b63629) — kyoshida

- [E2EをAIに丸投げする前の整備](https://zenn.dev/levtech/articles/c022b2c9d5c019) — にんふ

- [私がほんとに少しだけうっすらと大切にしている「バウンド」という考え方](https://zenn.dev/counterworks/articles/boundboundbound) — いちのみや

- [盛り上がったはずのClaude Code交流会に誰も来なくなった話](https://zenn.dev/safie_inc/articles/1a26dcf7454f2d) — yochimonji

- [useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns) — calloc134

- [AIにAWS CLIを実行させるときaws sso loginのprofileさえ制限すれば安心だと思っていたがそんなことはなかった](https://zenn.dev/genda_jp/articles/62d965b8a9fc1c) — なみき

- [週明けに出勤したら、CI の LLM 料金が 15 万円になっていた](https://zenn.dev/timetree/articles/ci-llm-cost-weekend-loop) — yana-gi


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。