# Tech Daily — 2026-12-28

生成日時: 2026-12-28T10:31:32.509797+09:00  
AI分析: 9/10件成功（gemini-3.5-flash-lite）


## 1. [google/GNM](https://github.com/google/GNM)

**概要:** GNMは、高精度な3Dパラメトリック人体モデルおよび認識スタックを提供するオープンエコシステムです。NumPy、JAX、PyTorch、TensorFlowなどの複数フレームワークをサポートし、顔や全身のモデル形状構築や単眼画像からの3Dメッシュ推論・最適化を行えます。

- 言語: Python
- 今週のスター: 6797
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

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


## 2. [openhackai/OpenHack](https://github.com/openhackai/OpenHack)

**概要:** OpenHackは、コードベースのセキュリティスキャンやWebアプリのペネトレーションテストを実行できるローカルAIセキュリティスキャナーです。

- 言語: TypeScript
- 今週のスター: 3707
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- ソースコードをマッピングし、AIを用いた集中的なレビューや証拠の検証を行って脆弱性候補を発見する（根拠: README冒頭）

- Dockerサンドボックスを使用して承認された稼働中のWebアプリのペネトレーションテストを実行する（根拠: README冒頭）

- ブラウザダッシュボードまたはターミナルから結果や発見事項を確認・管理できる（根拠: README冒頭）


### 利用例

- ローカル環境でコードベースのセキュリティ脆弱性をスキャンする（README明記／根拠: README冒頭）

- 稼働中のWebアプリケーションに対するペネトレーションテストを行い、エクスプロイトを検証する（README明記／根拠: Pentests）


### 最初に試すこと

OpenHackを起動し、ブラウザダッシュボードを開いてスキャンを開始する

1. openhack


成功の目安: ブラウザダッシュボードが http://127.0.0.1:6969 で開き、プロバイダーの接続やプロジェクトの選択画面が表示されること

未確認: ネイティブWindowsダウンロードの具体的な公開時期／ホストされるメールボックス機能の正式リリース時期


## 3. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cinetic Studioは、コーディングエージェント向けのモーションデザイン用スキルです。ローンチフィルムや機能デモ、解説動画などのスクリプト作成、アニメーション、音声の編集、エクスポートの確認をエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 8024
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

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


## 4. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

**概要:** Horizonは、RSS、Hacker News、Reddit、Telegram、X、GitHubなどの多様なソースからニュースや情報を収集し、AIを活用してフィルタリングや重複排除を行った上で、多言語のデイリー要約を生成・配信するツールです。

- 言語: Python
- 今週のスター: 4365
- ライセンス: MIT
- AI分析状態: ok

### できること

- RSS、Hacker News、Reddit、Telegram、Twitter / X、Bluesky、GitHub、OpenBB、GDELT、Google Newsなどの多様なソースから情報を収集する機能（根拠: Supported Sources）

- プロファイルに基づいたスコアリング、閾値フィルタリング、重複排除、クォータ管理による情報の選別を行う機能（根拠: How It Works）

- Markdownアーカイブ、GitHub Pages、メール、WeChat、Webhook（Feishu、DingTalk、Slack、Discordなど）を介した配信機能（根拠: Delivery Channels）


### 利用例

- 最新の技術ニュースやエンジニア向けの詳細記事を独自の評価基準とプロファイルで自動的に要約・整理する（README明記／根拠: One Briefing, Different Ways to Read）

- 金融ニュースやAI制作者向けの情報、フライトシミュレーションに関する最新動向を分野ごとにまとめて把握する（README明記／根拠: One Briefing, Different Ways to Read）

- 日常的に確認している複数のフィードやSNS上の情報を一箇所に集約し、重要なトピックだけを効率的に受け取る（README明記／根拠: Why Horizon?）


### 最初に試すこと

リポジトリをクローンして依存関係を同期し、インタラクティブウィザードまたはCLIを通じて設定と実行の最小手順を確認すること

1. git clone https://github.com/Thysrael/Horizon.git

2. cd Horizon

3. uv sync

4. uv run horizon-wizard

5. uv run horizon [OPTIONS]


成功の目安: 設定ウィザードが正常に完了し、horizonコマンドによってデイリー要約の生成処理が実行されること

未確認: 特定の環境における外部APIキーの有効性やAIモデルの具体的な応答内容／Docker環境での追加エクスの動作詳細


## 5. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** 3FS (Fire-Flyer File System) は、AIの学習および推論ワークロードの課題に対処するために設計された、高性能な分散ファイルシステムです。最新のSSDとRDMAネットワークを活用し、大規模なスループットと一貫性を提供します。

- 言語: C++
- 今週のスター: 2004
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




## 6. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**概要:** APIのないウェブサイトをリバースエンジニアリングして型付きAPIクライアントを生成するツールです。Claude Code、Codex、Cursor、OpenCode、Copilotなどのエージェントと連携して動作します。

- 言語: Python
- 今週のスター: 7331
- ライセンス: MIT
- AI分析状態: ok

### できること

- ウェブサイトのページ背後にあるリクエストを読み取り、APIクライアントを生成して動作確認を行う（根拠: README冒頭）

- 認識された認証情報をデフォルトでモデルから隠す（根拠: README冒頭）

- 保存されたレコーディングや会話を削除する purge コマンドを提供する（根拠: README冒頭）


### 利用例

- APIが提供されていないウェブサイトから型付きのAPIクライアントを作成する（README明記／根拠: README冒頭）

- Claude CodeなどのAIエージェントと組み合わせてブラウジングやAPI解析を行う（README明記／根拠: README冒頭）


### 最初に試すこと

ツールをインストールして実行する

1. uv tool install reverse-api-engineer

2. reverse-api-engineer


成功の目安: ツールがローカル環境で起動する

