# Tech Daily — 2026-12-08

生成日時: 2026-12-08T16:14:30.554081+09:00  
AI分析: 9/10件成功（gemini-3.5-flash-lite）


## 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

**概要:** anthropic/formal-mathは、Anthropic社によって公開された、Lean 4による機械検証済みの数学的形式化プロジェクトを集めたリポジトリです。各サブディレクトリが独立したLakeプロジェクトとなっており、リーマン予想の部分的な結果や計算量理論、量子アルゴリズム、不変部分空間問題などの重要な定理が形式化されています。

- 言語: Lean
- 今週のスター: 1039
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


## 2. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**概要:** VoltAgent/awesome-design-mdは、有名ブランドや開発者向けWebサイトの網羅的なデザインシステムを分析したDESIGN.mdファイルのコレクションです。プロジェクトに組み込むことで、AIエージェントが視覚的に一貫性のある高品質なUIを生成できるよう支援します。

- 言語: 不明
- 今週のスター: 6680
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 有名ウェブサイトから抽出された134件以上のDESIGN.mdファイルを提供します。（根拠: README冒頭）

- AIエージェントがプロジェクトの見た目を理解し一貫性を保つためのプレーンテキストによるデザインシステム定義を提供します。（根拠: What is DESIGN.md?）

- 各サイトのDESIGN.mdに加え、カラーパレットやタイポグラフィ、ボタンなどを確認できるプレビュー用HTMLファイルを含んでいます。（根拠: What's Inside Each DESIGN.md）


### 利用例

- プロジェクトのルートディレクトリにDESIGN.mdを配置し、AIエージェントにデザインに沿ったUIの構築を指示する。（README明記／根拠: Awesome DESIGN.md）

- 特定WebサイトのDESIGN.mdをリクエストして独自のプロジェクトデザインに取り入れる。（README明記／根拠: Request a DESIGN.md）


### 最初に試すこと

プロジェクトにDESIGN.mdをコピーしてAIエージェントにUI生成を指示する

1. お好みのサイトのDESIGN.mdをプロジェクトのルートにコピーする

2. AIエージェントに「build me a page that looks like this」と伝える


成功の目安: デザイン言語に視覚的一貫性を持つ高品質なUIが生成されること

未確認: 主言語


## 3. [thesysdev/openui](https://github.com/thesysdev/openui)

**概要:** OpenUIは、モデルが生成するUIを効率的に構築するためのフルスタックかつフレームワーク非依存のGenerative UIフレームワークです。独自の軽量なストリーミング言語「OpenUI Lang」を採用しており、JSONと比較して少ないトークン数で構造化されたUIをリアルタイムにレンダリングできます。

- 言語: TypeScript
- 今週のスター: 4419
- ライセンス: MIT
- AI分析状態: ok

### できること

- OpenUI Langによる構造化されたUI生成とストリーミング対応（根拠: What is OpenUI）

- React、Vue、Svelte、Angular、SwiftUI、Jetpack Composeなど多彩なフレームワークやプラットフォームに対応（根拠: What is OpenUI）

- Slack、Microsoft Teams、Discord、Telegram、WhatsAppでのネイティブかつインタラクティブなメッセージ表示（根拠: What is OpenUI）


### 利用例

- チャットやアシスタント向けの高レスポンスなUIおよび対話フローの構築（README明記／根拠: What is OpenUI）

- SlackやMicrosoft Teamsなどのチャットプラットフォームにおける対話型ボットのメッセージ表示（README明記／根拠: What is OpenUI）

- iOS（SwiftUI）やAndroid（Jetpack Compose）などのモバイルアプリにおける生成AIベースのUIレンダリング（提案／根拠: Packages）


### 最初に試すこと

OpenUIのアプリケーションを素早く構築する

1. npx @openuidev/cli@latest create --name genui-chat-app


成功の目安: ストリーミング、組み込みUI、OpenUI Langをサポートしたアプリの雛形が作成されること

未確認: 公式暗号資産やトークンに関するプロジェクト公式の有無（READMEの重要注意事項として、公式のものは一切ない旨が記載されています）


## 4. [stablyai/orca](https://github.com/stablyai/orca)

**概要:** Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- 言語: TypeScript
- 今週のスター: 15894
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



## 5. [p-e-w/heretic](https://github.com/p-e-w/heretic)

**概要:** Hereticは、大規模言語モデルのトレーニング（再学習）を行わずに、検閲の解除や特定動作の抑制などのモデル動作の変更を行うためのツールです。

- 言語: Python
- 今週のスター: 2245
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


## 6. [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)

**概要:** CrossDeskは、デスクトップ、ブラウザ、モバイル、端末など多様な環境からアクセスできる軽量なクロスプラットフォームの遠隔操作ソフトウェアです。

- 言語: C++
- 今週のスター: 2738
- ライセンス: NOASSERTION
- AI分析状態: ok

