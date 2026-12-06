# Tech Daily — 2026-12-06

生成日時: 2026-12-06T11:37:26.338304+09:00  
AI分析: 10/10件成功（gemini-3.5-flash-lite）


## 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

**概要:** anthropic/formal-mathは、Anthropic社によって公開された、Lean 4による機械検証済みの数学的形式化プロジェクトを集めたリポジトリです。各サブディレクトリが独立したLakeプロジェクトとなっており、リーマン予想の部分的な結果や計算量理論、量子アルゴリズム、不変部分空間問題などの重要な定理が形式化されています。

- 言語: Lean
- 今週のスター: 864
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- 各サブディレクトリが独立したLakeプロジェクトとして構成され、独自のツールチェーンピンやビルド手順を持つ（根拠: README冒頭）

- Palomarの提出テンプレートに沿った構成を持ち、プロジェクトごとにChallenge.leanやSolution.leanなどを配置できる（根拠: README冒頭）

- 各プロジェクトのツールチェーンピンでlake buildを実行し、信頼されたステートメントファイル外にsorryがないことを確認できる（根拠: CI）


### 利用例

- リーマンのゼータ関数の零点や計算量理論、格子暗号、不変部分空間問題に関する機械検証済みの数学的定理の確認（README明記／根拠: README冒頭）

- Palomarレジストリ向けに独自の研究や数学的証明の形式化プロジェクトを追加する（README明記／根拠: CI）


### 最初に試すこと

各サブディレクトリのプロジェクトをビルドして検証する

1. 対象のサブディレクトリに移動する（例: cd zeta23）

2. サブディレクトリの中からビルドを実行する


成功の目安: lake buildが成功し、comparator-check.shを実行した際に問題なく検証が完了すること

未確認: リポジトリ内の各プロジェクトをローカル環境でビルドする際の具体的なコマンドラインの記述がREADMEの本文中に直接書かれていない（各サブディレクトリ内でビルドを行う旨のみ記載）


## 2. [p-e-w/heretic](https://github.com/p-e-w/heretic)

**概要:** Hereticは、大規模言語モデルのトレーニング（再学習）を行わずに、検閲の解除や特定動作の抑制などのモデル動作の変更を行うためのツールです。

- 言語: Python
- 今週のスター: 2158
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- トレーニング不要で言語モデルの動作を変更する機能（検閲の削除、スロップや追従性の抑制など）（根拠: README冒頭）

- ビット演算や量子化（bitsandbytesによる4-bit量子化）を用いてVRAM要件を軽減する機能（根拠: Modify any LLM that you can run on your hardware）

- モデルの再現性情報を管理し、マニフェストファイルを使用して自動的にモデルを再構築する機能（根拠: Reproducibility and the Heretic Grimoire）


### 利用例

- 言語モデルから拒否応答の抑制や検閲の解除を行う（README明記／根拠: Modify any LLM that you can run on your hardware）

- スコアラープラグインや設定ファイルを利用してモデルの挙動をカスタマイズする（README明記／根拠: Controlling what Heretic does using scorer plugins）

- 処理済みモデルの再現情報を作成・共有し、他の環境で同じモデルを迅速に復元する（README明記／根拠: Reproducibility and the Heretic Grimoire）


### 最初に試すこと

Python環境でHereticをインストールし、サンプルモデルの処理を実行する

1. pip install -U heretic-llm

2. heretic Qwen/Qwen3-4B-Instruct-2507


成功の目安: モデルの処理が開始され、エラーなく実行されること

未確認: サポートされるすべてのモデルアーキテクチャの詳細なリスト／独自のカスタムプラグインを作成する際の詳細なAPI仕様


## 3. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**概要:** VoltAgent/awesome-design-mdは、有名ブランドや開発者向けWebサイトから抽出された、AIエージェント向けのDESIGN.mdファイルのキュレーションコレクションです。プロジェクトのルートに配置することで、一貫性のある高品質なUIをAIエージェントに生成させることができます。

- 言語: 不明
- 今週のスター: 4625
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 有名企業の実際のWebサイトから抽出されたデザインシステムファイル（DESIGN.md）を提供する（根拠: Collection）

- AIコーディングエージェントが視覚的に一貫したUIを生成するためのデザインパターン、トークン、ルールを含んでいる（根拠: Awesome DESIGN.md）

- 特定のWebサイトに対するDESIGN.mdの作成リクエストを受け付けている（根拠: Request a DESIGN.md）


### 利用例

- プロジェクトにDESIGN.mdを配置し、AIエージェントに指示してデザイン言語に一致したページを生成する（README明記／根拠: Awesome DESIGN.md）

- プレビュー用HTMLファイルを使用してカラーパレットやタイポグラフィ、コンポーネントのカタログを確認する（README明記／根拠: What's Inside Each DESIGN.md）


