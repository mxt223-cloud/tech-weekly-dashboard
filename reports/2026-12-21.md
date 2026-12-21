# Tech Daily — 2026-12-21

生成日時: 2026-12-21T09:37:28.315531+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、自動化されたペネトレーションテストやレッドチーム演習を実行するためのオープンソースの自律型ハッキングエージェントです。Docker Composeなどを用いたターミナルCLI環境を通じて、現実的な攻撃チェーンの構築や専門的なエージェントによる検証をサポートします。

- 言語: Python
- 今週のスター: 9491
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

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


## 2. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 3746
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


## 3. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** Claude Codeを活用したエージェント開発やオーケストレーションワークフローの実装、ベストプラクティスをまとめたリポジトリです。

- 言語: HTML
- 今週のスター: 4495
- ライセンス: MIT
- AI分析状態: ok

### できること

- サブエージェント、カスタムコマンド、スキルの定義と管理（根拠: 🧠 CONCEPTS）

- ワークフロー、フック、MCPサーバー、設定ファイルの管理（根拠: 🧠 CONCEPTS）

- プラグインのサポートとマーケットプレイスの活用（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeを用いたエージェント型エンジニアリングやワークフローの構築（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリの提供する構造を確認する

1. リポジトリのセクションやドキュメントを参照する


成功の目安: 各種概念や設定ファイルの実装例を把握できる

未確認: 具体的なインストール手順やQuick Startのコマンド


## 4. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、画像、動画、音声、小説、ゲームなどの成人向けコンテンツをまとめて検索、閲覧、管理できるクロスプラットフォームのクライアントアプリです。

- 言語: TypeScript
- 今週のスター: 10070
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- 複数のサイトから横断的にコンテンツを検索し、リンクや番号からも直接作品にアクセスできます。（根拠: 機能概览）

- 漫画の閲覧、動画の再生、音声や小説の視聴に加え、オンラインゲームのプレイも可能です。（根拠: 機能概览）

- お気に入りのグループ分けや、進捗の保存、新着チャプターの確認、お気に入りタイトルのダウンロードができます。（根拠: 機能概览）


### 利用例

- 「発見」タブでカテゴリーやサイトをブラウジングし、作品やタグを指定して検索する（README明記／根拠: 快速上手）

- 作品を開いて閲覧や再生を行い、オフラインで利用したい場合はダウンロード機能を使う（README明記／根拠: 快速上手）

- ホーム画面の「続ける」や「お気に入り」から新着チャプターを確認して続きを楽しむ（README明記／根拠: 快速上手）


### 最初に試すこと

アプリを起動して作品を検索・閲覧する

1. 「発見」でコンテンツ分類を選択する

2. サイトをブラウジングするか、作品・タグ・リンク・番号で検索する

3. 作品を開いて閲覧または再生する


成功の目安: 目的の作品を見つけて閲覧や再生を開始できること

未確認: macOS用原生客户端の具体的なリリース時期／Android以外のプラットフォームにおける正式な推奨利用時期


## 5. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された高速で現代的なWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11319
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- プロセス、パフォーマンス、履歴、ファイル占用、接続とポートの管理などの機能を提供します。（根拠: ✨ 特性）

- システムタスクマネージャーと比較して、ページ切り替え、ソート、冷起動の速度が高速です。（根拠: ⚡ 与系统任务管理器对比）

- MCPを通じたAIアクセスによるプロセスやパフォーマンスなどの只読クエリに対応しています。（根拠: ✨ 特性）


### 利用例

- ファイルやフォルダーをウィンドウにドラッグして、それを占有しているプロセスを特定する。（README明記／根拠: ✨ 特性）

- CPUのコア別周波数や温度、ネットワーク速度などの詳細なハードウェア情報を確認する。（README明記／根拠: ✨ 特性）

- 過去の履歴から時間範囲を選択し、任意の時点でもっとも忙しかったプロセスを回顧する。（README明記／根拠: ✨ 特性）


### 最初に試すこと

開発モードでArgusを起動し動作を確認する

1. リポジトリのルートディレクトリでPowerShellを開く

2. .\start.bat を実行する


成功の目安: 開発モードでアプリケーションが起動し、自動コンパイルと再起動が行われること

未確認: 詳細なハードウェアセンサーの完全なサポート範囲／将来のロードマップで予定されている機能の実装状況


## 6. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 4287
- ライセンス: MIT
- AI分析状態: ok

### できること

- スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポート確認をエージェントに指示して実行できる（根拠: README冒頭）

- 8種類の合成エフェクト（マスクやタイミングを含む実行可能なサンプル付き）を提供する（根拠: Inside v3）


### 利用例

- 新機能のデモや製品アップデート、説明用のローンチムービーをコードから作成する（README明記／根拠: README冒頭）

