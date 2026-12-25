# Tech Daily — 2026-12-25

生成日時: 2026-12-25T10:37:51.147485+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 9476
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
- 今週のスター: 2094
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




## 3. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**概要:** anarlogは、ボットを会議に参加させずにデバイスの音声を取り込み、ローカルのSQLiteデータベースに保存するオープンソースのローカルファーストなAI会議用ノートパッドです。

- 言語: Rust
- 今週のスター: 3757
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 会議に通話参加用のボットを送らずに、デバイスの音声を直接キャプチャして文字起こしとノート作成を行います。（根拠: Why anarlog）

- RustとGPUIをベースにしたネイティブUIにより、軽量で高速な動作を実現しています。（根拠: Anarlog 2.0: rebuilt in GPUI）

- ローカルのCLIおよびMCPサーバーとして動作し、外部へデータを送信せずにAIエージェントから会議情報を読み込めます。（根拠: CLI and MCP）


### 利用例

- 参加者リストにボットを表示させずに、自分のデバイス音声だけでプライベートな会議の記録を取りたい場合（README明記／根拠: Why anarlog）

- 会議のノートや文字起こしデータをクラウドに保存せず、自身のローカル環境（SQLiteなど）で管理したい場合（README明記／根拠: Why anarlog）

- 独自のAPIキーやローカルサーバー（OllamaやLM Studioなど）を組み合わせてAIによる要約やチャットを利用したい場合（README明記／根拠: Why anarlog）


### 最初に試すこと

Mac環境でanarlogをHomebrewを使用してインストールする

1. brew install --cask anarlog


成功の目安: anarlogアプリケーションがインストールされ、起動できること

未確認: Enterprise機能の具体的な商用ライセンスの詳細な制限事項／Anarlog Proにおける暗号化設定の詳細な内部処理フロー


## 4. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント型エンジニアリングやベストプラクティス、サブエージェント、コマンド、スキル、ワークフローなどの設定例を提供するリポジトリです。

- 言語: HTML
- 今週のスター: 3798
- ライセンス: MIT
- AI分析状態: ok

### できること

- Subagents、Commands、Skills、Workflows、Hooks、MCP Servers、Plugins、SettingsといったClaude Codeの機能ごとのベストプラクティスや実装例を提供する。（根拠: CONCEPTS）


### 利用例

- Claude Codeを用いたエージェント型エンジニアリングのワークフローや設定の参考に利用する。（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリ内のCONCEPTSセクションを確認し、Claude Codeの設定や構成を把握する。

1. リポジトリのREADMEを開く

2. CONCEPTSセクションの表から各機能のパスやリンクを確認する


成功の目安: Claude Codeのサブエージェントやコマンドなどの設定場所を理解できること。

未確認: 具体的なインストール手順やQuick StartコマンドはREADME内に記載されていません。


## 5. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**概要:** Reverse API Engineerは、任意のウェブサイトを閲覧またはAIエージェントに操作させることで通信をキャプチャし、クリーンで型付されたAPIクライアントを生成するツールです。

- 言語: Python
- 今週のスター: 3416
- ライセンス: MIT
- AI分析状態: ok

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


## 6. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**概要:** google-gemini/gemini-skillsは、Gemini API、SDK、モデルインタラクションを活用するためのスキル（文脈追加のための軽量な技術）を提供するライブラリです。

- 言語: Python
- 今週のスター: 2406
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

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


## 7. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 2416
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


## 8. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された、高速でモダンなWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11887
- ライセンス: AGPL-3.0
- AI分析状態: ok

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


## 9. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

**概要:** Vibe-Tradingは、AIエージェントを活用して総合的なトレーディングやバックテスト、アルゴリズム取引を行うための個人用トレーディングエージェントです。

- 言語: Python
- 今週のスター: 3183
- ライセンス: MIT
- AI分析状態: ok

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


## 10. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

**概要:** Agentic Awesome Skills (AAS) は、AIコーディングエージェント向けに3,946種類以上の導入可能なスキルを提供するライブラリです。各スキルファイルを通じて、プルリクエストのレビューやデータベース移行の計画など、タスクを遂行するための再現可能な手順をエージェントに与えることができます。

- 言語: Python
- 今週のスター: 3231
- ライセンス: MIT
- AI分析状態: ok

