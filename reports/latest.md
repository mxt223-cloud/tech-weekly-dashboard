# Tech Daily — 2026-12-20

生成日時: 2026-12-20T08:57:56.420001+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、自動化されたペネトレーションテストやレッドチーム演習を実行するためのオープンソースの自律型ハッキングエージェントです。Docker Composeなどを用いたターミナルCLI環境を通じて、現実的な攻撃チェーンの構築や専門的なエージェントによる検証をサポートします。

- 言語: Python
- 今週のスター: 8898
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- 16種類の専門的なエージェントによる偵察、悪用、権限昇格などのキルチェーンの実行（根拠: Agents）

- Kali Linuxサンドボックスによる安全なコマンド実行と隔離環境の提供（根拠: Why Decepticon?）

- 対話型シェルにおける永続的なtmuxセッションと自動プロンプト検知（根拠: Why Decepticon?）


### 利用例

- 自律的なレッドチーム演習によるサイバーセキュリティの脆弱性検証（README明記／根拠: What is Decepticon?）

- SDKやライブラリとしての組み込みによるカスタムオーケストレーターの開発（README明記／根拠: Use as a library (pip)）


### 最初に試すこと

DecepticonのOSSリリースをインストールし、インタラクティブなCLIを通じてセットアップと起動を行う

1. curl -fsSL https://decepticon.red/install | bash

2. decepticon onboard

3. decepticon


成功の目安: コアサービスが起動し、ターミナルCLIが正常に立ち上がること

未確認: Rustランタイムの詳細な実装状況や完全な動作仕様／未公開のデスクトップアプリおよびモバイルアプリの具体的なリリース時期


## 2. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、図集、動画、音声、小説、ゲームなどの成人向けコンテンツを横断的に検索、閲覧、管理できるクロスプラットフォーム対応のクライアントです。

- 言語: TypeScript
- 今週のスター: 12361
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- 二次元、三次元、メディアタイプのフィルタリングや複数サイトの同時検索、リンクやコードの直接入力による作品へのアクセスに対応しています。（根拠: 機能概览）

- 漫画のスクロールや見開き読み、動画の倍速・続編再生、小説の朗読機能などを備えています。（根拠: 機能概览）

- 漫画、動画、音声、小説などのオフラインダウンロードや、CBZ・PDF形式での書き出しが可能です。（根拠: 機能概览）


### 利用例

- 複数の成人向けコンテンツサイトの作品をまとめて検索し、お気に入りの作品を管理・追跡する。（README明記／根拠: 功能概览）

- お気に入りの漫画や動画を端末にダウンロードして、オフライン環境で楽しむ。（README明記／根拠: 功能概览）

- アプリロックや無痕（シークレット）閲覧、カバーのぼかし機能などを用いてプライバシーを保護する。（README明記／根拠: 功能概览）


### 最初に試すこと

アプリ上でコンテンツを検索し、閲覧・お気に入り登録を行う

1. 「发现」を選択してコンテンツカテゴリを選ぶか、作品名、タグ、リンク、コードで検索する。

2. 作品を開いて閲覧または再生し、「收藏」に追加する。

3. 主海の「继续看 → 全部」から続きを視聴する。


成功の目安: 作品の検索、閲覧、およびお気に入りへの追加と続きからの視聴ができること

未確認: macOS向けネイティブクライアントの正確なリリース時期／各サードパーティ製プラグインの詳細な仕様と安全性


## 3. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 3250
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


## 4. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**概要:** Context Modeは、11種類のコーディングエージェントに対応する、無料かつローカル動作のプラグインです。ツール実行結果の全出力をエージェントのコンテキストウィンドウに入れず、ローカルのSQLiteデータベースにインデックス化することでコンテキストサイズを大幅に削減します。

- 言語: JavaScript
- 今週のスター: 6346
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- ローカルのサンドボックス環境で処理を実行し、完全な出力をSQLiteインデックスに保持する（根拠: Why）

- エージェントが短いスクリプトを記述することで、必要なデータのみをコンテキストに送信する（根拠: Why）

- すべてのデータをローカルの `~/.context-mode` に保存し、テレメトリ情報を含まない（根拠: Security and privacy）


### 利用例

- GitHub CLIを使って大量のIssuesやPull Requestsの一覧を取得し、コンテキスト容量を削減する（README明記／根拠: Use cases）

- Vitestなどのテスト実行結果の膨大なログをローカルに保持し、必要な部分だけをエージェントに渡す（README明記／根拠: Use cases）

- ドキュメントページやブラウザのスクリーンショットの出力を外部に出さず、ローカルで検索可能にする（README明記／根拠: Use cases）


### 最初に試すこと

インストール手順を確認し、プラグインの利用を開始する