- 翻訳ツールの機能紹介として、フォーマルな表現と親しい表現の変化を動画で示す（README明記／根拠: Try a brief）

- 太陽食の仕組みについて、月の影の動きを用いて分かりやすく説明する動画を作る（README明記／根拠: Try a brief）


### 最初に試すこと

スタンドアロンのスキルをターミナルからインストールする

1. npx skills add Leonxlnx/cinetic --skill cinetic-studio


成功の目安: エラーなくスキルが追加されること

未確認: 詳細な依存関係やローカルレンダリングのPython環境構築における追加の前提条件


## 7. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**概要:** Context Modeは、11種類のコーディングエージェント向けに提供されている無料かつローカルなプラグインです。エージェントのコンテキストウィンドウにツール出力を直接入れないようにすることで、データ量を大幅に削減し、すべての使用データをローカルのSQLiteインデックスに保存します。

- 言語: JavaScript
- 今週のスター: 4725
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- ローカルのサンドボックスとSQLiteインデックスを使用して、ツールの完全な出力を保持し、エージェントが必要とする部分だけを渡す。（根拠: Why）

- プロジェクトごとに~/.context-mode内にデータベースを作成し、すべてのデータをローカルに保存する。（根拠: Security and privacy）

- 使用データ、イベント、クラッシュレポートなどのテレメトリーを送信しない（ゼロ・テレメトリー）。（根拠: Why）


### 利用例

- Chrome DevTools MCPのtake_snapshotを使用する際に、生データから必要な部分だけを抽出してコンテキストに含める。（README明記／根拠: Use cases）

- GitHub CLIのgh issue listやgh pr listの結果を外部化・インデックス化し、大量のデータをコンテキストから除外する。（README明記／根拠: Use cases）

- VitestやBiomeなどのテスト・リント実行時の大量の出力をローカルに保持し、やり取りのデータ量を削減する。（README明記／根拠: Use cases）


### 最初に試すこと

インストール手順を確認し、対応するエージェントでContext Modeの利用を開始する

1. READMEに記載されている指示に従い、install.mdを参照してエージェントにリポジトリをインストールする。


成功の目安: エージェントにプラグインがインストールされ、ローカルでのデータ管理が有効になること。

未確認: 具体的なインストールコマンドやQuick Startのコードスニペット（README本文からは省略されており、install.mdを参照する必要があるため）


## 8. [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)

**概要:** libredeskは、メール、ライブチャット、WhatsAppに対応したオープンソースかつセルフホスト可能なカスタマーサポート向けソフトウェアです。単一のバイナリとして配布され、ヘルプセンターやAI機能も備えています。

- 言語: Go
- 今週のスター: 1662
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- メール、ライブチャット、WhatsAppの会話を一つの場所で管理する共有受信トレイ機能を提供します。（根拠: Inbox and channels）

- ナレッジベースを使用したライブチャットでの質問への自動応答や、エージェントへの引き継ぎを行うAIアシスタント機能があります。（根拠: Help center and AI）

- ルール定義による自動割り当て、マクロ、SLA管理、CSATおよび分析機能などのワークフロー管理が可能です。（根拠: Workflow and reporting）


### 利用例

- 企業のカスタマーサポート窓口として、メールやチャット、WhatsAppからの問い合わせを一つの受信トレイで効率的に処理する。（README明記／根拠: Inbox and channels）

- 検索可能で多言語対応のナレッジベース（ヘルプセンター）を公開し、顧客自身での問題解決を促す。（README明記／根拠: Help center and AI）

- Dockerを使用してローカル環境やサーバー上で迅速にサポートデスクシステムを構築し運用する。（README明記／根拠: Docker）


### 最初に試すこと

Dockerを使用してlibredeskをローカル環境で起動し、システムユーザーのパスワードを設定する

1. curl -LO https://github.com/abhinavxd/libredesk/raw/main/docker-compose.yml

2. curl -LO https://github.com/abhinavxd/libredesk/raw/main/config.sample.toml

3. cp config.sample.toml config.toml

4. docker compose up -d

5. docker exec -it libredesk_app ./libredesk --set-system-user-password


成功の目安: http://localhost:9000 にアクセスし、ユーザー名 System と設定したパスワードでログインできること

未確認: 詳細な外部API仕様や対応しているすべてのOIDCプロバイダーのリスト／具体的なAIモデルの種類やプロバイダーの詳細


## 9. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**概要:** google-gemini/gemini-skillsは、Gemini API、SDK、モデルインタラクションを活用するためのスキル（文脈追加のための軽量な技術）を提供するライブラリです。

