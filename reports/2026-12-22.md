# Tech Daily — 2026-12-22

生成日時: 2026-12-22T11:50:16.428153+09:00  
AI分析: 9/10件成功（gemini-3.5-flash-lite）


## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、偵察、悪用、権限昇格、横展開などの現実的な攻撃チェーンを自律的に実行するように設計された、レッドチーム向けの自律型ハッキングエージェントです。

- 言語: Python
- 今週のスター: 8514
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- 16の専門エージェントがキルチェーンのフェーズごとに分かれて、ターゲットに対する自律的な攻撃目標の達成を試みます。（根拠: Agents）

- Kali Linuxのサンドボックス環境および専用の独立したネットワーク内で、すべてのコマンドを隔離して実行します。（根拠: Why Decepticon?）

- 複数の商用LLMプロバイダーやサブスクリプション認証に対応し、階層的なフォールバックチェーンを構築できます。（根拠: Models & Providers）


### 利用例

- セキュリティ評価やペネトレーションテストにおいて、実際の攻撃者のようなキルチェーンのシミュレーションと攻撃パスの追跡を行うこと。（README明記／根拠: What is Decepticon?）

- カスタムオーケストレーターや研究用インテグレーションのクライアントSDKとして、エージェント機能やツールを組み込むこと。（README明記／根拠: Use as a library (pip)）


### 最初に試すこと

OSSのリリース版をインストールし、対話型セットアップを経てターミナルCLIを起動する。

1. curl -fsSL https://decepticon.red/install | bash

2. decepticon onboard

3. decepticon


成功の目安: ローカルのコアサービスとDocker Composeのスタックが起動し、ターミナルCLIの画面が表示されること。

未確認: Rustランタイムおよび量子エージェントランタイムへの完全移行の具体的なリリース時期／デスクトップアプリおよびモバイルアプリの正式なリリーススケジュール


## 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**概要:** Cineticは、コーディングエージェント向けのモーションデザインおよびローンチムービー制作スキル（Cinetic v3）です。スクリプトの作成、アートワークのアニメーション、音楽の編集、エクスポートの確認などをエージェントに指示して実行できます。

- 言語: TypeScript
- 今週のスター: 6203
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


## 3. [openai/plugins](https://github.com/openai/plugins)

**概要:** openai/pluginsリポジトリは、Codexプラグインの厳選されたサンプル集を提供するプロジェクトです。各プラグインはmanifestや関連ファイルを同梱しています。

- 言語: JavaScript
- 今週のスター: 3891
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


## 4. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**概要:** claude-code-best-practiceは、Claude Codeを活用したエージェント開発やワークフロー構築のためのベストプラクティス、サブエージェント、コマンド、スキル、MCPサーバーなどの設定や実装例を提供するリポジトリです。

- 言語: HTML
- 今週のスター: 4857
- ライセンス: MIT
- AI分析状態: ok

### できること

- Subagents、Commands、Skills、Workflows、Hooks、MCP Servers、Plugins、SettingsといったClaude Codeの機能や構成要素のベストプラクティスと実装例を提供しています。（根拠: 🧠 CONCEPTS）


### 利用例

- Claude Codeを用いたエージェント的エンジニアリングやワークフローの構築に活用する。（README明記／根拠: README冒頭）


### 最初に試すこと

リポジトリで提供されているCONCEPTSや構成を確認する

1. READMEのCONCEPTSセクションを確認し、各機能の設定や実装先を把握する


成功の目安: サブエージェント、コマンド、スキルなどの配置場所や関連ドキュメントを確認できること

未確認: 具体的なインストール手順やQuick StartコマンドはREADMEに記載されていません。


## 5. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

**概要:** Hentai-Parkは、画像、動画、音声、小説、ゲームなどの成人向けコンテンツをまとめて検索、閲覧、管理できるクロスプラットフォームのクライアントアプリです。

- 言語: TypeScript
- 今週のスター: 9060
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- 二次元、三次元、メディア別の多站検索や、リンク・番号による作品の直達に対応しています。（根拠: 機能概览）

- 漫画の閲覧、動画の再生、小説の朗読、オンラインでのウェブゲームプレイが可能です。（根拠: 機能概览）

- お気に入りのグループ分け、閲覧履歴の保持、新着チャプターの確認、作者やチャンネルのサブスクリプションが可能です。（根拠: 機能概览）


### 利用例

- 複数の成人向けコンテンツサイトの作品をまとめて検索し、お気に入りや追更管理を行いたい場合。（README明記／根拠: 機能概览）

- お気に入りの漫画や動画、音声などのコンテンツをオフラインで楽しみたい場合。（README明記／根拠: 機能概览）

