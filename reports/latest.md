# Tech Daily — 2026-12-17

生成日時: 2026-12-17T10:53:55.289754+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**概要:** Context Modeは、AIコーディングエージェントのコンテキストウィンドウを圧迫しないように、ツールの実行結果をローカルのサンドボックスとSQLiteインデックスで管理する無料のローカルプラグインです。

- 言語: JavaScript
- 今週のスター: 6499
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- ローカルのサンドボックスで処理を実行し、完全な出力をローカルのSQLiteインデックスに保存してエージェントには必要な部分のみを渡す（根拠: Why）

- プロジェクトごとに~/.context-modeにデータベースを保存し、データが手元から外に出ないようにする（根拠: Security and privacy）

- コードモードにより、エージェントが短いスクリプトを記述して必要な出力だけをコンテキストに到達させる（根拠: Why）


### 利用例

- ブラウザのページ読み込みなどの巨大なツール出力を削減し、コンテキストの消費を抑える（README明記／根拠: Use cases）

- テスト実行やコードのリント結果といった大量のログ出力をインデックス化して検索する（README明記／根拠: Use cases）

- パッケージマネージャのインストールログやコンテナログを効率的に管理・参照する（README明記／根拠: Use cases）


### 最初に試すこと

プラグインの導入状態や最新バージョンを確認する

1. context-mode doctorを実行する


成功の目安: doctorコマンドが実行され、環境やバージョンの確認結果が出力されること

未確認: 具体的なインストールコマンドやQuick Startの手順がREADMEの抜粋内では完全に記載されていない


## 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、レッドチームのペネトレーションテスト向けに設計された自律型ハッキングエージェントです。Dockerを用いた環境構築や対話型CLIを提供し、偵察や悪用などのキルチェーンのプロセスを実行します。

- 言語: Python
- 今週のスター: 7756
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- Docker Composeを介してローカルのコアサービスおよびターミナルCLIを起動する（根拠: Install）

- 対話型CLI上でコマンド実行やセッション管理を行う（根拠: Inside the interactive CLI）

- Claude CodeやCodexなどの外部コーディングエージェントからMCPサーバーとして利用できる（根拠: Use from Claude Code or Codex）


### 利用例

- レッドチーム向けペネトレーションテストの自動化による攻撃チェーンの検証（README明記／根拠: What is Decepticon?）

- Pythonのライブラリ（SDK）として組み込み、独自のオーケストレーターやエージェントを構築する（README明記／根拠: Use as a library (pip)）


### 最初に試すこと

Decepticonをインストールし、対話型CLIを起動する

1. curl -fsSL https://decepticon.red/install | bash

2. decepticon onboard

3. decepticon


成功の目安: コアスタックが起動し、ターミナルCLIのプロンプトが表示されること

未確認: Rustへの移植版やデスクトップアプリの具体的なリリース時期


## 3. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、図集、動画、音声、小説、ゲームなどの成人向けコンテンツを横断的に検索、閲覧、再生、管理できるクロスプラットフォーム対応のクライアントアプリケーションです。

- 言語: TypeScript
- 今週のスター: 12710
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- 二次元、三次元、メディアタイプによる絞り込みや複数サイトでの一括検索、リンクや番号の直達といった跨站检索機能。（根拠: 功能概览）

- 漫画の閲覧、動画の再生、小説の朗読、オンラインゲームのプレイ、およびオフラインダウンロードに対応。（根拠: 功能概览）

- アプリロック、シークレットモード、カバーのぼかし機能などのプライバシー保護およびバックアップ機能。（根拠: 功能概览）


### 利用例

- さまざまな成人向けコンテンツサイトの作品をまとめて検索し、お気に入りの作品を管理・追跡する。（README明記／根拠: 功能概览）

- 漫画や動画、音声などのコンテンツをダウンロードしてオフライン環境で楽しむ。（README明記／根拠: 功能概览）

- アプリロックやシークレットモードを利用して閲覧時のプライバシーを保護する。（README明記／根拠: 功能概览）


### 最初に試すこと

Android端末にアプリをインストールしてコンテンツを検索・閲覧する

1. リリースページからAndroid向けのAPKをダウンロードしてインストールする。

2. アプリを起動し、「発見」からコンテンツカテゴリを選択して閲覧または検索する。


成功の目安: 作品の検索や一覧表示、および作品の閲覧ができること。