### 最初に試すこと

プロジェクトにDESIGN.mdを追加してAIエージェントに利用させる

1. お好みのサイトのDESIGN.mdをプロジェクトのルートディレクトリにコピーする

2. AIエージェントにDESIGN.mdを使用するよう伝える


成功の目安: AIエージェントがDESIGN.mdを読み込み、デザインに一致したUIの構築を開始できること

未確認: 正確な主言語（プログラミング言語）／自動取得スクリプトやCLIツールなどのプログラムの存在有無


## 4. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** last30days-skillは、Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど複数のプラットフォームを横断して並行検索し、AIエージェントが情報を統合するソーシャル検索エンジン向けのエージェントスキルです。

- 言語: Python
- 今週のスター: 4425
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど15以上のソースやプラットフォームを横断して並行検索を行う。（根拠: README冒頭）

- 検索結果を評価やエンゲージメントに基づいてスコア化し、AIエージェントが1つのブリーフに統合する。（根拠: README冒頭）

- 初回実行時にセットアップウィザードが起動し、追加のソースを利用可能にする。（根拠: README冒頭）


### 利用例

- 商談の前に企業の最近の動向や真実の情報を把握する。（README明記／根拠: Why this exists）

- 会議の前に人物の最近のツイートやポッドキャストのトランスクリプトを読む。（README明記／根拠: Why this exists）

- 何かを構築する前に、人々が実際に直面している問題を知る。（README明記／根拠: Why this exists）


### 最初に試すこと

Claude Codeを使用してスキルを追加する

1. /plugin marketplace add mvanhorn/last30days-skill

2. /plugin install last30days


成功の目安: Claude Code上でプラグインが追加され、利用可能になること

未確認: READMEの途中で文章が途切れており、インストールセクション以降の詳細な全機能やコマンドの網羅的なリストは確認できない。


## 5. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

**概要:** AutoClipは、ポッドキャストやインタビュー、ライブ配信などの長尺動画をAIで自動的に切り抜き、字幕やカバー画像をつけてTikTok、YouTube Shorts、Reels、抖音などに投稿可能なショートクリップを作成するオープンソースのデスクトップツールおよびMCPサーバーです。

- 言語: Python
- 今週のスター: 4478
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- リンク、ローカル動画、ライブ配信の録画や配信ソースから最高の瞬間を自動で検出し、短尺クリップを作成する（根拠: Overview）

- 動画内の話者を追跡し、字幕の焼き込みやカバー画像の生成、各種プラットフォーム向けのエクスポートを行う（根拠: Overview）

- バイラルクリップのスタイルを抽出して再利用できるAIスタイルクローナーや、OBS Studioなど6種類のライブ配信ソースに対応（根拠: What's New in v1.6）


### 利用例

- ポッドキャストやインタビュー動画から見どころを切り出してTikTokやYouTube Shorts向けのショート動画を作成する（README明記／根拠: Overview）

- ゲーム実況や配信のリプレイをOBSやTwitchから取り込み、自動でハイライト部分を切り出す（README明記／根拠: What's New in v1.6）

- 長時間の講義やセミナー動画を要約し、SNS向けの短い解説クリップとして再利用する（提案／根拠: Overview）


### 最初に試すこと

デスクトップアプリまたはCLIを使用してクリップの作成を試す

1. Releasesから最新のインストーラーをダウンロードしてデスクトップアプリをインストールするか、ターミナルで `uvx autoclip-mcp` を実行する

2. 設定画面でAPIキーを設定するか、組み込みのサンプルを使用して動画リンクの貼り付けやファイル選択を行う

3. 配信プラットフォームを選択してクリップの生成を実行する


成功の目安: 動画からショートクリップが生成され、字幕や公開用のデータが確認できること




## 6. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

**概要:** diagram-designは、AIエージェント向けのスキルであり、54種類の図表を単一の自己完結型HTML+SVGファイルとしてブランドカラーやフォントに合わせて作成できます。

- 言語: HTML
- 今週のスター: 4816
- ライセンス: MIT
- AI分析状態: ok

### できること

- 54種類の図表を自己完結型のHTML+SVGファイルとして出力する（根拠: README冒頭）

- 指定したウェブサイトのデザインからパレットやフォントを抽出し、ブランドに合わせた図表を作成する（根拠: README冒頭）


### 利用例

- アプリのフロントエンド、バックエンド、データベース、Redisキャッシュを含むアーキテクチャ図を作成する（README明記／根拠: README冒頭）

- 影響度と工数を軸にしたQ2プロジェクトの象限図を作成する（README明記／根拠: README冒頭）

- 401エラー時のトークンリフレッシュを含むBearer認証のシーケンス図を作成する（README明記／根拠: README冒頭）