### できること

- 3,946種類以上のAIコーディングエージェント向け導入可能スキルの提供（根拠: README冒頭）

- AAS Coreによるローカルカタログの探索、エージェント主導の選択、スタック検証、プランプレビューのサポート（根拠: About the project）

- Cursor、VS Code、Claude Code、CodexなどのリモートMCPクライアント接続によるフルカタログへの読み取り専用アクセス（根拠: Start here）


### 利用例

- ウェブサイトのアクセシビリティ監査に適したスキルの選定と活用（README明記／根拠: Start here）

- プルリクエストのレビュー業務をAIエージェントに実行させるためのスキル適用（README明記／根拠: README冒頭）

- データベース移行計画の立案作業をAIエージェントに補助させるためのスキル利用（README明記／根拠: README冒頭）


### 最初に試すこと

AAS Coreをローカルで実行またはリモートMCPクライアントに接続してカタログを利用する

1. リポジトリのリリースチェックアウトを準備する

2. Cursor、VS Code、Claude Code、CodexいずれかのリモートMCPクライアントを接続する


成功の目安: MCPクライアントやローカル環境からカタログにアクセスできるようになること

未確認: 具体的なCLIのインストールコマンドや実行コマンドの詳細な手順 (Installationセクション以降の記載が途切れているため)



## Zenn

- [チームビルディングとしての雑談のすすめ](https://zenn.dev/gonsee/articles/28b252377563f5) — gonsee

- [社内でローカルLLMを構築して使ってみた話](https://zenn.dev/genda_jp/articles/fbf3d38427d8cc) — kenshiro

- [コーディングエージェントとライブラリの進化](https://zenn.dev/sisiodos/articles/25b075a80f269f) — sisiodos

- [暗黙知をAIで言語化する](https://zenn.dev/mkj/articles/2a126f37f30b4a) — ukita

- [フロントエンドテストを速くしたいならVitestの設定を見直そう](https://zenn.dev/socialplus/articles/a06277d632f76d) — takubii

- [将棋で「双方負け」になる局面があることをLean 4で証明する](https://zenn.dev/ymg_aq/articles/dd26b9afa43de4) — ymg_aq

- [メタフレームワークと Hono](https://zenn.dev/morinokami/articles/hono-as-a-building-block-for-metaframeworks) — Shinya Fujino

- [その処理 wasm で書く？ JS で書く？](https://zenn.dev/progate/articles/when-to-use-wasm) — Godai Hori

- [Google Cloud の FDE について紹介](https://zenn.dev/google_cloud_jp/articles/ddee2b440b5eff) — Issei Nakamura

- [git worktree friendly なローカル開発環境を構築した話](https://zenn.dev/knowledgework/articles/0cca970794f91c) — aita

- [普段使っている Mac に CI 用のユーザを作り、裏で GitHub Actions の self-hosted runner を動かす](https://zenn.dev/yusuga/articles/macos-self-hosted-runner-user) — yusuga

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [型チェック・Lint・整形をRust製に替えたら、検査時間が6分から1分半になった話（tsrs・Oxlint・Oxfmt）](https://zenn.dev/zozotech/articles/015c191f0ae8b8) — さっと

- [Velo by Wix入門](https://zenn.dev/niibori/books/velobywix-beginner-book-0000) — Niibori

- [越境が大事っぽいけどむずい](https://zenn.dev/levtech/articles/0795f69b112afd) — kim_lvgs

- [マネージャー兼エンジニアが、Chief of Staffを置いたら並列作業が楽になった話](https://zenn.dev/moshjp/articles/95942e48e245bf) — Ryo Katsuma

- [Claude Code・Codex との壁打ちで業務フローを図にし、改善の打ち手を作る「業務改善くん」を作った](https://zenn.dev/emuni/articles/workflow-improvement-kun-agent-cli) — まさぴょん🐱

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw

- [脆弱性対応を自律的に行うSecurity Factoryを構築する](https://zenn.dev/ubie_dev/articles/38c9bbda6bac75) — Yuku Kotani

- [データエンジニアがお家データ分析基盤を構築してみた](https://zenn.dev/kyami/books/682c24e6d59b67) — kyami（キャミ）


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。