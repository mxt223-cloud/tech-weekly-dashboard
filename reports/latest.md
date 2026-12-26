# Tech Daily — 2026-12-26

生成日時: 2026-12-26T10:31:12.256163+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 9306
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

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


## 2. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** 3FS (Fire-Flyer File System) は、AIの学習および推論ワークロードの課題に対処するために設計された、高性能な分散ファイルシステムです。最新のSSDとRDMAネットワークを活用し、大規模なスループットと一貫性を提供します。

- 言語: C++
- 今週のスター: 2137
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




## 3. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**概要:** Reverse API Engineerは、任意のウェブサイトを閲覧またはAIエージェントに操作させることで通信をキャプチャし、クリーンで型付されたAPIクライアントを生成するツールです。

- 言語: Python
- 今週のスター: 4978
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- ウェブサイトのネットワークトラフィックをHARファイルにキャプチャする（根拠: How it works）

- Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShellなどの多様な言語で動作するAPIクライアントを生成する（根拠: How it works）

- エージェントモード、マニュアルモード、エンジニアモードの間で切り替えが可能（根拠: Quick start）


### 利用例

- 求人ページなどの検索機能から型付きAPIクライアントを生成する（README明記／根拠: Use it from your coding agent）

- Airbnbの検索結果から価格や評価を含むデータを取得するPythonクライアントを生成する（README明記／根拠: RAE Desktop preview）

- 複数のサイトを一括処理して求人情報などのリストデータを効率的に取得する（README明記／根拠: CLI）


### 最初に試すこと

インタラクティブセッションを起動してウェブサイトからAPIクライアントを生成する

1. reverse-api-engineer


成功の目安: ブラウザが開き、操作後にクライアントスクリプトやREADMEが生成される

未確認: 対応モデルの動作詳細や一部の高度な設定における完全な挙動


## 4. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**概要:** anarlogは、会議の内容をボットを参加させずにデバイス上の音声から直接記録し、ローカルのSQLiteデータベースに保存するオープンソースのローカルファーストAIノートパッドです。

- 言語: Rust
- 今週のスター: 4169
- ライセンス: MIT
- AI分析状態: ok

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


## 5. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント型エンジニアリングのためのベストプラクティスや設定例、サブエージェント、コマンド、スキル、ワークフローなどをまとめたリポジトリです。

- 言語: HTML
- 今週のスター: 2788
- ライセンス: MIT
- AI分析状態: ok

### できること

- サブエージェント、コマンド、スキル、ワークフロー、フック、MCPサーバー、プラグインなどのClaude Code向け設定や概念を提供する。（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeを用いたエージェント型エンジニアリングのベストプラクティスや構成例を確認する。（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリの内容を確認し、利用方法のセクションを参照する。

1. How to Useセクションを確認する


成功の目安: How to Useセクションへアクセスできること

未確認: 具体的なインストールコマンドや実行コマンドがREADMEの切り取り部分に記載されていないため未確認です。


## 6. [NVIDIA/garak](https://github.com/NVIDIA/garak)

**概要:** garakは、生成AIやLLMアプリケーションの脆弱性をスキャンするためのオープンソースのコマンドラインツールです。ハルシネーション、データ漏洩、プロンプトインジェクション、脱獄などの弱点を検証する190以上のプローブを備えています。

- 言語: Python
- 今週のスター: 2675
- ライセンス: Apache-2.0
- AI分析状態: ok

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

**概要:** Vibe-Tradingは、AIエージェントを活用して総合的なトレーディングやバックテスト、アルゴリズム取引を行うための個人用トレーディングエージェントです。

- 言語: Python
- 今週のスター: 3482
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 自然言語によるバックテストの実行と買い持ちとの比較レポート作成（根拠: ⚡ Quick Example）

- ターミナルを通じたインタラクティブなCLI操作とモデルプロバイダーの設定（根拠: 🚀 Quick Start）

- 株式の比較や取引履歴の分析、投資委員会の実行などのサンプル機能（根拠: 💡 Examples）


### 利用例

- BTC-USDTの移動平均クロスオーバーのバックテストを実施し、最大ドローダウンを報告する（README明記／根拠: ⚡ Quick Example）

- AAPLとMSFTの株価パフォーマンスを比較し、リターンのギャップが大きい月を特定する（README明記／根拠: 💡 Examples）

- エクスポートした取引履歴を分析して自身のトレードをレビューする（README明記／根拠: 💡 Examples）


### 最初に試すこと

パッケージをインストールし、初期設定を行ってインタラクティブCLIを開くこと

1. pip install vibe-trading-ai

2. vibe-trading init

3. vibe-trading


成功の目安: インタラクティブCLIが起動し、エージェントを利用できる状態になること

未確認: Dockerを使ったWebアプリ起動の完全な手順（README内で途切れているため）


## 8. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

**概要:** Agentic Awesome Skills (AAS) は、AIコーディングエージェント向けに3,967件以上の再利用可能なスキルを提供するライブラリです。AAS Coreにより、ローカルカタログの探索、エージェントによる選択、プランのプレビュー機能などが追加されます。

- 言語: Python
- 今週のスター: 3351
- ライセンス: MIT
- AI分析状態: ok

### できること

- プルリクエストのレビューやデータベース移行の計画など、AIエージェントに反復可能なタスク実行方法を提供するSKILL.mdファイル群（根拠: README冒頭）

- ローカルカタログの探索、エージェントによる選択、スタック検証、プランプレビューを行うAAS Core機能の提供（根拠: Release and distribution details）