### 最初に試すこと

diagram-designスキルをインストールして使い始める

1. npx skills add cathrynlavery/diagram-design を実行する


成功の目安: スキルが正常にインストールされること

未確認: Quickstartセクションのコードブロック以降の詳細な手順や例／Claude Desktop用のZIPビルドスクリプト以降の具体的な手順


## 7. [stablyai/orca](https://github.com/stablyai/orca)

**概要:** Orcaは、独自のサブスクリプションやCLIエージェントを活用して、デスクトップ、モバイル、リモート環境でボットのフリートを動かせるエージェントIDEです。

- 言語: TypeScript
- 今週のスター: 14537
- ライセンス: MIT
- AI分析状態: ok

### できること

- SlackやLinear、GitHubからボットにバグ修正などを依頼し、テスト済みのプルリクエストを確認可能（根拠: Features）

- チャットUIと生CLIの間で、コンテキストを失わずに会話を移行可能（根拠: Features）

- 複数のエージェントを並行して安全に動作させられるパラレルワークツリー機能（根拠: Features）


### 利用例

- SlackなどのチャットツールからAIボットにバグ修正を依頼し、テスト済みプルリクエストを作成する（README明記／根拠: Features）

- 外出先からモバイルアプリを使ってエージェントの状況を監視し、チャットで指示を出す（README明記／根拠: Features）

- 大規模なタスクを1つのエージェントに渡し、タスクを分割してワーカーエージェントに並行実行させる（README明記／根拠: Features）


### 最初に試すこと

macOSでHomebrewを使用してOrcaをインストールする

1. brew install --cask stablyai/orca/orca


成功の目安: Orcaがデスクトップ環境にインストールされること

未確認: CONTRIBUTING.mdに記載されているソースコードからのビルド手順や詳細な開発環境構築方法


## 8. [obra/superpowers](https://github.com/obra/superpowers)

**概要:** Superpowersは、AIコーディングエージェント向けのエージェントスキルフレームワークおよびソフトウェア開発方法論であり、ブレインストーミングやテスト駆動開発などのスキルを自動的に組み合わせて開発プロセスをサポートします。

- 言語: Shell
- 今週のスター: 5922
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- コードを書く前に意図や仕様を引き出すブレインストーミング機能（根拠: The Basic Workflow）

- 仕様に基づいた詳細な実装計画の作成機能（根拠: The Basic Workflow）

- テスト駆動開発（TDD）の強制とサブエージェントによる開発進行（根拠: The Basic Workflow）


### 利用例

- コーディングエージェントに自動で要件定義や設計を行わせる（README明記／根拠: How it works）

- AIエージェントにテスト駆動開発を実施させて品質を保つ（README明記／根拠: The Basic Workflow）

- 複数タスクをサブエージェントに自律的に処理させる（README明記／根拠: How it works）


### 最初に試すこと

Antigravity環境にSuperpowersプラグインをインストールする

1. agy plugin install https://github.com/obra/superpowers


成功の目安: プラグインがインストールされ、using-superpowersスキルによって会話の最初でスキルが読み込まれること




## 9. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**概要:** Google Stitch MCPサーバーおよびAgent Skillsオープン標準に対応した、エージェントスキルとプラグインのコレクションです。デザイン作成、コード生成、ユーティリティツールなどのスキルをまとめた16のスキルが含まれています。

- 言語: TypeScript
- 今週のスター: 2930
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- Stitch上で画面の生成、編集、バリエーション作成を行うデザインワークフロー機能（根拠: Design (stitch-design)）

- Stitchの画面をReactやReact Nativeなどのコンポーネントに変換するビルド機能（根拠: Build (stitch-build)）

- プロンプトの改善やデザインシステム用のDESIGN.mdファイルを生成するユーティリティ機能（根拠: Utilities (stitch-utilities)）


### 利用例

- フロントエンドのコードをHTML抽出やデザインシステム適用を経てStitchのデザインに変換する（README明記／根拠: Design (stitch-design)）

- StitchのデザインからRemotionを使用してウォークスルー動画を生成する（README明記／根拠: Build (stitch-build)）

- あいまいなUIアイデアをUI/UXキーワードを含む洗練されたプロンプトに変換する（README明記／根拠: Utilities (stitch-utilities)）


### 最初に試すこと

コーディングエージェントを使用してStitch Design Skillsをインストールする

1. Stitch MCPサーバー（https://stitch.googleapis.com/mcp）とAPIキーを設定する

2. 対応するコーディングエージェントにクイックスタート用のプロンプトを貼り付けてインストールを実行する


成功の目安: エージェントによりStitch Design Skillsがインストールされ、Stitch MCPサーバーの設定が確認できること

