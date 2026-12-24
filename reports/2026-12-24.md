# Tech Daily — 2026-12-24

生成日時: 2026-12-24T10:44:16.620620+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 9219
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


## 2. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 3459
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

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント的エンジニアリングやベストプラクティス、サブエージェント、コマンド、スキル、ワークフロー、MCPサーバーなどの概念や実装例を提供するリポジトリです。

- 言語: HTML
- 今週のスター: 4733
- ライセンス: MIT
- AI分析状態: ok

### できること

- サブエージェント、コマンド、スキル、ワークフロー、フック、MCPサーバーなどの概念や設定例を提供する。（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeを用いたエージェント的エンジニアリングのベストプラクティスや設定方法を学ぶ。（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリの構成やドキュメントを確認する

1. READMEのCONCEPTSセクションを確認する


成功の目安: 各機能のパスや関連ドキュメントのリンクを把握できる

未確認: 具体的なインストール手順やQuick Startのコマンド


## 4. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** 3FS (Fire-Flyer File System) は、AIの学習および推論ワークロードの課題に対処するために設計された、高性能な分散ファイルシステムです。最新のSSDとRDMAネットワークを活用し、大規模なスループットと一貫性を提供します。

- 言語: C++
- 今週のスター: 1847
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

**概要:** anarlogは、ボットを会議に参加させずにデバイスの音声を取り込み、ローカルのSQLiteデータベースに保存するオープンソースのローカルファーストなAI会議用ノートパッドです。

- 言語: Rust
- 今週のスター: 3416
- ライセンス: MIT
- AI分析状態: ok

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


## 6. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**概要:** google-gemini/gemini-skillsは、Gemini API、SDK、モデルインタラクションを活用するためのスキル（文脈追加のための軽量な技術）を提供するライブラリです。

- 言語: Python
- 今週のスター: 2498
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


## 7. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、レッドチーム向けの自律型ハッキングエージェントであり、実際の攻撃者のように偵察、悪用、権限昇格、横展開、C2などの現実的な攻撃チェーンを実行します。

- 言語: Python
- 今週のスター: 5794
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- 偵察から悪用、権限昇格、横展開、C2に至るまでの現実的な攻撃チェーンを実行する（根拠: What is Decepticon?）

- 永続的なtmuxセッションと自動プロンプト検知によりインタラクティブなコマンド実行を行う（根拠: Why Decepticon?）

- 管理プレーンから分離された専用の運用ネットワーク上でKali Linuxサンドボックスを稼働させる（根拠: Why Decepticon?）


### 利用例

- オペレーターが承認したターゲットとルール（RoE）に基づいて、自律的な侵入テストやレッドチーム演習を実施する（README明記／根拠: What is Decepticon?）

- カスタムオーケストレーターや研究インテグレーションのためにPythonのクライアントSDKとして組み込む（README明記／根拠: Use as a library (pip)）


### 最初に試すこと

OSS版のリリースをインストールし、Docker ComposeでローカルサービスとターミナルCLIを起動する

1. curl -fsSL https://decepticon.red/install -o /tmp/decepticon-install.sh

2. less /tmp/decepticon-install.sh

3. bash /tmp/decepticon-install.sh

4. decepticon onboard

5. decepticon


成功の目安: コアスタックが起動し、インタラクティブなターミナルCLIに接続できること




## 8. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された高速で現代的なWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11651
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- プロセスの一覧表示、検索、ソート、優先度やCPUコアの調整、リソースリークの可能性があるプログラムの表示機能（根拠: 特性）

- CPUのコア別周波数、温度、消費電力、ネットワーク速度、メモリ、ディスク、GPUのパフォーマンス詳細表示機能（根拠: 特性）

- ファイルやフォルダをドラッグしてそれを占有しているプロセスをリストアップするファイル占有確認機能（根拠: 特性）


### 利用例

- システムの動作が重いときに、リソースを大量に消費しているプロセスやリソースリークのあるプログラムを素早く特定して停止する（README明記／根拠: 特性）

- ファイルが別プロセスにロックされて削除できない場合に、原因となっているプロセスを特定して対処する（README明記／根拠: 特性）

- 過去のパフォーマンス履歴のタイムラインから、特定の時刻に忙しかったプロセスを後から振り返る（README明記／根拠: 特性）


### 最初に試すこと

リポジトリのソースコードから開発モードでArgusを起動する

1. リポジトリのルートディレクトリでPowerShellを開く

2. .\start.bat を実行する


成功の目安: 開発モードでアプリケーションが起動し、Rustやリソースファイルの変更時に自動コンパイルと再起動が行われること

未確認: 実際のビルドおよび実行時に依存する外部ハードウェアセンサーの詳細な動作状況


## 9. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**概要:** Reverse API Engineerは、任意のウェブサイトを閲覧またはAIエージェントに操作させることでトラフィックをHARファイルとしてキャプチャし、使用されているエンドポイントのクリーンで型付きのAPIクライアントを自動生成するツールです。

- 言語: Python
- 今週のスター: 2748
- ライセンス: MIT
- AI分析状態: ok

### できること

- ウェブサイトのネットワークトラフィックをHARファイルとしてキャプチャする（根拠: How it works）

- Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShellなど複数の言語でAPIクライアントを生成する（根拠: How it works）