未確認: macOSおよびLinux向け公式インストーラーの配布状況／各プラットフォームにおける詳細なビルド手順や依存関係


## 4. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

**概要:** LangBotは、様々なチャットアプリにAIエージェントやワークフローを統合するためのオープンソースプラットフォームです。Discord、Slack、Telegram、WeChatなどのアプリに対応し、独自のモデルやDify、Coze、n8nなどの外部ツールと連携して、コミュニティの管理や定型業務の自動化を行うことができます。

- 言語: Python
- 今週のスター: 5035
- ライセンス: Apache-2.0
- AI分析状態: ok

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


## 5. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

**概要:** MiniMax-AI/minimax-codeは、ターミナルTUI、ヘッドレスCLI、TypeScriptおよびPythonのSDK、ACPサーバー、Bunnyマルチワークラインコーディネーターを提供するオープンソースのエージェント型コーディングハーネスおよびローカルランタイムです。

- 言語: TypeScript
- 今週のスター: 1071
- ライセンス: MIT
- AI分析状態: ok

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


## 6. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Magnitudeは、GPU、RAM、SSDにモデルを分散させることで、日常的なMacやPC上で強力なオープンモデルを実行できるようにするオープンソースの推論エンジンです。

- 言語: Rust
- 今週のスター: 6972
- ライセンス: Apache-2.0
- AI分析状態: ok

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


## 7. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**概要:** worldmonitorは、AIを活用したリアルタイムのグローバル情報ダッシュボード、REST API、MCPサーバーを提供するオープンソースプロジェクトです。地政学、紛争、海運、市場動向などを統合されたインターフェースで監視できます。

- 言語: TypeScript
- 今週のスター: 3507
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




## 8. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

**概要:** Locally Uncensoredは、チャット、画像および動画生成、コーディングエージェントなどの機能を1つに統合したオープンソースのデスクトップ向けローカルAIスタジオです。Windows、Linux、macOS、Androidに対応しており、Dockerや複雑な設定ファイルなしでローカル環境でのAI実行やクラウド連携が可能です。

- 言語: TypeScript
- 今週のスター: 3813
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- ローカル環境およびクラウド連携によるAIチャット、画像生成、動画生成（根拠: What is in the box）

- リポジトリのマップ作成や変更の差分表示を行うコーディングエージェント（根拠: What is in the box）

- ローカルまたはネットワーク経由での音声対話やモデルの比較・ベンチマーク機能（根拠: What is in the box）


### 利用例

- プライバシーを重視した環境で、ローカルのAIモデルを使ったチャットや文章作成を行う（README明記／根拠: In short）

- ComfyUIなどのバックエンドを利用して、ローカルPC上で画像や動画を生成する（README明記／根拠: What is in the box）

- プロジェクトのコード修正やリポジトリの解析をコーディングエージェントに依頼する（README明記／根拠: What is in the box）


### 最初に試すこと

ソースコードから開発モードでアプリを起動し動作を確認する

1. git clone https://github.com/PurpleDoubleD/locally-uncensored.git

2. cd locally-uncensored

3. npm install

4. npm run dev


成功の目安: ブラウザ向け開発モードが正常に起動すること

未確認: macOS版における一部機能（リモートアクセスや自動更新など）の完全な動作確認状況／iPhoneアプリのApp Storeでの審査通過時期およびGoogle Play版のリリース時期


## 9. [jesdga95/basalt](https://github.com/jesdga95/basalt)

**概要:** Basaltは、NVIDIA Blackwell GPUに最適化されたローカル推論エンジンです。複数の大規模言語モデルをサポートし、OpenAIおよびAnthropic互換のAPIを提供します。

- 言語: C++
- 今週のスター: 2714
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- NVIDIA Blackwell GPUや統合Blackwellを搭載したLinuxおよびWindows環境で動作する（根拠: README冒頭）

- OpenAIおよびAnthropic互換のAPIサーバー機能を提供する（根拠: README冒頭）

- 文書や画像の読み込み、対応モデルでの動画の読み込みをサポートする（根拠: Video）


### 利用例

- ローカル環境で大規模言語モデルの推論サーバーを立ち上げ、API経由でチャット補完などのリクエストを送信する（README明記／根拠: Quick start）

- VRAMに収まりきらない混合専門家モデルの専門家部分をシステムRAMに配置して実行する（README明記／根拠: README冒頭）


### 最初に試すこと

