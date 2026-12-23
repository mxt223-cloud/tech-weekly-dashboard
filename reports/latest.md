# Tech Daily — 2026-12-23

生成日時: 2026-12-23T10:37:27.985798+09:00  
AI分析: 9/10件成功（gemini-3.5-flash-lite）


## 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 8028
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
- 今週のスター: 3920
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

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント的エンジニアリングやベストプラクティス、サブエージェント、コマンド、スキル、ワークフローなどの概念や実装をまとめたリポジトリです。

- 言語: HTML
- 今週のスター: 5211
- ライセンス: MIT
- AI分析状態: ok

### できること

- サブエージェント、コマンド、スキル、ワークフロー、フック、MCPサーバーなどの概念と構成ファイルを提供する。（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeにおけるサブエージェントやカスタムコマンド、スキルを実践的に学習・導入する。（README明記／根拠: 🧠 CONCEPTS）


### 最初に試すこと

リポジトリで紹介されている機能や使い方を確認する

1. READMEの「How to Use」セクションを参照する


成功の目安: How to Useセクションを確認できること

未確認: 具体的なインストール手順やQuick Startコマンドは提供されていない


## 4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、レッドチームのペネトレーションテストや攻撃チェーンの実行を自律的に行うためのオープンソースのAIエージェントです。

- 言語: Python
- 今週のスター: 7614
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- 偵察、悪用、権限昇格、ラテラルムーブメントなどの現実的な攻撃チェーンを実行する（根拠: What is Decepticon?）

- インタラクティブなシェルを永続的なtmuxセッションと自動プロンプト検出で実行し、コマンドを自動送信する（根拠: Why Decepticon?）

- Dockerソケット経由で管理プレーンから分離されたカリLinuxサンドボックス上でコマンドを実行する（根拠: Why Decepticon?）


### 利用例

- 自律的なレッドチーム演習やペネトレーションテストの自動化（README明記／根拠: What is Decepticon?）

- 複数段階の攻撃パスや脆弱性の検証（README明記／根拠: Benchmark）

- カスタムオーケストレーターやセキュリティ研究へのSDK・ライブラリとしての組み込み（README明記／根拠: Use as a library (pip)）


### 最初に試すこと

DecepticonのOSSリリースをインストールし、初期設定とコアスタックの起動を行う

1. curl -fsSL https://decepticon.red/install -o /tmp/decepticon-install.sh

2. less /tmp/decepticon-install.sh

3. bash /tmp/decepticon-install.sh

4. decepticon onboard

5. decepticon


成功の目安: Docker Composeを使用したローカルコアサービスとターミナルCLIが起動し、インタラクティブな設定や操作が可能になること。

未確認: Rustランタイムの動作の完全な安定性や正式リリース時期／デスクトップアプリおよびモバイルアプリの具体的な一般公開時期


## 5. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** 3FS (Fire-Flyer File System) は、AIの学習および推論ワークロードの課題に対処するために設計された、高性能な分散ファイルシステムです。最新のSSDとRDMAネットワークを活用し、大規模なスループットと一貫性を提供します。

- 言語: C++
- 今週のスター: 1383
- ライセンス: MIT
- AI分析状態: ok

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




## 6. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)

**概要:** rusty-teamsは、RustとGPUIをベースに開発された高速でネイティブなMicrosoft Teamsチャットクライアントです。Windows、Linux、macOSに対応しています。

- 言語: Rust
- 今週のスター: 2253
- ライセンス: MIT
- AI分析状態: ok

### できること

- チャットやチャンネル、ピン留め、フォルダ分け、オフラインでの全文検索が可能（根拠: Features）

- 1:1およびグループ通話、ミーティングへの参加、画面共有やライブキャプションなどの通話・会議機能を提供（根拠: Features）

- Outlookカレンダーを表示でき、必要に応じてGoogleカレンダーアカウントと統合可能（根拠: Features）


### 利用例

- 公式アプリの代わりにネイティブ動作するMicrosoft Teamsクライアントとしてチャットや通話を行う（README明記／根拠: Features）

- ローカルMCPサーバー機能を利用してコーディングエージェントCLIとメッセージを連携させる（README明記／根拠: Features）


### 最初に試すこと

ソースコードからアプリケーションをビルドして実行する

1. cargo run --release -p app


成功の目安: アプリケーションが正常にビルドされ起動すること

未確認: macOSのビルドにおけるIntel Macの公式サポート状況の変更有無


## 7. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された高速で現代的なWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11708
- ライセンス: AGPL-3.0
- AI分析状態: ok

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


## 8. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**概要:** google-gemini/gemini-skillsは、Gemini API、SDK、モデルインタラクションを活用するためのスキル（文脈追加のための軽量な技術）を提供するライブラリです。

- 言語: Python
- 今週のスター: 2379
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


## 9. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、図集、動画、音声、小説、ゲームなどの成人向けコンテンツを横断的に検索、閲覧、プレイ、管理できるクロスプラットフォームのクライアントアプリケーションです。