未確認: 詳細な設定ファイルや具体的なオプションの挙動／生成されるAPIクライアントの対応言語の種類


## 7. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**概要:** anarlogは、会議の内容をボットを参加させずにデバイス上の音声から直接記録し、ローカルのSQLiteデータベースに保存するオープンソースのローカルファーストAIノートパッドです。

- 言語: Rust
- 今週のスター: 3474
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


## 8. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

**概要:** Agentic Awesome Skills (AAS) は、Claude Code、Codex、Cursor、Gemini CLI などのAIコーディングエージェント向けに、4,009件以上の再利用可能なスキルを提供するライブラリです。各 SKILL.md ファイルにより、プルリクエストのレビューからデータベース移行の計画まで、エージェントがタスクを反復的に処理できるよう支援します。

- 言語: Python
- 今週のスター: 2930
- ライセンス: MIT
- AI分析状態: ok

### できること

- 4,009件以上のインストール可能なAIエージェント向けスキル（SKILL.md）を提供（根拠: README冒頭）

- ローカルカタログの探索、エージェントによる選択、スタック検証、プランプレビュー機能を提供する AAS Core を搭載（根拠: README冒頭）

- Cursor、VS Code、Claude Code、CodexへのリモートMCPクライアント接続をサポート（根拠: Start here）


### 利用例

- プルリクエストのレビューやデータベース移行の計画などをAIエージェントに実行させる（README明記／根拠: README冒頭）

- Webサイトのアクセシビリティ監査など、特定の目的に最適なスキルをチャットやカタログから探して活用する（README明記／根拠: Start here）

- リリースのチェックアウトを準備してローカル環境で AAS Core を実行する（README明記／根拠: About the project）


### 最初に試すこと

リリースのチェックアウトを準備してローカルで AAS Core を動かす準備をする

1. 公式ドキュメント（docs/users/getting-started.md#prepare-the-github-release-checkout）に沿ってリリースチェックアウトを準備する

2. 必要に応じて AAS Core をローカル環境で実行する


成功の目安: AAS Core をローカル環境で実行し、ローカルカタログの探索やプランプレビューなどの機能を利用できる状態になること

未確認: Installation セクション以降の具体的なインストールコマンドやコード例の詳細


## 9. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

**概要:** "Vibe-Trading: Your Personal Trading Agent"

- 言語: Python
- 今週のスター: 3217
- ライセンス: MIT
- AI分析状態: api_error

### できること

- READMEから確認できませんでした。


### 利用例

- READMEから確認できませんでした。


### 最初に試すこと

未確認


成功の目安: 未確認

未確認: Gemini API HTTP 503: {
  "error": {
    "code": 503,
    "message": "This model is currently experiencing high demand. Spikes in demand are usually temporary. Please try again later.",
    "status": "UNAVAILABLE"
  }
}



## 10. [mlflow/mlflow](https://github.com/mlflow/mlflow)

**概要:** MLflowは、エージェント、LLM、機械学習モデル向けのオープンソースAIエンジニアリングプラットフォームであり、本番品質のAIアプリケーションのデバッグ、評価、監視、最適化を支援します。

- 言語: Python
- 今週のスター: 1320
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- OpenTelemetryに基づいた完全なトレースのキャプチャや、プロダクション品質、コスト、安全性の監視を提供するオブザーバビリティ機能（根拠: LLMs & Agents）

- 50種類以上の組み込みメトリクスやLLMジャッジを使用した系統的な評価、品質メトリクスの追跡機能（根拠: LLMs & Agents）

- OpenAI互換のインターフェースを通じてリクエストのルーティングやレート制限の管理、コスト制御を行うAI Gateway機能（根拠: LLMs & Agents）


### 利用例

- LLMアプリケーションやAIエージェントの挙動を深く洞察するために完全なトレースをキャプチャし、プロダクション品質やコスト、安全性を監視する（README明記／根拠: LLMs & Agents）

- 本番稼働前に品質の低下を防ぐため、体系的な評価を実行して時間の経過に伴う品質メトリクスを追跡する（README明記／根拠: LLMs & Agents）

- AI Gatewayを使用して複数プロバイダへのリクエストを統合管理し、コストやモデルへのアクセスを制御する（README明記／根拠: LLMs & Agents）


### 最初に試すこと

MLflowサーバーの起動とOpenAIの自動ログ記録によるトレーシングの開始

1. uvx mlflow server

2. Pythonスクリプト内でimport mlflowとmlflow.openai.autolog()を実行する


成功の目安: http://localhost:5000のMLflow UIでトレースやメトリクスを確認できること

未確認: ローカル以外のクラウド環境における詳細なインフラ構築手順の具体的な設定ファイルやパラメータ



## Zenn

- [パスキーだから安全だとは思うなよ](https://zenn.dev/ncdc/articles/ba2ef5c7d6edbf) — いばらき

- [ping はもう setuid されていないし、raw socket も使ってない](https://zenn.dev/kariya_mitsuru/articles/7c3e9a51d0b264) — かりやみつる

- [RTX4090で日本語LLMはフルスクラッチできるのか](https://zenn.dev/kiakiraki/articles/4f2592ebe1c6bc) — あきらき

- [投資界隈の「逆神」を数理モデルで考えてみた](https://zenn.dev/ageonsen/articles/d1a97a62989d29) — pegion_HOLE

- [さよならローカルCLI、Claude Projectsへようこそ](https://zenn.dev/karamage/articles/0ef44d8437e7b7) — karamage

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

- [2026年末、AI コーディング環境の現在地](https://zenn.dev/route06/articles/ada3490bde22a4) — ザザ

- [暗黙知をAIで言語化する](https://zenn.dev/mkj/articles/2a126f37f30b4a) — ukita

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。