### できること

- Windows、macOS、Linuxのデスクトップを、パソコンやブラウザ、iOS、Androidクライアントから操作可能。（根拠: Features）

- DeskHubによる複数デバイスのライブプレビュー、グループ化、一括操作、ファイル配布機能。（根拠: Features）

- ローカルMCPサービスを通じたエージェント連携による遠隔操作や監視機能。（根拠: Features）


### 利用例

- 離れた場所にあるデスクトップPCをモバイル端末やブラウザからリモートコントロールする。（README明記／根拠: Features）

- DeskHub機能を使って複数のデバイス画面を一覧表示し、同時に管理・監視する。（README明記／根拠: Features）

- LAN内の直接IP接続機能を利用して、クラウドシグナリングを使わずにデバイス同士を接続する。（README明記／根拠: Features）


### 最初に試すこと

クロスプラットフォーム対応の遠隔操作ソフトCrossDeskの利用を始めること。


成功の目安: 公式サイトまたはリリースページからクライアントをダウンロードし、接続可能な状態を確認すること。

未確認: Quick startセクションの内容が記載されていないため、具体的なビルド手順や実行コマンドは不明です。


## 7. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

**概要:** AutoClipは、ポッドキャストやインタビュー、ライブ配信などの長尺動画から、AIを活用して自動でベストモーメントを検出し、短尺動画を作成できるオープンソースのローカルファースト動画編集デスクトップツールです。字幕、カバー画像の生成、MCPサーバーによるAIエージェントとの連携などをサポートしています。

- 言語: Python
- 今週のスター: 3834
- ライセンス: MIT
- AI分析状態: ok

### できること

- 長尺動画やリンク、ライブ配信のリプレイから自動的に見どころを抽出し、短尺クリップを作成する（根拠: Overview）

- AIスタイルクローナーにより、バイラル動画のテンプレートを抽出して再利用できる（根拠: What's New in v1.6）

- OBS StudioやTwitchなどの6種類のライブ配信ソースやローカル録画に対応している（根拠: What's New in v1.6）


### 利用例

- ポッドキャストやインタビュー動画を切り抜いて、TikTok、YouTube Shorts、Reels、抖音などに投稿用のクリップを作成する（README明記／根拠: Overview）

- ゲームのライブ配信や録画からハイライト部分を検出し、短尺のゲームクリップを自動生成する（README明記／根拠: Overview）


### 最初に試すこと

デスクトップアプリをインストールしてクリップ生成を試す

1. GitHub Releasesから最新のインストーラーをダウンロードしてインストールする

2. 設定画面でクラウドプロバイダーを選択するかOllama / LM Studioを開始して接続テストを行い保存する、または組み込みのサンプルを試す

3. 動画リンクの貼り付け、ファイルのドロップ、またはLive Replayへの切り替えを行い、プラットフォームを選んでGenerateをクリックする


成功の目安: 動画の読み込みとプラットフォーム別のクリップ生成が実行できること




## 8. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**概要:** last30days-skillは、Reddit、X、YouTube、TikTok、Hacker News、Polymarketなど複数のプラットフォームを横断して並行検索し、AIエージェントが情報を統合するソーシャル検索エンジン向けのエージェントスキルです。

- 言語: Python
- 今週のスター: 3959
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


## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

**概要:** diagram-designは、AIエージェント向けのスキルであり、54種類の図表を単一の自己完結型HTML＋SVGファイルとして作成します。

- 言語: HTML
- 今週のスター: 4403
- ライセンス: MIT
- AI分析状態: ok

### できること

- 54種類の図表を作成可能（根拠: README冒頭）

- 単一の自己完結型HTML＋SVGファイルとして出力（根拠: README冒頭）


### 利用例

- アプリケーションのアーキテクチャ図（フロントエンド、バックエンド、データベース、Redisキャッシュ）の作成（README明記／根拠: README冒頭）

- インパクトと労力に基づく四象限マップの作成（README明記／根拠: README冒頭）

- 401エラー時のトークンリフレッシュを含むベアラー呼び出しのシーケンス図の作成（README明記／根拠: README冒頭）


### 最初に試すこと

diagram-designのインストールを行う

1. npx skills add cathrynlavery/diagram-design


成功の目安: エージェントスキルとしてdiagram-designが追加されること

未確認: Quickstartセクションの具体的な手順やコマンドの続きがREADME内で途切れているため詳細な実行例は不明


## 10. [jesdga95/basalt](https://github.com/jesdga95/basalt)

**概要:** Basaltは、NVIDIA Blackwell GPUやLinux、Windows環境向けに最適化されたローカル推論エンジンです。複数の大規模言語モデルをサポートし、OpenAIおよびAnthropic API互換のサーバー機能を提供します。

- 言語: C++
- 今週のスター: 1296
- ライセンス: MIT
- AI分析状態: ok

### できること