- アプリロックや無痕閲覧、カバーのぼかしなどのプライバシー保護機能を活用したい場合。（README明記／根拠: 機能概览）


### 最初に試すこと

アプリを起動して作品を検索し、閲覧・お気に入り登録を行う

1. 「発見」タブを選択し、コンテンツカテゴリを選ぶか、作品名、タグ、リンク、番号で検索する。

2. 作品を開いて閲覧または再生する。

3. 作品を「お気に入り」に追加する。


成功の目安: 作品の検索および閲覧、お気に入りへの追加ができること。

未確認: Android以外のプラットフォーム（iOS、Windows、Linux、Webなど）の正式な安定性や全機能の完全な動作状況


## 6. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**概要:** Argusは、RustとGPUI Kitをベースに構築された高速で現代的なWindows向けのタスクマネージャーです。

- 言語: Rust
- 今週のスター: 11237
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- プロセス、パフォーマンス、履歴回溯、ファイル占用、接続とポートなどを詳細に監視および管理できます。（根拠: ✨ 特性）

- AIクライアントからのMCPを通じた読み取り専用クエリをサポートしています（デフォルトではオフ）。（根拠: ✨ 特性）

- システムタスクマネージャーの置き換えとして機能し、Ctrl+Shift+Escに応答します。（根拠: ✨ 特性）


### 利用例

- Windowsの重いプロセスやリソース消費を高速に特定し、優先度の変更や終了を行う。（README明記／根拠: ✨ 特性）

- ファイルやフォルダをウィンドウにドラッグして、それを占有しているプロセスを調べる。（README明記／根拠: ✨ 特性）

- 過去の特定の時間帯におけるリソース使用状況や最も忙しかったプロセスを履歴から遡って確認する。（README明記／根拠: ✨ 特性）


### 最初に試すこと

ソースコードから開発モードでアプリケーションを起動する

1. リポジトリのルートディレクトリでPowerShellを開く

2. .\start.bat を実行する


成功の目安: 開発モードでArgusがビルドされ、自動的に起動すること




## 7. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**概要:** google-gemini/gemini-skillsは、Gemini API、SDK、モデルインタラクションを活用するためのスキル（文脈追加のための軽量な技術）を提供するライブラリです。

- 言語: Python
- 今週のスター: 2247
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


## 8. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**概要:** A high-performance distributed file system designed to address the challenges of AI training and inference workloads.

- 言語: C++
- 今週のスター: 830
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



## 9. [mattpocock/skills](https://github.com/mattpocock/skills)

**概要:** mattpocock/skills は、AIコーディングエージェント（Claude Code、Codex、GitHub Copilot、Gemini CLIなど）向けの、小さく適応しやすく構成可能なエンジニアリングスキル集です。開発の誤解を防ぐための詳細なヒアリングや、共有言語の構築、テスト駆動開発（TDD）、コードベースの設計改善などを支援します。

- 言語: Shell
- 今週のスター: 7815
- ライセンス: MIT
- AI分析状態: ok

### できること

- Claude Code、Codex、GitHub Copilot、Gemini CLIなどの様々なエージェント環境へインストールし、プロジェクトにスキルファイルを追加できる（根拠: Installation (30-second setup)）

- 詳細な質問やヒアリングを通じてAIとユーザーの認識のズレを解消するスキルを提供する（根拠: #1: The Agent Didn't Do What I Want）

- テスト駆動開発（TDD）やバグ診断、コードベースのアーキテクチャ改善などのエンジニアリング手法を実行する（根拠: Reference）


### 利用例

- 開発作業を始める前にAIから詳細な質問（グリーリング）を受け、作りたいものや仕様の認識を一致させる（README明記／根拠: #1: The Agent Didn't Do What I Want）

- プロジェクト固有の用語集や共有言語を作成し、エージェントが使用するコンテキストや専門用語の精度を高める（README明記／根拠: #2: The Agent Is Way Too Verbose）

- レッド・グリーン・リファクタリングのループを取り入れたテスト駆動開発によって、品質の高いコードを維持する（README明記／根拠: #3: The Code Doesn't Work）


### 最初に試すこと

リポジトリにスキルをインストールし、初期セットアップコマンドを実行する

1. 利用するエージェントに合わせてインストールコマンドを実行する（例: npx skills@latest add mattpocock/skills）

2. エージェント内で /setup-matt-pocock-skills コマンドをリポジトリごとに1回実行する


成功の目安: セットアップコマンドにより課題トラッカーの種類やラベル、ドキュメントの保存先などの初期設定が行われること




## 10. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Magnitudeは、GPU、RAM、SSDにモデルを分散させることで、通常のMacやPC上で強力なオープンモデルを実行できるようにするオープンソースの推論エンジンです。