モデルのダウンロードと設定ファイルを用いたサーバーの起動、およびAPI経由でのメッセージ送信の確認

1. uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models

2. basalt_config.jsonを作成しモデル設定を記述する

3. bin/basalt serve --config basalt_config.jsonを実行してサーバーを起動する

4. curlコマンドを使用してAPIにリクエストを送信する


成功の目安: サーバーが起動し、APIからの応答で意図した返信が得られること

未確認: 対応モデルの具体的な精度や内部アーキテクチャの詳細な挙動／マルチGPU環境での詳細なセットアップ手順の全容


## 10. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

**概要:** 数字生命卡兹克によるオープンソースのAI Skills（エージェント向け構造化指令集）の合集です。Claude Code、Codex、Cursorなどの40以上のAgentに対応しており、多模型协作（agent-cast）、リーダーによる目標定義、ストレージ分析・クリーンアップ、AI情報取得、ドキュメント・記憶の同期（neat-freak）、横縦分析による調査レポート作成、独自スタイルの文章執筆など、実用的な7つのスキルを提供します。

- 言語: Python
- 今週のスター: 1082
- ライセンス: MIT
- AI分析状態: ok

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



## Zenn

- [同じ IAM ロールを使うエージェントを、IAM のエージェント ID で見分ける](https://zenn.dev/exwzd/articles/20261217-iam-agent-identity-runtime) — 伊賀 裕展

- [Laravel Rustが出たので、個人開発のサービスをリプレイスしてみた](https://zenn.dev/kra8/articles/bc8685bed4e014) — kra8

- [Two-TowerモデルとElasticsearchで実現する検索結果のパーソナライズ](https://zenn.dev/dmmdata/articles/d5992a0ac55087) — ueda

- [人間のレビューに頼らずに、Python 4,000行を2週間で TypeScript に移植した](https://zenn.dev/bita/articles/5b4537891fd9cb) — にゃんこフロー

- [E2EをAIに丸投げする前の整備](https://zenn.dev/levtech/articles/c022b2c9d5c019) — にんふ

- [『エンジニアのための自己管理入門』はいつか燃え尽きてしまうあなたのための一冊](https://zenn.dev/levtech/articles/for-you-who-will-burn-out-someday) — もりた

- [Go1.28以降は構造体を渡すのが短く書けそう](https://zenn.dev/aqyuki/articles/go-type-inferred-composite-literal) — しろね

- [AIで仕事は速くなったのに、なぜ私たちは疲れるのか](https://zenn.dev/mkj/articles/f7dd45ec09a336) — Tadashi Onishi

- [盛り上がったはずのClaude Code交流会に誰も来なくなった話](https://zenn.dev/safie_inc/articles/1a26dcf7454f2d) — yochimonji

- [Unity 7 の ECS for All とその裏側](https://zenn.dev/ruccho/articles/unity-7-ecs-status) — ruccho

- [ローカルLLMでメールから予定を取り出すアプリを作りながら学んだこと](https://zenn.dev/972697325291316/articles/ce108d386849af) — 972697325291316

- [useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns) — calloc134

- [Rustで電卓を作った](https://zenn.dev/matcha_445/articles/b3fef2bbde1086) — まっちゃ

- [プレゼンテーションの自己紹介に意図を持たせる](https://zenn.dev/knowledgework/articles/cdca056bf193c0) — munetoshi

- [GitHubの設定画面をポチポチする生活から卒業する](https://zenn.dev/tmknom/articles/repository-configurator) — tmknom

- [エンジニアに信頼されるPdMになるために、私はシステム構成図を書いた](https://zenn.dev/softbank/articles/1ad6f9bea41ecc) — 中村友哉

- [AIにAWS CLIを実行させるときaws sso loginのprofileさえ制限すれば安心だと思っていたがそんなことはなかった](https://zenn.dev/genda_jp/articles/62d965b8a9fc1c) — なみき

- [週明けに出勤したら、CI の LLM 料金が 15 万円になっていた](https://zenn.dev/timetree/articles/ci-llm-cost-weekend-loop) — yana-gi

- [リグレッションテストほぼ自動化したやで (^_^)v](https://zenn.dev/kauche/articles/8bf74bb1e73085) — 亀井亮介@カウシェ

- [地獄への道は、AI駆動開発の「非決定論×非決定論」で舗装されている](https://zenn.dev/karamage/articles/b43b54961559ea) — karamage


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。