- Cursor、VS Code、Claude Code、CodexなどのリモートMCPクライアントとの接続による、カタログへの読み取り専用アクセス（根拠: Start here）


### 利用例

- Webサイトのアクセシビリティ監査に適したスキルの選定（README明記／根拠: Start here）

- AIコーディングエージェントを使用したプルリクエストのレビュー効率化（提案／根拠: README冒頭）


### 最初に試すこと

AAS Coreのローカル実行またはカタログの参照を確認する

1. 公式のカタログサイト（https://aaskills.tech/core/）にアクセスしてトピック別にカタログを閲覧する

2. リポジトリ内のCATALOG.mdからインデックスを確認する

3. docs/users/getting-started.mdを参照してリリースチェックアウトの準備を行う


成功の目安: カタログの参照方法やローカル実行の準備手順を確認できること

未確認: 具体的なインストールや実行のための完全なコマンドライン手順（Installationセクション以降が記述されていないため）


## 9. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された、高速でモダンなWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11506
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- プロセス、性能、履歴、ファイル占有などを効率的に確認・管理できる。（根拠: ✨ 特性）

- システム起動時に自動適用されるルールの設定や、接続とポートの確認ができる。（根拠: ✨ 特性）

- AIアクセス機能により、MCPを通じてプロセスやパフォーマンス情報をクエリできる。（根拠: ✨ 特性）


### 利用例

- ファイルやフォルダをウィンドウにドラッグして、それを占有しているプロセスを特定する。（README明記／根拠: ✨ 特性）

- 過去のリソース使用状況の履歴から、特定の時刻に最も負荷をかけていたプロセスを振り返る。（README明記／根拠: ✨ 特性）

- CPUの温度や功耗、ディスクの健康状態（SMART）などのハードウェア詳細を監視する。（README明記／根拠: ✨ 特性）


### 最初に試すこと

ソースコードから開発モードでアプリケーションを起動する

1. PowerShellを開く

2. .\start.bat を実行する


成功の目安: 開発モードでビルドが実行され、アプリケーションが起動すること

未確認: AIアクセス機能の詳細な設定手順や対応している具体的なAIクライアント／リリース版の具体的なインストール手順


## 10. [immich-app/immich](https://github.com/immich-app/immich)

**概要:** immich-app/immichは、高パフォーマンスなセルフホスト型写真および動画管理ソリューションです。モバイルアプリやウェブブラウザを通じて、写真や動画のアップロード、自動バックアップ、共有、顔認識やメタデータに基づく検索機能を提供します。

- 言語: TypeScript
- 今週のスター: 2295
- ライセンス: AGPL-3.0
- AI分析状態: ok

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

- [CI/CD をコツコツ改善したら、半分の時間になった](https://zenn.dev/my_vision/articles/2026-ci-improvement) — necocoa

- [モンスト DB の Aurora 移行奮闘記](https://zenn.dev/mixi/articles/3f3206091ff47f) — kash

- [AI時代のエンジニアのキャリアを考える: 計算をやめた人間は、何をするようになったか](https://zenn.dev/deepgroove_blog/articles/89eb867105ef99) — DeepGroove山本

- [なぜ「全部E2Eにする」という考えにこれほど心を躍らされているのか](https://zenn.dev/ubie_dev/articles/42b611fb439c4b) — tsuemura

- [デジタル庁デザインシステムを Claude に渡したら、色を名前で話せるようになった](https://zenn.dev/gixo/articles/ai-digital-design-system) — Kazuya Hirao

- [AIで実装が速くなるほど、確認が詰まる ── AI前提の開発環境にTiDBを選んだ理由](https://zenn.dev/aircloset/articles/4456f7ea0a979e) — 辻 亮佑

- [Go 1.28 で答えが変わる、小さな変更の詰め合わせ](https://zenn.dev/mattn/articles/162d0bfd272384) — mattn

- [育児を手助けする AI エージェントを作成してみた](https://zenn.dev/yutakon/articles/2cf328e57dd785) — Yuta Kondo

- [チームビルディングとしての雑談のすすめ](https://zenn.dev/gonsee/articles/28b252377563f5) — gonsee

- [社内でローカルLLMを構築して使ってみた話](https://zenn.dev/genda_jp/articles/fbf3d38427d8cc) — kenshiro

- [2026年末、AI コーディング環境の現在地](https://zenn.dev/route06/articles/ada3490bde22a4) — ザザ

- [コーディングエージェントとライブラリの進化](https://zenn.dev/sisiodos/articles/25b075a80f269f) — sisiodos

- [AI駆動開発でエンジニアは仕様・実装・テストを垂直統合する：品質とスピードを両立させる開発体制](https://zenn.dev/sompojapan_dx/articles/c09a4b996cc856) — yasuo.anahara

- [暗黙知をAIで言語化する](https://zenn.dev/mkj/articles/2a126f37f30b4a) — ukita

- [フロントエンドテストを速くしたいならVitestの設定を見直そう](https://zenn.dev/socialplus/articles/a06277d632f76d) — takubii

- [その処理 wasm で書く？ JS で書く？](https://zenn.dev/progate/articles/when-to-use-wasm) — Godai Hori

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [Velo by Wix入門](https://zenn.dev/niibori/books/velobywix-beginner-book-0000) — Niibori

- [マネージャー兼エンジニアが、Chief of Staffを置いたら並列作業が楽になった話](https://zenn.dev/moshjp/articles/95942e48e245bf) — Ryo Katsuma

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。