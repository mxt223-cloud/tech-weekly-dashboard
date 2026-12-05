# Tech Daily — 2026-12-05

生成日時: 2026-12-05T12:00:17.650064+09:00  
AI分析: 8/10件成功（gemini-3.5-flash-lite）


## 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

**概要:** anthropic/formal-mathは、Anthropic社によって公開された、Lean 4による機械検証済みの数学的形式化プロジェクトを集めたリポジトリです。各サブディレクトリが独立したLakeプロジェクトとなっており、リーマン予想の部分的な結果や計算量理論、量子アルゴリズム、不変部分空間問題などの重要な定理が形式化されています。

- 言語: Lean
- 今週のスター: 761
- ライセンス: Apache-2.0
- AI分析状態: ok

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
- 今週のスター: 2050
- ライセンス: AGPL-3.0
- AI分析状態: ok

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


## 3. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

**概要:** A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

- 言語: Python
- 今週のスター: 9864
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



## 4. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

**概要:** AutoClipは、ポッドキャストやインタビュー、ライブ配信などの長尺動画をAIで自動的に切り抜き、字幕やカバー画像をつけてTikTok、YouTube Shorts、Reels、抖音などに投稿可能なショートクリップを作成するオープンソースのデスクトップツールおよびMCPサーバーです。

- 言語: Python
- 今週のスター: 4676
- ライセンス: MIT
- AI分析状態: ok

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




## 5. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** last30days-skillは、Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど複数のプラットフォームを横断して並行検索し、AIエージェントが情報を統合するソーシャル検索エンジン向けのエージェントスキルです。

- 言語: Python
- 今週のスター: 4550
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


## 6. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**概要:** VoltAgent/awesome-design-mdは、有名ブランドや開発者向けWebサイトから抽出された、AIエージェント向けのDESIGN.mdファイルのキュレーションコレクションです。プロジェクトのルートに配置することで、一貫性のある高品質なUIをAIエージェントに生成させることができます。

- 言語: 不明
- 今週のスター: 3289
- ライセンス: MIT
- AI分析状態: ok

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


## 7. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

**概要:** Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

- 言語: HTML
- 今週のスター: 4880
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



## 8. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

**概要:** CLI-Anythingは、あらゆるソフトウェアをAIエージェント対応のCLIに変換するためのフレームワークおよびハブです。

- 言語: Python
- 今週のスター: 4236
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- cli-anything-hubパッケージマネージャーを介したコミュニティ製CLIのブラウジング、検索、インストール、管理。（根拠: 🚀 Quick Start）


### 利用例

- 既存のCLIエコシステムを利用して、公開されている便利なCLIをインストールして実行する。（README明記／根拠: 🚀 Quick Start）


### 最初に試すこと

CLI-Hubパッケージマネージャーのインストール

1. pip install cli-anything-hub


成功の目安: cli-hubコマンドが利用可能になること

未確認: 7フェーズのハーネス生成の詳細なコマンドや手順


## 9. [obra/superpowers](https://github.com/obra/superpowers)

**概要:** Superpowersは、AIコーディングエージェント向けのエージェントスキルフレームワークおよびソフトウェア開発方法論であり、ブレインストーミングやテスト駆動開発などのスキルを自動的に組み合わせて開発プロセスをサポートします。

- 言語: Shell
- 今週のスター: 6175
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




## 10. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**概要:** Google Stitch MCPサーバーおよびAgent Skillsオープン標準に対応した、エージェントスキルとプラグインのコレクションです。デザイン作成、コード生成、ユーティリティツールなどのスキルをまとめた16のスキルが含まれています。

- 言語: TypeScript
- 今週のスター: 2963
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



## Zenn

- [コーディングエージェントのハーネスは自作せよ（このように）](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41) — 隅田 敦

- [Storybook の見た目の差分を GitHub Actions で PR ごとに確認できるようにした](https://zenn.dev/pksha/articles/de30c8af29b068) — Ryosuke Hayashi

- [YAPC::Tokyo 2026 で登壇、そして好奇心とキャリア](https://zenn.dev/koyo/articles/cb09888be48cd3) — miyamu

- [HTML-in-Canvasで作るアクセシブルなUI](https://zenn.dev/gemcook/articles/css-accessibility-tips5) — ジャック

- [GitHub Actions の cron が7時間遅れたのでCloudflare Workers から起動するようにした](https://zenn.dev/fusic/articles/36d293c5202806) — Nagano

- [全社のゼロトラストプロキシとSSL VPNをCloudflare One（Cloudflare Zero Trust）に移行した話](https://zenn.dev/mixi/articles/6ac0b875241771) — Shun

- [Pod のメモリについては requests = limits にしろって偉い人が言ってました](https://zenn.dev/ntk221/articles/7ee645d6176432) — ntk

- [マンションの屋上にStarlinkを置かせてもらった話](https://zenn.dev/oukoda/articles/d3f7bfa8771698) — おうこだ

- [この一年、データサイエンスマネージャーの私の仕事はAIで大きく変わった](https://zenn.dev/mkj/articles/deaf2850ac7e69) — Koki Nagatani

- [「使っているライブラリで脆弱性あるみたいなんだけどどうする」から始める脆弱性対応](https://zenn.dev/babyjob/articles/mackey0225-library-vulnerability-first-steps) — mackey0225

- [47年前のPCでLLM](https://zenn.dev/churadata/articles/f1d7b6de0ee52e) — mu

- [機械学習エンジニアは「エンジニア」ではないかもしれない──配属1年で変わった、技術と成果への向き合い方](https://zenn.dev/dmmdata/articles/ml-engineer-one-year-in) — 珠響そうき_えてみなる

- [RustでLaravel作んな、PHPで所有権作んぞ](https://zenn.dev/uzuraming/articles/31049cd841c436) — uzuraming

- [Antigravity で始めるエージェントスウォーム開発（後編）：12 時間ベンチマークと agy swarm playbook](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2) — kazunori279

- [Antigravity で始めるエージェントスウォーム開発（前編）：なぜスウォームなのか、/swarm で何ができるか](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1) — kazunori279

- [LLMアプリケーション評価のアンチパターン7選](https://zenn.dev/aishift/articles/7246500ac3064f) — u-hyszk

- [無料のCloudflareでMinecraftサーバーを動かす](https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202) — yadokani

- [【Claude Code パフォーマンス向上】キーワード→ファイルパスマップを配置したら、ファイル特定が約25秒→約8秒に短縮した](https://zenn.dev/happy_elements/articles/ba33693ccc1228) — ko.+

- [AIエージェント時代のE2E自動テストフレームワーク "e2e" について](https://zenn.dev/ubie_dev/articles/81194bee65de6a) — tsuemura

- [AI Slop登壇を、温かく見守ると状況が良くなるのだろうか](https://zenn.dev/watany/articles/c71f53f8c99002) — watany


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。