- 言語: Rust
- 今週のスター: 4335
- ライセンス: Apache-2.0
- AI分析状態: ok

### できること

- モデルをGPU、RAM、SSDに分散して配置し、GPUの容量を超えるサイズの大規模モデルを実行できる（根拠: README冒頭）

- Apple Silicon、NVIDIA、AMD、IntelのGPU、またはCPUのみの環境で動作する（根拠: README冒頭）

- Pi、OpenCode、Hermes、Codexなどの既存のAIエージェントに接続できる（根拠: README冒頭）


### 利用例

- 手持ちの一般的なPCやMac環境で、VRAM容量を超える大規模なオープンモデルをローカル実行する（README明記／根拠: README冒頭）

- ワンクリックやCLIを使用して、既存のAIエージェントとローカルの推論エンジンを連携させる（README明記／根拠: README冒頭）


### 最初に試すこと

CLIインストーラーを使用してMagnitudeをインストールする

1. curl -fsSL https://magnitude.dev/install.sh | sh

2. irm https://magnitude.dev/install.ps1 | iex


成功の目安: MagnitudeのCLIがシステムにインストールされ、サーバーセットアップの準備が整うこと

未確認: 具体的な対応モデルの完全なリストや、詳細なベンチマークの数値／Dockerコンテナの具体的なインストール手順



## Zenn

- [SPA のリフレッシュトークンを HttpOnly Cookie に置く構成の作り方と DBSC](https://zenn.dev/yumemi_inc/articles/refresh-token-in-httponly-cookie) — mpyw

- [本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop) — mpyw

- [止まらないプログレスバーの作り方](https://zenn.dev/litalico/articles/57dffb4d44dd40) — ぽ。

- [WebブラウザでNostrのタイムラインを高速に読み込むための工夫](https://zenn.dev/lkjsxc/articles/7fe7ebbf80f2f2) — lkjsxc

- [Lean の vcgen で手続き的プログラムを検証する -- Boyer-Moore の多数決アルゴリズム --](https://zenn.dev/rikitoro/articles/2b9c75102b4ca9) — rikitoro

- [2026年のLLM系論文私的5選](https://zenn.dev/mkj/articles/d3a23f94d49e63) — mikio

- [現役ゲームプログラマーが見て「おっ」となるポートフォリオ、ならないポートフォリオ](https://zenn.dev/tanukiring/articles/80e320929ca19a) — たぬきりん堂

- [プロダクトエンジニアは、どこまで仕様を決めていいのか](https://zenn.dev/moshjp/articles/588e00d307a531) — liao

- [脆弱性対応を自律的に行うSecurity Factoryを構築する](https://zenn.dev/ubie_dev/articles/38c9bbda6bac75) — Yuku Kotani

- [パレート最適化で「通勤しやすく、家賃が安く、買い物や移動に困らない」理想の居住駅を探してみた](https://zenn.dev/dalab/articles/bbe19ede6ee404) — Haruka Hayakawa

- [Authorization: Bearer を書くのをやめて、DPoPを使おう](https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer) — yutotuy

- [Anthropic が発表した新言語 Rattle が気になったので覗いてみた](https://zenn.dev/suzuki_hoge/articles/2026-12-rattle-789368b8d8c061) — ほげさん

- [RTX 3060 12GB で Sync-Strata を実測：Qwen4 が4倍速の約100トークン/秒, 125B も約40](https://zenn.dev/bpf/articles/c226ce9dea6851) — BpF_BitespotFactory_バイツポットファクトリー

- [複数プロジェクトを並行で回すときに意識していたこと](https://zenn.dev/edash_tech_blog/articles/5f6726b16ffd0c) — imue

- [デジタル庁「AI駆動開発実践ガイドブック」（DS-930）を整理する](https://zenn.dev/gekal/articles/digital-agency-ai-driven-development-guidebook) — gekal

- [VPNをプロトコルレベルで理解する](https://zenn.dev/gorugoo/articles/fe963211a08f90) — GoRuGoo

- [エンジニアのLean入門ガイド ─ AIが書いたコードの正しさを、どうやって確かめる？](https://zenn.dev/karamage/books/bd6fad78f81c42) — karamage

- [Claude Code Projectsにすべての作業を移して、ターミナルでClaude Codeを起動しなくなった](https://zenn.dev/atamaplus/articles/04f7cca0ef37b0) — yutake27

- [AI駆動開発の認知負荷を下げるために自分がやっている工夫](https://zenn.dev/choimake/articles/ai-dev-cognitive-load-tips) — choimake

- [ECS Fargate の踏み台に移行した話](https://zenn.dev/levtech/articles/99358abbdbb87f) — Gardener


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。