- NVIDIA Blackwell GPU（LinuxおよびWindows x64、DGX SparkなどのArm64）上で大規模言語モデルのローカル推論を実行する（根拠: README冒頭）

- OpenAIおよびAnthropic API互換のサーバー機能を提供する（根拠: README冒頭）

- PDFやテキストなどのドキュメント読み込み、および一部モデルでの動画読み込みに対応している（根拠: Models）


### 利用例

- ローカル環境でOpenAIやAnthropic API互換のサーバーを立ち上げ、大規模言語モデルを利用する（README明記／根拠: README冒頭）

- VRAMに収まりきらない混合専門家モデルの専門家部分をシステムRAMに配置して実行する（README明記／根拠: README冒頭）

- 対応する動画ファイルをチャットメッセージ内で読み込ませて処理する（README明記／根拠: Video）


### 最初に試すこと

リポジトリをクローンしてビルドし、設定ファイルを作成してローカルサーバーを起動する

1. git clone https://github.com/jesdga95/basalt && cd basalt

2. cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all

3. cmake --build build

4. pip install -r requirements.txt

5. hf download jesdga/Qwen3.8-Flash-Next-Basalt Qwen3.8-FN-NVFP4-DQ6_K.basalt --local-dir models

6. basalt_config.jsonを作成する

7. bin/basalt serve --config basalt_config.json


成功の目安: サーバーが127.0.0.1で起動し、リクエストを受け付けられる状態になること

未確認: 具体的なパフォーマンス数値やベンチマーク結果／APIの詳細なエンドポイント仕様



## Zenn

- [ABEJA-CC-JAより新しい2026年9月の日本語データセットを公開。品質・カテゴリータグ付き](https://zenn.dev/yukito_lmlab/articles/cc-ja-tagged-2026-39) — 日本語言語モデル開発ノート

- [SOC2レポート取得にまつわるあれこれ](https://zenn.dev/eugenek9969/articles/829a7441120ab6) — eugene.k

- [僕の考える最強の競馬AI](https://zenn.dev/ageonsen/articles/15417dfc88eaa5) — pegion_HOLE

- [Laravel RustでHello Worldを表示するまでに詰まった4つのこと](https://zenn.dev/ait/articles/laravel-rust-hello-world-pitfalls) — aito

- [個人開発したOSSが、知らないうちにOpenAIの研究論文で使われていた話](https://zenn.dev/harumikun/articles/9b0af8c027cc2d) — ハルミ

- [ハーネスエンジニアリングの定義を知っておこう](https://zenn.dev/finatext/articles/a6d0bed1c06f90) — 隅田 敦

- [Cloudflare Gateway + Workers：欲しい機能を「自分で書ける」セキュア Web ゲートウェイ（SWG）](https://zenn.dev/oymk/articles/689cb2a60f2a92) — KeioCF

- [TanStack Oracles を導入して、仕様を法則で守るテストを始めました](https://zenn.dev/dress_code/articles/113cf87a4b76e6) — ぷーじ

- [FlutterからReact Nativeへ。物流アプリのリプレイスを完走した話](https://zenn.dev/hacobu/articles/a2db5330cde63e) — mau

- [「コミュニティに間借りしている」ことを忘れない。カンファレンス協賛で大切にしていること](https://zenn.dev/wn_engineering/articles/6209a82321294f) — えび

- [もっと暇になろう。そして実験をしよう。](https://zenn.dev/gennei/articles/c930a338308701) — げんえい

- [ミドルレンジGPUで動くローカルLLMは、1年でどこまで賢くなったか](https://zenn.dev/dalab/articles/574b7fd4c42313) — akagawa

- [GoのドメインモデルをRustに変換してLeanで形式検証してみました](https://zenn.dev/polysoft/articles/7ae6a5f8386fcc) — poly_soft

- [Google Cloud で作るソフトウェアファクトリー #1：エージェントの実行基盤構築編](https://zenn.dev/google_cloud_jp/articles/software-factory-gke-01) — テザー

- [「パッチが出てから守る」では遅い。AI時代のセキュリティ設計を考える](https://zenn.dev/nttdata_tech/articles/4df5c4e7577f64) — 越川 祐@NTTDATA

- [履歴学習を実現するニューラルかな漢字変換モデル「nagamochi-v1」](https://zenn.dev/azookey/articles/1f566c7167b6e4) — Miwa

- [仕様書を、AI が読める形にした：取得・整形・振り分けの設計](https://zenn.dev/mediba/articles/8ac621d40b67da) — cb400sp2

- [PRレビューのダブルミートプロキシ問題](https://zenn.dev/karamage/articles/9448158b5e898f) — karamage

- [コーディングエージェントのハーネスは自作せよ（このように）](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41) — 隅田 敦

- [RustでLaravel作んな、PHPで所有権作んぞ](https://zenn.dev/uzuraming/articles/31049cd841c436) — uzuraming


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。