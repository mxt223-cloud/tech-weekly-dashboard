# Tech Daily — 2026-12-27

生成日時: 2026-12-27T09:59:44.700033+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [google/GNM](https://github.com/google/GNM)

**概要:** GNMは、高精度な3Dパラメトリック人体モデルおよび認識スタックを提供するオープンエコシステムです。NumPy、JAX、PyTorch、TensorFlowなどの複数フレームワークをサポートし、顔や全身のモデル形状構築や単眼画像からの3Dメッシュ推論・最適化を行えます。

- 言語: Python
- 今週のスター: 7764
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- GNM Shapeによる、顔や目、歯、舌の形状、セマンティックパラメータサンプリングを備えた高精度な3D頭部統計モデル（GNM Head）および、全身・頭部・手を統合したモデル（GNM Body）の提供（根拠: GNM Ecosystem Packages）

- GNM Head Predictionによる、制約のないRGB画像や単眼動画から表現力豊かな3D GNM Headメッシュへの変換（推論および最適化）（根拠: GNM Ecosystem Packages）

- NumPy、JAX、PyTorch、TensorFlowの複数フレームワークのバックエンドサポート（根拠: GNM Ecosystem Packages）


### 利用例

- コンピュータビジョンやコンピュータグラフィックス、生成AIにおける人体形状や外観の表現（README明記／根拠: README冒頭）

- 単眼カメラで撮影された動画や画像からの3Dアバター生成やキャラクターのモデリング（提案／根拠: GNM Ecosystem Packages）


### 最初に試すこと

リポジトリのクローンと開発環境の構築、およびパッケージのインストールを行う

1. mamba create -n gnm python=3.12

2. mamba activate gnm

3. git clone https://github.com/google/gnm.git

4. cd gnm

5. pip install -e ".[all]"


成功の目安: エラーなく仮想環境が作成され、GNMおよび関連パッケージがローカルにインストールされること

未確認: 各サブパッケージ（gnm/shapeやgnm/predictionなど）の詳細な利用コードやPythonコード上の具体的なAPI実行例


## 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cinetic Studioは、コーディングエージェント向けのモーションデザイン用スキルです。ローンチフィルムや機能デモ、解説動画などのスクリプト作成、アニメーション、音声の編集、エクスポートの確認をエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 8807
- ライセンス: MIT
- AI分析状態: ok

### できること

- エージェントに指示してローンチフィルムや機能デモなどの動画のスクリプト作成やアニメーション制作、音楽との合わせ込みを行える。（根拠: README冒頭）

- テキストをパスに沿って曲げたり、文字の中に動画を配置したり、音声を単語ごとにタイミング調整できる。（根拠: README冒頭）

- Python環境やFFmpegを用いたローカルでのレンダリング、Pythonスクリプトによるグラフィックスタディやエフェクトのプレビュー生成が行える。（根拠: Install Studio）


### 利用例

- 翻訳ツール向けに、友人宛てと新しいクライアント宛てで招待文が変わる様子を示す20秒の機能紹介フィルムを作成する。（README明記／根拠: Try a brief）

- 月の影の動きを示して、日食が毎月起きない理由を音声なしで明確に説明するアニメーションを作成する。（README明記／根拠: Try a brief）

- ページエディタのローンチフィルムを作成し、テキストのラップ機能がどのように動作するかをパンフレットの川を用いて示す。（README明記／根拠: Try a brief）


### 最初に試すこと

Cinetic Studioスキルをターミナルから追加し、ローカル環境でプレビュー用のスクリプトを実行する。

1. npx skills add Leonxlnx/cinetic --skill cinetic-studio をターミナルで実行する。

2. python skills/cinetic-studio/scripts/graphic_study.py --font "fonts/Medium.ttf" --sheet out/Blue.png --movie out/Blue.mp4 を実行してスタディをレンダリングする。


成功の目安: 指定したコマンドがエラーなく実行され、出力ファイルが生成されること。

未確認: サポートされているエージェントプラットフォームのClaude CodeおよびCodex CLI以外の詳細な対応環境／利用する音声カタログやフォントなどのサードパーティ製アセットの具体的なライセンス詳細


## 3. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**概要:** Reverse API Engineerは、任意のウェブサイトのトラフィックや操作から、型付きのAPIクライアント（Python、JavaScript、TypeScriptなど）を自動生成するツールです。

- 言語: Python
- 今週のスター: 6164
- ライセンス: MIT
- AI分析状態: ok

### できること

- エージェントまたは手動操作によるウェブサイトの閲覧とネットワークトラフィックのHARファイルへのキャプチャ（根拠: How it works）

- 設定されたモデルを使用して、複数言語（Python、JavaScript、TypeScript、Goなど）で動作するAPIクライアントコードを自動生成（根拠: How it works）

- 独立した環境での安全なエンジニアリングを行うための「アイソレートモード」の提供（根拠: Isolated runs）


### 利用例

- キャリアページの求人情報検索など、特定のウェブサイトのAPIを自動解析して型付きクライアントを作成する（README明記／根拠: Use it from your coding agent）

- Airbnbなどの検索結果から価格や評価を含むデータを取得するスクリプトを生成する（README明記／根拠: RAE Desktop preview）

- 複数のウェブサイトをバッチ処理で一括して並列処理し、APIデータを取得する（README明記／根拠: CLI）


### 最初に試すこと

ツールをインストールして対話セッションを起動する

1. uv tool install reverse-api-engineer

2. reverse-api-engineer


成功の目安: ブラウザが開き、タスクの入力プロンプトが利用可能になること

未確認: sandbox機能における特定のOSでの制限事項の完全な挙動／各種AIモデルの具体的なレスポンス速度や正確性


## 4. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** 3FS (Fire-Flyer File System) は、AIの学習および推論ワークロードの課題に対処するために設計された、高性能な分散ファイルシステムです。最新のSSDとRDMAネットワークを活用し、大規模なスループットと一貫性を提供します。

- 言語: C++
- 今週のスター: 2021
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- ディスアグリゲーション・アーキテクチャにより、数千台のSSDのスループットと数百台のストレージノードのネットワーク帯域を結合します。（根拠: Performance and Usability）

- CRAQ (Chain Replication with Apportioned Queries) による強一貫性を提供します。（根拠: Performance and Usability）

- FUSEおよびUSRBIO (ユーザー空間リングベースI/O) インターフェースを備えています。（根拠: Performance and Usability）


### 利用例

- 大規模なAI学習向けのハイパフォーマンスな並列チェックポイント作成のサポート。（README明記／根拠: Diverse Workloads）

- LLM推論の最適化におけるKVCacheの保存と高速な読み書き。（README明記／根拠: 2. KVCache）

- データ分析パイプラインの出力を階層型ディレクトリ構造で整理し、多数の中間出力を効率的に管理するデータ準備。（README明記／根拠: Diverse Workloads）


### 最初に試すこと

リポジトリのサブモジュールを更新し、Dockerビルド環境を使用してソースコードをビルドする

1. git submodule update --init --recursive

2. docker build -f docker/Dockerfile.build-env -t 3fs-build-env:dev docker

3. docker run --rm -it -v "$PWD":/workspace -w /workspace 3fs-build-env:dev bash

4. cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DHF3FS_DEPENDENCY_BUILD_JOBS="8" -DHF3FS_SHUFFLE_METHOD=g++10

5. cmake --build build -j "8"


成功の目安: ビルドが正常に完了し、バイナリが生成されること




## 5. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**概要:** anarlogは、会議の内容をボットを参加させずにデバイス上の音声から直接記録し、ローカルのSQLiteデータベースに保存するオープンソースのローカルファーストAIノートパッドです。

- 言語: Rust
- 今週のスター: 3827
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 会議にボットを参加させずにデバイスの音声を直接キャプチャする（根拠: Why anarlog）

- ローカルのSQLiteデータベースとローカルファイルにノートや文字起こしを保存する（根拠: Why anarlog）

- RustとGPUIをベースにしたネイティブUIにより、効率的な動作を提供する（根拠: Anarlog 2.0: rebuilt in GPUI）


### 利用例

- オンライン会議や対面会議の内容をボットなしでプライベートに記録し、手元で管理する（README明記／根拠: Why anarlog）

- 自分のAPIキーやローカルのAIモデルを使用して、プライバシーを保ちながら会議の要約やチャットを行う（README明記／根拠: Why anarlog）

- CLIやMCPサーバー機能を利用して、AIエージェントからローカルの会議データベースにアクセスさせる（README明記／根拠: CLI and MCP）


### 最初に試すこと

macOS環境でアプリケーションをインストールする

1. brew install --cask anarlog


成功の目安: アプリケーションがインストールされ、起動できること

未確認: Mac App Store版におけるCLIおよびMCPサーバーの動作詳細／エンタープライズ版の具体的な商業ライセンスの価格と全機能


## 6. [NVIDIA/garak](https://github.com/NVIDIA/garak)

**概要:** garakは、生成AIやLLMアプリケーションの脆弱性をスキャンするためのオープンソースのコマンドラインツールです。ハルシネーション、データ漏洩、プロンプトインジェクション、脱獄などの弱点を検証する190以上のプローブを備えています。

- 言語: Python
- 今週のスター: 2811
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- ローカルモデル、モデルAPI、フレームワーク、エージェントやアプリなど多様なターゲットに対応（根拠: LLM support）

- ジェネレーター、プローブ、ディテクター、バフ、ハーネスなどのプラグイン構造を採用（根拠: How garak works）

- 標準的なpipインストールや開発版、ソースからのクローンによるセットアップをサポート（根拠: Install:）


### 利用例

- 商用モデルに対してエンコーディングベースのプロンプトインジェクションの脆弱性を検査する（README明記／根拠: Examples）

- Hugging Faceで提供されているモデルが特定の脱獄手法に対して脆弱であるかを確認する（README明記／根拠: Examples）


### 最初に試すこと

pipを利用してgarakをインストールし、動作を確認する

1. python -m pip install -U garak


成功の目安: エラーなくパッケージがインストールされ、コマンドラインツールとして利用可能になること




## 7. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

**概要:** Vibe-Tradingは、包括的な取引機能をAIエージェントに持たせるための個人向けトレーディングエージェントです。自然言語によるバックテスト、市場調査、取引の比較や分析を行うことができます。

- 言語: Python
- 今週のスター: 3586
- ライセンス: MIT
- AI分析状態: ok

### できること

- 自然言語を用いたバックテストの実行や、既存のアルファライブラリのベンチマーク比較が可能。（根拠: ⚡ Quick Example）

- 株式の比較、取引履歴の分析、ルールベースの代替案との比較が可能。（根拠: 💡 Examples）


### 利用例

- BTC-USDTの移動平均線クロスオーバーのバックテストを行い、バイ・アンド・ホールドとの比較や最大ドローダウンのレポートを作成する。（README明記／根拠: ⚡ Quick Example）

- 2つの株式（AAPLとMSFTなど）の比較を行い、リターンのギャップが大きい月を特定する。（README明記／根拠: 💡 Examples）


### 最初に試すこと

パッケージをインストールし、初期化してCLIを起動する

1. pip install vibe-trading-ai

2. vibe-trading init

3. vibe-trading


成功の目安: インタラクティブなCLIが開き、エージェントの操作ができるようになること

未確認: Webアプリ（Docker）の完全な起動手順および環境変数設定の全詳細／サポートされているすべてのLLMプロバイダーの詳細リスト


## 8. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

**概要:** Agentic Awesome Skillsは、AIコーディングエージェント向けに3,978件以上のインストール可能なスキル（SKILL.md）を提供するライブラリです。AAS Coreを通じてローカルカタログの探索やエージェント主導の選択、計画のプレビュー機能などを利用できます。

- 言語: Python
- 今週のスター: 3392
- ライセンス: MIT
- AI分析状態: ok

### できること

- プルリクエストのレビューからデータベース移行の計画まで、タスクを反復的に実行するためのSKILL.mdファイルをAIエージェントに提供します。（根拠: README冒頭）

- AAS Coreにより、ローカルカタログの探索、エージェント主導の選択、スタック検証、計画プレビューをサポートします。（根拠: Release and distribution details）

- Cursor、VS Code、Claude Code、CodexなどのリモートMCPクライアントに接続し、フルカタログへの読み取り専用アクセスを提供します。（根拠: Start here）


### 利用例

- ウェブサイトのアクセシビリティ監査に適したスキルの選定など、チャット内でのスキル検索と比較を行います。（README明記／根拠: Start here）

- AIコーディングエージェントに特定の開発作業（プルリクエストのレビュー等）を繰り返し実行させるための指示として組み込みます。（README明記／根拠: README冒頭）


### 最初に試すこと

リモートMCPクライアントを接続してカタログにアクセスする、または公式ドキュメントを参照して初期設定を行う。

1. 公式のスタートガイド（https://aaskills.tech/core/ 等）を参照する

2. Cursor、VS Code、Claude Code、CodexのいずれかにリモートMCPクライアントを接続してカタログにアクセスする


成功の目安: MCPクライアント経由でカタログにアクセスできること

未確認: 詳細なインストールコマンドやQuick Startの具体的な実行コマンドがREADMEの切り出し部分に記載されていないため未確認です。


## 9. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

**概要:** Thysrael/Horizonは、RSS、Hacker News、Reddit、Telegram、GitHubなどの多様なソースからニュースや情報を収集し、AIを活用してフィルタリング、重複排除、スコアリングを行った上で、多言語のデイリーニュースダイジェストを生成・配信するAIニュースレーダーです。

- 言語: Python
- 今週のスター: 2691
- ライセンス: MIT
- AI分析状態: ok

### できること

- RSS、Hacker News、Reddit、Telegram、X、GitHub、金融ニュースなどの多様なソースからの情報収集。（根拠: Supported Sources）

- カスタムプロフィールやスコアリング基準（0〜10点）を用いた情報の評価・フィルタリング、およびトピックの重複排除。（根拠: Why Horizon?）

- Markdownアーカイブの生成、GitHub Pagesへの公開、メール、WeChat、Webhookなどを通じた配信。（根拠: Delivery Channels）


### 利用例

- RSSやテック系フォーラムなどの散在する情報をAIで集約し、自分専用のニュースダイジェストを作成する。（README明記／根拠: Why Horizon?）

- エンジニア向けの技術深掘り記事や金融ニュースなど、内容の性質に応じた編集ルールや出力構造をプロファイルで管理する。（README明記／根拠: One Briefing, Different Ways to Read）

- 生成されたニュースのダイジェストをメールやWeChat、Webhookを通じて日常的に受け取る。（README明記／根拠: Delivery Channels）


### 最初に試すこと

リポジトリをクローンして依存関係を同期し、対話型ウィザードで設定ファイルを作成してニュースダイジェストの生成を実行する。

1. git clone https://github.com/Thysrael/Horizon.git

2. cd Horizon

3. uv sync

4. uv run horizon-wizard

5. uv run horizon [OPTIONS]


成功の目安: 設定ウィザードにより設定ファイルが作成され、コマンド実行によってダイジェストが生成されること。

未確認: 対応しているAIプロバイダーやモデルの全一覧（一部の例としてOpenAIやGeminiなどの言及はあるが、全対応モデルの網羅的な情報はREADME本体からは未確認）


## 10. [immich-app/immich](https://github.com/immich-app/immich)

**概要:** immich-app/immichは、高パフォーマンスなセルフホスト型写真および動画管理ソリューションです。モバイルアプリやウェブブラウザを通じて、写真や動画のアップロード、自動バックアップ、共有、顔認識やメタデータに基づく検索機能を提供します。

- 言語: TypeScript
- 今週のスター: 2331
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- 写真や動画のアップロード、閲覧、重複防止機能（根拠: Features）

- メタデータ、オブジェクト、顔、CLIPによる検索機能（根拠: Features）

- マルチユーザー対応と管理機能（根拠: Features）


### 利用例

- スマートフォンで撮影した写真や動画を自動でセルフホストサーバーにバックアップする（README明記／根拠: Features）

- 家族やパートナーとアルバムを共有して思い出の写真を楽しむ（README明記／根拠: Features）

- 顔認識やタグ付け機能を使って大量のライブラリから特定の写真を素早く検索する（README明記／根拠: Features）


### 最初に試すこと

デモ環境にアクセスしてアプリケーションの機能を試す

1. https://demo.immich.app にアクセスする

2. ログイン画面で指定されたメールアドレス（demo@immich.app）とパスワード（demo）を入力してログインする

3. モバイルアプリの場合はサーバーエンドポイントURLとして https://demo.immich.app を使用する


成功の目安: デモ環境にログインし、写真や動画の管理インターフェースを確認できること

未確認: 詳細なインストール手順や具体的なコマンド（Docker等の利用方法など）はREADME本体に記載されておらず、外部ドキュメントサイトへのリンクとなっているため確認できません。



## Zenn

- [ISTQB の AI 試験はいいぞ。2つの AI 系の試験に合格してみました](https://zenn.dev/bun913/articles/8445f7db219f2f) — bun913（ぶんさんとお呼びください）

- [ダークファクトリーを作るためのメンタルモデルと実装例](https://zenn.dev/ito/articles/a1631a5b666a67) — ito

- [デザイナーとエンジニアは筋トレをしなさい](https://zenn.dev/appleworld/articles/53a1b755ef810c) — りん

- [マネージャーからプレイヤーに転生した僕が、2027 年に向けて押さえておきたい Google Cloud の 4 つの技術領域](https://zenn.dev/google_cloud_jp/articles/82a7572741c218) — Yasushi Takata

- [CI/CD をコツコツ改善したら、半分の時間になった](https://zenn.dev/my_vision/articles/2026-ci-improvement) — necocoa

- [モンスト DB の Aurora 移行奮闘記](https://zenn.dev/mixi/articles/3f3206091ff47f) — kash

- [AI時代のエンジニアのキャリアを考える: 計算をやめた人間は、何をするようになったか](https://zenn.dev/deepgroove_blog/articles/89eb867105ef99) — DeepGroove山本

- [AI 時代のソフトウェアエンジニアの生き方と学び方](https://zenn.dev/knowledgework/articles/5ac6eb1e8ad4b2) — mayah

- [Claude Projectがアップデートされたので、改めて入門してみた：概要と使い方](https://zenn.dev/gemcook/articles/claude-projects-intro) — スナガク

- [なぜ「全部E2Eにする」という考えにこれほど心を躍らされているのか](https://zenn.dev/ubie_dev/articles/42b611fb439c4b) — tsuemura

- [デジタル庁デザインシステムを Claude に渡したら、色を名前で話せるようになった](https://zenn.dev/gixo/articles/ai-digital-design-system) — Kazuya Hirao

- [Go 1.28 で答えが変わる、小さな変更の詰め合わせ](https://zenn.dev/mattn/articles/162d0bfd272384) — mattn

- [社内でローカルLLMを構築して使ってみた話](https://zenn.dev/genda_jp/articles/fbf3d38427d8cc) — kenshiro

- [2026年末、AI コーディング環境の現在地](https://zenn.dev/route06/articles/ada3490bde22a4) — ザザ

- [コーディングエージェントとライブラリの進化](https://zenn.dev/sisiodos/articles/25b075a80f269f) — sisiodos

- [暗黙知をAIで言語化する](https://zenn.dev/mkj/articles/2a126f37f30b4a) — ukita

- [その処理 wasm で書く？ JS で書く？](https://zenn.dev/progate/articles/when-to-use-wasm) — Godai Hori

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [Velo by Wix入門](https://zenn.dev/niibori/books/velobywix-beginner-book-0000) — Niibori

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。