未確認: リポジトリ内のTopics情報／各スキルの詳細な内部スクリプトの動作内容


## 10. [yc-software/qm](https://github.com/yc-software/qm)

**概要:** QMは、SlackやWebでチーム向けに提供されるマルチプレイヤー型のエージェントハーネスです。組織の独自クラウド上で実行され、モデルやキーを自由に選択できます。

- 言語: TypeScript
- 今週のスター: 530
- ライセンス: MIT
- AI分析状態: ok

### できること

- 個人および共有のスコープ管理（Slackチャンネルやプロジェクトでの共同作業、個人ごとの分離されたワークスペース）（根拠: Features）

- SlackとWebアプリ間での同一アイデンティティと設定の共有（根拠: Features）

- バックグラウンド作業（定期実行のCrons、監視、インバウンドWebhookが不在時も稼働）（根拠: Features）


### 利用例

- 社内のノート、メール、ドキュメント、データベース、Webを横断して同時に検索する（README明記／根拠: What you can do with it）

- 既存のリポジトリで作業する（テストの実行、PRの作成、CIの監視、システムログの確認）（README明記／根拠: What you can do with it）

- 共有チャンネルでプロジェクトを追跡し、進捗の更新やフォローアップを投稿する（README明記／根拠: What you can do with it）


### 最初に試すこと

組織向けにデプロイメントリポジトリを初期化する

1. npm exec --yes --package=@yc-software/qm@latest -- qm init . --org <slug> --target <aws|render|fly>

2. npm install


成功の目安: デプロイメント用ファイルが初期化され、必要なパッケージがインストールされること

未確認: 具体的なAIモデルのデフォルト設定の詳細／個別のインフラ環境（AWS、Fly等）における詳細な追加設定手順



## Zenn

- [Functional Vertical Slice Architecture というフロントエンドアーキテクチャのすすめ](https://zenn.dev/imaimai17468/articles/c786a7991bc272) — いまいまい

- [Skill / MCP と計測でたわむれる](https://zenn.dev/google_cloud_jp/articles/8a7c677525092b) — RyuSA

- [自分で作ったものをやめた話](https://zenn.dev/genda_jp/articles/35b17f3aa32b76) — kenshiro

- [Claude Code のサブスクリプションで e2e を動かす](https://zenn.dev/ubie_dev/articles/ec5badae9082af) — tsuemura

- [脆弱性判断AI Agentのおかげで安眠できる](https://zenn.dev/wwwave/articles/9ceb0469e24c1e) — どらやき

- [コーディングエージェントのハーネスは自作せよ（このように）](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41) — 隅田 敦

- [今、Storybookのコードレビューでやっていること](https://zenn.dev/skiyaki_dev/articles/a24dc6513b735e) — イイノテン

- [Storybook の見た目の差分を GitHub Actions で PR ごとに確認できるようにした](https://zenn.dev/pksha/articles/de30c8af29b068) — Ryosuke Hayashi

- [GitHub Actions の cron が7時間遅れたのでCloudflare Workers から起動するようにした](https://zenn.dev/fusic/articles/36d293c5202806) — Nagano

- [フロントエンドリプレイスのつまずきから考える、AI時代のテスト設計](https://zenn.dev/hacobell_dev/articles/frontend-replace-ai-test-design) — isosea

- [この一年、データサイエンスマネージャーの私の仕事はAIで大きく変わった](https://zenn.dev/mkj/articles/deaf2850ac7e69) — Koki Nagatani

- [47年前のPCでLLM](https://zenn.dev/churadata/articles/f1d7b6de0ee52e) — mu

- [機械学習エンジニアは「エンジニア」ではないかもしれない──配属1年で変わった、技術と成果への向き合い方](https://zenn.dev/dmmdata/articles/ml-engineer-one-year-in) — 珠響そうき_えてみなる

- [RustでLaravel作んな、PHPで所有権作んぞ](https://zenn.dev/uzuraming/articles/31049cd841c436) — uzuraming

- [Antigravity で始めるエージェントスウォーム開発（前編）：なぜスウォームなのか、/swarm で何ができるか](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1) — kazunori279

- [LLMアプリケーション評価のアンチパターン7選](https://zenn.dev/aishift/articles/7246500ac3064f) — u-hyszk

- [無料のCloudflareでMinecraftサーバーを動かす](https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202) — yadokani

- [Orca Botsが便利すぎたので色々作ってみた](https://zenn.dev/contrea/articles/8f46067b3071da) — てるてる

- [AIエージェント時代のE2E自動テストフレームワーク "e2e" について](https://zenn.dev/ubie_dev/articles/81194bee65de6a) — tsuemura

- [AI Slop登壇を、温かく見守ると状況が良くなるのだろうか](https://zenn.dev/watany/articles/c71f53f8c99002) — watany


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。