1. READMEに記載されている install.md を参照してプラグインをインストールする

2. 必要に応じて `context-mode doctor` コマンドを実行して環境を確認する


成功の目安: プラグインがインストールされ、エラーなく動作確認ができること

未確認: インストールに関する具体的なコマンドライン手順の詳細（install.mdの内容）


## 5. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント型エンジニアリングのためのベストプラクティスや設定例（サブエージェント、コマンド、スキル、ワークフロー、MCPサーバーなど）をまとめたリポジトリです。

- 言語: HTML
- 今週のスター: 3360
- ライセンス: MIT
- AI分析状態: ok

### できること

- サブエージェント、コマンド、スキル、ワークフロー、MCPサーバーなどの概念や設定例を提供する（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeの高度な機能やエージェント設定のベストプラクティスを学習・実装する（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリの構成を確認する

1. リポジトリ内のCONCEPTSセクションを確認する


成功の目安: CONCEPTSセクションに記載されている各機能の配置や関連リンクを把握できること

未確認: 具体的なインストール手順やQuick StartコマンドはREADMEの提供範囲外のため記載されていない


## 6. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された、高速で現代的なWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11510
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- プロセス、パフォーマンス、ファイル占有、履歴回溯などの機能を備えています。（根拠: ✨ 特性）

- システムタスクマネージャーと比較して、高速なページ切り替えや冷启动を実現しています。（根拠: ⚡ 与系统任务管理器对比）

- Windows 10およびWindows 11に対応しています。（根拠: 💻 系统要求）


### 利用例

- 日常のシステム監視やプロセスの管理に使用する。（README明記／根拠: ✨ 特性）

- ファイルやフォルダをドラッグして占用しているプロセスを調査する。（README明記／根拠: ✨ 特性）

- AIクライアントからMCPを使用してプロセスや性能情報をクエリする。（README明記／根拠: ✨ 特性）


### 最初に試すこと

ソースコードから開発モードでビルドして起動する

1. リポジトリのルートディレクトリでPowerShellを開く

2. .\start.bat を実行する


成功の目安: 開発モードでアプリケーションが起動し、変更が自動コンパイルされること

未確認: 正確な内部実装の詳細や、AI連携機能の具体的なAPI仕様


## 7. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

**概要:** LangBotは、様々なチャットアプリにAIエージェントやワークフローを統合するためのオープンソースプラットフォームです。Discord、Slack、Telegram、WeChatなどのアプリに対応し、独自のモデルやDify、Coze、n8nなどの外部ツールと連携して、コミュニティの管理や定型業務の自動化を行うことができます。

- 言語: Python
- 今週のスター: 3197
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


## 8. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Magnitudeは、GPU、RAM、SSDにモデルを分散させることで、日常的なMacやPC上で強力なオープンモデルを実行できるようにするオープンソースの推論エンジンです。

- 言語: Rust
- 今週のスター: 4978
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


## 9. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

**概要:** Hermes Agentは、Nous Researchが開発した自己改善型AIエージェントです。学習ループやスキル作成機能を備えており、TelegramやDiscordなどの多様なメッセージングプラットフォームやCLIから操作できます。

- 言語: Python
- 今週のスター: 3924
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- 経験からスキルを自動作成し、使用中に自己改善する学習ループ機能を持っています。（根拠: README冒頭）

- Telegram、Discord、Slack、WhatsApp、Signal、CLIなどの複数プラットフォームに単一のゲートウェイプロセスから対応しています。（根拠: README冒頭）

- Cronスケジューラが組み込まれており、自然言語で定期的な自動化タスクを実行できます。（根拠: README冒頭）


### 利用例

- 日報の作成や夜間のバックアップ、週次監査などの定型作業を自動化する。（README明記／根拠: README冒頭）

- ローカル環境だけでなく、低価格のVPSやクラウドVM上でエージェントを稼働させる。（README明記／根拠: README冒頭）


### 最初に試すこと

Hermes Agentのインストールを行い、インタラクティブなチャットを開始する。