- 言語: TypeScript
- 今週のスター: 7768
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- 二次元、三次元、メディアタイプに応じた複数サイトの横断検索、およびリンクや番号での作品直達（根拠: 機能概览）

- 漫画の閲覧、動画の再生、小説の読書、オンラインでのWebゲームプレイに対応（根拠: 機能概览）

- お気に入りのグループ分け、進捗保存、更新確認、作者やキーワードのサブスクライブ機能（根拠: 機能概览）


### 利用例

- 複数の成人向けコンテンツサイトから、横断検索やランキングを利用して目的の作品を見つける（README明記／根拠: 機能概览）

- お気に入りの作品をコレクションに保存し、オフライン時に備えてダウンロードやエクスポートを行う（README明記／根拠: 機能概览）

- アプリ内の機能を使って、インストール不要のWebゲームを全屏や仮想ボタンで手軽に遊ぶ（README明記／根拠: 機能概览）


### 最初に試すこと

アプリ内でコンテンツを検索し、閲覧・保存を始める

1. 「発見」でコンテンツ分類を選択してサイトを閲覧するか、作品、タグ、リンク、番号で検索する

2. 作品を開いて閲覧または再生し、必要に応じて「コレクション」に追加やダウンロードを行う

3. ホームの「つづきを見る」や「コレクション」の「更新」から続きや新着チャプターを確認する


成功の目安: 作品の閲覧、再生、またはコレクションへの追加と更新確認ができること

未確認: 酒馆与世界书等AI相关功能的具体触发方式和详细参数／デスクトップ版やWeb版における各プラットフォーム固有のビルド手順や詳細なデプロイ方法


## 10. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**概要:** Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

- 言語: Rust
- 今週のスター: 2823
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




## Zenn

- [さようならRails](https://zenn.dev/iototaku/articles/deb065a8ddb58a) — iototaku

- [AIには「失礼に頼んだほうがいい説」「専門家だと名乗らせた方がいい説」今のClaudeで確かめてみた](https://zenn.dev/sdb_blog/articles/ai-politeness-persona) — yazaki0211

- [技術ブログを「書いてみようかな」と思うために、私が意識していること](https://zenn.dev/mossan06/articles/mossann-blog-motivate) — もっさん

- [PdMのロールを担いたいエンジニアがやるべきこと](https://zenn.dev/my_vision/articles/62811e649f3912) — sukechannnn

- [Chatworkのタイムラインを全面刷新しました - 6.5万行をノールックマージするための仕組み](https://zenn.dev/kubell/articles/af4c83ade8dc0a) — kentaro ishida

- [越境が大事っぽいけどむずい](https://zenn.dev/levtech/articles/0795f69b112afd) — kim_lvgs

- [ローカルLLMエージェントを使って、Qualcomm IQ-9075上のGemma 4 26B-A4Bを高速化した話](https://zenn.dev/fixstars/articles/qualcomm-qjrc-gemma4) — ykunimoto

- [マネージャー兼エンジニアが、Chief of Staffを置いたら並列作業が楽になった話](https://zenn.dev/moshjp/articles/95942e48e245bf) — Ryo Katsuma

- [開発パイプラインと内製コーディングエージェントの現在](https://zenn.dev/xtm_blog/articles/inhouse-coding-agent-now) — laiso

- [homelabはじめました](https://zenn.dev/hyuba7/articles/c347a4a03c4e58) — Yuba

- [Claude Code・Codex との壁打ちで業務フローを図にし、改善の打ち手を作る「業務改善くん」を作った](https://zenn.dev/emuni/articles/workflow-improvement-kun-agent-cli) — まさぴょん🐱

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw

- [止まらないプログレスバーの作り方](https://zenn.dev/litalico/articles/57dffb4d44dd40) — ぽ。

- [2026年のLLM系論文私的5選](https://zenn.dev/mkj/articles/d3a23f94d49e63) — mikio

- [プロダクトエンジニアは、どこまで仕様を決めていいのか](https://zenn.dev/moshjp/articles/588e00d307a531) — liao

- [脆弱性対応を自律的に行うSecurity Factoryを構築する](https://zenn.dev/ubie_dev/articles/38c9bbda6bac75) — Yuku Kotani

- [データエンジニアがお家データ分析基盤を構築してみた](https://zenn.dev/kyami/books/682c24e6d59b67) — kyami（キャミ）

- [Authorization: Bearer を書くのをやめて、DPoPを使おう](https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer) — yutotuy

- [AI Agent駆動型数理最適化 ― 数理最適化ライフサイクルの外部操作体系の設計と検証](https://zenn.dev/bellvine/books/4caa4ea1140334) — bellvine

- [Anthropic が発表した新言語 Rattle が気になったので覗いてみた](https://zenn.dev/suzuki_hoge/articles/2026-12-rattle-789368b8d8c061) — ほげさん


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。