- 言語: Python
- 今週のスター: 2090
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- Gemini APIアプリ開発のためのスキル（テキスト生成、マルチターンチャット、ストリーミング、ファンクションコーリング、構造化出力など）を提供します。（根拠: Skills in this repo）

- シェルからGemini APIを呼び出すためのスキル（テキスト・メディア生成、ファイル・YouTube分析など）を提供します。（根拠: Skills in this repo）

- リアルタイムの双方向音声・動画ストリーミングアプリを構築するためのリアルタイムライブAPIスキルを提供します。（根拠: Skills in this repo）


### 利用例

- Vercel skills CLIやContext7 skills CLI、各種コーディングアシスタントを使用してスキルをインストールし、AIエージェントにGemini APIの関連コンテキストを追加する。（README明記／根拠: Installation）


### 最初に試すこと

Vercel skills CLIを使用してスキルをインタラクティブに参照およびインストールする

1. npx skills add google-gemini/gemini-skills --list


成功の目安: スキルがリスト表示され、インストールが実行できること

未確認: 具体的なAPIキーの設定方法や、スキル内部の各ソースコードの動作詳細


## 10. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Magnitudeは、GPU、RAM、SSDにモデルを分散させることで、日常的なMacやPC上で強力なオープンモデルを実行できるようにするオープンソースの推論エンジンです。

- 言語: Rust
- 今週のスター: 4510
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



## Zenn

- [AIによる投資戦略量産から1年、次のテーマは「メタゲームを攻略せよ！！！」になる](https://zenn.dev/gamella/articles/f10ffdd5f15d70) — Tomoya Kitayama | AlpacaTech

- [AI-DLC 2.12 で複数リポジトリをチームで分担する](https://zenn.dev/aws_japan/articles/aidlc-workflows-multirepo-kiro-cli) — Yoshitaka Kawaji

- [Authorization: Bearer を書くのをやめて、DPoPを使おう](https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer) — yutotuy

- [Lindera による日本語係り受け解析と、全文検索・テキストマイニングへの応用](https://zenn.dev/mosuka/articles/4a8164d318c70c) — mosuka

- [Anthropic が発表した新言語 Rattle が気になったので覗いてみた](https://zenn.dev/suzuki_hoge/articles/2026-12-rattle-789368b8d8c061) — ほげさん

- [RTX 3060 12GB で Sync-Strata を実測：Qwen4 が4倍速の約100トークン/秒, 125B も約40](https://zenn.dev/bpf/articles/c226ce9dea6851) — BpF_BitespotFactory_バイツポットファクトリー

- [Ceph から学ぶストレージ入門](https://zenn.dev/r4ynode/articles/ceph-storage-intro) — Ray

- [複数プロジェクトを並行で回すときに意識していたこと](https://zenn.dev/edash_tech_blog/articles/5f6726b16ffd0c) — imue

- [M5Stack との蜜月を目指して](https://zenn.dev/micchiebear/articles/58f75b779194bb) — micchie

- [デジタル庁「AI駆動開発実践ガイドブック」（DS-930）を整理する](https://zenn.dev/gekal/articles/digital-agency-ai-driven-development-guidebook) — gekal

- [人に見せるREADMEをもっとリッチにしよう](https://zenn.dev/9me/articles/a56f10b524878f) — kume

- [Nano Banana 3のレイヤーでLive2Dバ美肉](https://zenn.dev/acntechjp/articles/zenn-nb3-live2d-babiniku) — Shinya Koike

- [VPNをプロトコルレベルで理解する](https://zenn.dev/gorugoo/articles/fe963211a08f90) — GoRuGoo

- [エンジニアのLean入門ガイド ─ AIが書いたコードの正しさを、どうやって確かめる？](https://zenn.dev/karamage/books/bd6fad78f81c42) — karamage

- [Claude Code Projectsにすべての作業を移して、ターミナルでClaude Codeを起動しなくなった](https://zenn.dev/atamaplus/articles/04f7cca0ef37b0) — yutake27

- [新登場『Gemini Agent』を実機検証！自律実行・承認フロー・管理コンソールまで徹底解説](https://zenn.dev/softbank/articles/8263621ebd895d) — Yuto Nagayama

- [AI駆動開発の認知負荷を下げるために自分がやっている工夫](https://zenn.dev/choimake/articles/ai-dev-cognitive-load-tips) — choimake

- [ECS Fargate の踏み台に移行した話](https://zenn.dev/levtech/articles/99358abbdbb87f) — Gardener

- [入社 2 か月、AI 駆動開発の認知負荷とどう付き合ってきたか](https://zenn.dev/hacobu/articles/a072cd829f43cd) — kackey

- [ローカルLLMのコーディングエージェントを試してみた](https://zenn.dev/mediba/articles/bda41840a0f52f) — mdbr92


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。