1. Linux、macOS、WSL2の場合は curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash を実行する（Windowsの場合はPowerShellで iex (irm https://hermes-agent.nousresearch.com/install.ps1) を実行する）。

2. source ~/.bashrc または source ~/.zshrc でシェルを再読み込みする。

3. hermes コマンドを実行してチャットを開始する。


成功の目安: ターミナル上でHermes Agentが起動し、会話を始められること。

未確認: 特定の独自プラグインの具体的な内部実装詳細／詳細なベンチマーク結果


## 10. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

**概要:** Kronosは金融市場のローソク足（Kライン）データに特化したオープンソースの基盤モデル（Foundation Model）であり、時系列データの予測や独自データに対するファインチューニングを行う機能を提供します。

- 言語: Python
- 今週のスター: 1406
- ライセンス: MIT
- AI分析状態: ok

### できること

- OHLCV等の連続的かつ多次元なKラインデータを階層的な離散トークンに量子化する専門のトークナイザーを備えています。（根拠: Introduction）

- KronosPredictorクラスを使用して、単一データまたは複数データ（バッチ処理）に対する将来の予測を生成できます。（根拠: Making Forecasts）

- Qlib等を用いた独自データに対するトークナイザーと予測モデルのファインチューニングやバックテストのパイプラインを提供しています。（根拠: Finetuning on Your Own Data (A-Share Market Example)）


### 利用例

- 金融市場のローソク足データに基づいた将来の価格や取引量の変動予測（README明記／根拠: Making Forecasts）

- 中国A株市場等の独自データを用いたモデルのファインチューニングとバックテストによる戦略評価（README明記／根拠: Finetuning on Your Own Data (A-Share Market Example)）

- ライブデモを通じたBTC/USDT取引ペアの24時間先予測結果の可視化の確認（README明記／根拠: Live Demo）


### 最初に試すこと

依存関係のインストールと予測の実行

1. pip install -r requirements.txt

2. Pythonスクリプト上でKronosTokenizerおよびKronosモデルをロードして予測を実行する


成功の目安: 予測結果のDataFrameが出力され、エラーなく予測値が生成されること

未確認: 実際の運用環境における詳細な利益率やリスク管理性能



## Zenn

- [Ceph から学ぶストレージ入門](https://zenn.dev/r4ynode/articles/ceph-storage-intro) — Ray

- [M5Stack との蜜月を目指して](https://zenn.dev/micchiebear/articles/58f75b779194bb) — micchie

- [人に見せるREADMEをもっとリッチにしよう](https://zenn.dev/9me/articles/a56f10b524878f) — kume

- [Unityでニューラルシェーディングを実装してみた](https://zenn.dev/romgameclient/articles/f5058db7c280d6) — Rom

- [Nano Banana 3のレイヤーでLive2Dバ美肉](https://zenn.dev/acntechjp/articles/zenn-nb3-live2d-babiniku) — Shinya Koike

- [VPNをプロトコルレベルで理解する](https://zenn.dev/gorugoo/articles/fe963211a08f90) — GoRuGoo

- [Cloudflare Workers で、VPC も API キーもなしに内部 API を閉じる](https://zenn.dev/yasuakiomokawa/articles/d0054769f4f69d) — Yasuaki Omokawa

- [エンジニアのLean入門ガイド ─ AIが書いたコードの正しさを、どうやって確かめる？](https://zenn.dev/karamage/books/bd6fad78f81c42) — karamage

- [Claude Code Projectsにすべての作業を移して、ターミナルでClaude Codeを起動しなくなった](https://zenn.dev/atamaplus/articles/04f7cca0ef37b0) — yutake27

- [新登場『Gemini Agent』を実機検証！自律実行・承認フロー・管理コンソールまで徹底解説](https://zenn.dev/softbank/articles/8263621ebd895d) — Yuto Nagayama

- [AI駆動開発の認知負荷を下げるために自分がやっている工夫](https://zenn.dev/choimake/articles/ai-dev-cognitive-load-tips) — choimake

- [ECS Fargate の踏み台に移行した話](https://zenn.dev/levtech/articles/99358abbdbb87f) — Gardener

- [大規模言語モデル(Noetra-226B-A20)の開発：事後学習と生成の高速化](https://zenn.dev/noetra_techblog/articles/090c0938ed32b7) — Noetra開発戦略室

- [「お前のそれは絶対に売れない」個人開発をリリースしたら営業職の友達に2時間説教された話](https://zenn.dev/yu_yukk_y/articles/9905be6b8956ef) — ゆっきー。

- [入社 2 か月、AI 駆動開発の認知負荷とどう付き合ってきたか](https://zenn.dev/hacobu/articles/a072cd829f43cd) — kackey

- [Cloudflare Workers の OIDC Bindings を試してみる](https://zenn.dev/mierune/articles/cloudflare-workers-oidc-bindings) — NEKOYASAN

- [ローカルLLMのコーディングエージェントを試してみた](https://zenn.dev/mediba/articles/bda41840a0f52f) — mdbr92

- [私の結婚披露宴と脅威分析とリスクマネジメント](https://zenn.dev/usuginu/articles/65cf9d5d3133e3) — うすぎぬ

- [その個人情報、手放せます。住所を持たずに配送できる設計](https://zenn.dev/pandanoir/articles/payment-token-official-name) — クロパンダ

- [今年使ったGo周りの技術スタック](https://zenn.dev/aqyuki/articles/2026-go-tech-stack) — しろね


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。