- マニュアル操作、AIエージェントによる自動キャプチャ、過去のキャプチャからの再生成モードを備える（根拠: Quick start）


### 利用例

- 求人情報の検索ページなどのウェブサイトから、型付きのAPIクライアントを自動生成する（README明記／根拠: Use it from your coding agent）

- Airbnbなどの検索操作の記録から、価格や評価を含むデータを取得するPythonクライアントを生成する（README明記／根拠: RAE Desktop preview）

- ローカルのOllamaを使ったモデルと組み合わせ、機密データを隠蔽した状態で安全にAPIクライアントを生成する（提案／根拠: Isolated runs）


### 最初に試すこと

コマンドラインから対話形式でAPIクライアントの生成を試す

1. reverse-api-engineer

2. fetch all apple jobs from their careers page


成功の目安: ブラウザが起動し、操作後にAPIクライアントのスクリプトが出力されること

未確認: サポートされていないプラットフォーム（Intel macOSや32ビットWindows）における暗号化依存関係の動作詳細


## 10. [commaai/openpilot](https://github.com/commaai/openpilot)

**概要:** openpilotはロボット工学向けのオペレーティングシステムであり、325台以上の対応車種でドライバー支援システムをアップグレードします。

- 言語: Python
- 今週のスター: 1937
- ライセンス: MIT
- AI分析状態: ok

### できること

- 325台以上の対応車種において、ドライバー支援システムをアップグレードする機能（根拠: README冒頭）

- 道路側のカメラ、CAN、GPS、IMU、磁力計、熱センサー、クラッシュ、OSログを記録する機能（根拠: User Data and comma Account）


### 利用例

- 対応車種に組み込んでドライバー支援システムを利用する（README明記／根拠: Using openpilot in a car）

- 対応デバイスを通じてカスタムソフトウェアのURLを入力し、オープンソースの動作環境を構築する（README明記／根拠: Using openpilot in a car）


### 最初に試すこと

クイックスタート用のコマンドを実行して初期設定を行う

1. bash <(curl -fsSL openpilot.comma.ai) を実行する


成功の目安: インストール用スクリプトが正常に実行されること

未確認: 対応車種の具体的な車種リストの詳細／対応ハードウェアごとの詳細なセットアップ手順



## Zenn

- [フロントエンドテストを速くしたいならVitestの設定を見直そう](https://zenn.dev/socialplus/articles/a06277d632f76d) — takubii

- [将棋で「双方負け」になる局面があることをLean 4で証明する](https://zenn.dev/ymg_aq/articles/dd26b9afa43de4) — ymg_aq

- [メタフレームワークと Hono](https://zenn.dev/morinokami/articles/hono-as-a-building-block-for-metaframeworks) — Shinya Fujino

- [その処理 wasm で書く？ JS で書く？](https://zenn.dev/progate/articles/when-to-use-wasm) — Godai Hori

- [Google Cloud の FDE について紹介](https://zenn.dev/google_cloud_jp/articles/ddee2b440b5eff) — Issei Nakamura

- [git worktree friendly なローカル開発環境を構築した話](https://zenn.dev/knowledgework/articles/0cca970794f91c) — aita

- [普段使っている Mac に CI 用のユーザを作り、裏で GitHub Actions の self-hosted runner を動かす](https://zenn.dev/yusuga/articles/macos-self-hosted-runner-user) — yusuga

- [セキュリティの一次調査を AWS Ops Agent で自動化させた話](https://zenn.dev/mixi/articles/90f6da7f10c25c) — Nagattyo

- [データアナリストがAIを使って分析している所感（2026年12月バージョン）](https://zenn.dev/dmmdata/articles/6d5f2751d78780) — hanata

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [AIには「失礼に頼んだほうがいい説」「専門家だと名乗らせた方がいい説」今のClaudeで確かめてみた](https://zenn.dev/sdb_blog/articles/ai-politeness-persona) — yazaki0211

- [型チェック・Lint・整形をRust製に替えたら、検査時間が6分から1分半になった話（tsrs・Oxlint・Oxfmt）](https://zenn.dev/zozotech/articles/015c191f0ae8b8) — さっと

- [Velo by Wix入門](https://zenn.dev/niibori/books/velobywix-beginner-book-0000) — Niibori

- [越境が大事っぽいけどむずい](https://zenn.dev/levtech/articles/0795f69b112afd) — kim_lvgs

- [マネージャー兼エンジニアが、Chief of Staffを置いたら並列作業が楽になった話](https://zenn.dev/moshjp/articles/95942e48e245bf) — Ryo Katsuma

- [開発パイプラインと内製コーディングエージェントの現在](https://zenn.dev/xtm_blog/articles/inhouse-coding-agent-now) — laiso

- [Claude Code・Codex との壁打ちで業務フローを図にし、改善の打ち手を作る「業務改善くん」を作った](https://zenn.dev/emuni/articles/workflow-improvement-kun-agent-cli) — まさぴょん🐱

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw

- [脆弱性対応を自律的に行うSecurity Factoryを構築する](https://zenn.dev/ubie_dev/articles/38c9bbda6bac75) — Yuku Kotani

- [データエンジニアがお家データ分析基盤を構築してみた](https://zenn.dev/kyami/books/682c24e6d59b67) — kyami（キャミ）


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。