# Tech Daily — 2026-12-16

生成日時: 2026-12-16T18:34:56.867301+09:00  
AI分析: 7/10件成功（gemini-3.5-flash-lite）


## 1. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**概要:** Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

- 言語: JavaScript
- 今週のスター: 5826
- ライセンス: NOASSERTION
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



## 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**概要:** Decepticonは、レッドチーム活動を自律的に実行するためのAIエージェントプラットフォームです。再帰的な攻撃チェーン、インタラクティブシェル、サンドボックス分離などを特徴としています。

- 言語: Python
- 今週のスター: 5745
- ライセンス: Apache-2.0
- AI分析状態: ok（キャッシュ）

### できること

- 現実的な攻撃チェーン（偵察、エクスプロイト、権限昇格、ラテラルムーブメント、C2）の実行（根拠: What is Decepticon?）

- tmuxセッションと自動プロンプト検出による対話型シェルの操作（根拠: Why Decepticon?）

- Dockerソケット経由で管理プレーンから分離されたKali Linuxサンドボックスの制御（根拠: Why Decepticon?）


### 利用例

- 自律的なペネトレーションテストおよび攻撃チェーンの検証（README明記／根拠: What is Decepticon?）

- LLMやプロバイダを切り替えた多段階のセキュリティ評価（README明記／根拠: Models & Providers）

- 外部コーディングエージェントからのMCPサーバー経由の操作（README明記／根拠: Use from Claude Code or Codex）


### 最初に試すこと

OSSのDecepticonリリースをインストールし、対話型CLIを起動する

1. curl -fsSL https://decepticon.red/install | bash

2. decepticon onboard

3. decepticon


成功の目安: ローカルコアサービスが起動し、ターミナルCLIが表示されること




## 3. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**概要:** Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

- 言語: Rust
- 今週のスター: 7804
- ライセンス: Apache-2.0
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



## 4. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

**概要:** AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- 言語: Python
- 今週のスター: 5036
- ライセンス: Apache-2.0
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



## 5. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**概要:** worldmonitorは、AIを活用したリアルタイムのグローバル情報ダッシュボード、REST API、MCPサーバーを提供するオープンソースプロジェクトです。地政学、紛争、海運、市場動向などを統合されたインターフェースで監視できます。

- 言語: TypeScript
- 今週のスター: 3337
- ライセンス: AGPL-3.0
- AI分析状態: ok

### できること

- AIによる要約や地理空間レイヤーを含むリアルタイムのニュースおよびOSINTフィードの集約機能（根拠: What It Does）

- 3DグローブとWebGL平面マップの両方に対応したデュアルマップエンジン（根拠: What It Does）

- MCPサーバーおよびREST APIを通じたプログラムからのアクセスとエージェント連携機能（根拠: Programmatic Access）


### 利用例

- ブラウザを用いたサインアップ不要のリアルタイムなグローバル情報の閲覧（README明記／根拠: Ways to Use It）

- Dockerやローカル開発環境を利用したセルフホスト環境の構築（README明記／根拠: Quick Start）

- ターミナル上でのコマンド実行によるダッシュボードやリスク情報の確認（README明記／根拠: Programmatic Access）


### 最初に試すこと

ローカル開発環境でアプリケーションを起動する

1. git clone https://github.com/koala73/worldmonitor.git

2. cd worldmonitor

3. npm install

4. npm run dev


成功の目安: localhost:3000 にアクセスしてアプリケーションが動作することを確認する




## 6. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

**概要:** Locally Uncensoredは、チャット、画像および動画生成、コーディングエージェントなどの機能を1つに統合したオープンソースのデスクトップ向けローカルAIスタジオです。Windows、Linux、macOS、Androidに対応しており、Dockerや複雑な設定ファイルなしでローカル環境でのAI実行やクラウド連携が可能です。

- 言語: TypeScript
- 今週のスター: 3996
- ライセンス: AGPL-3.0
- AI分析状態: ok（キャッシュ）

### できること

- ローカル環境およびクラウド連携によるAIチャット、画像生成、動画生成（根拠: What is in the box）

- リポジトリのマップ作成や変更の差分表示を行うコーディングエージェント（根拠: What is in the box）

- ローカルまたはネットワーク経由での音声対話やモデルの比較・ベンチマーク機能（根拠: What is in the box）


### 利用例

- プライバシーを重視した環境で、ローカルのAIモデルを使ったチャットや文章作成を行う（README明記／根拠: In short）

- ComfyUIなどのバックエンドを利用して、ローカルPC上で画像や動画を生成する（README明記／根拠: What is in the box）

- プロジェクトのコード修正やリポジトリの解析をコーディングエージェントに依頼する（README明記／根拠: What is in the box）


### 最初に試すこと

ソースコードから開発モードでアプリを起動し動作を確認する

1. git clone https://github.com/PurpleDoubleD/locally-uncensored.git

2. cd locally-uncensored

3. npm install

4. npm run dev


成功の目安: ブラウザ向け開発モードが正常に起動すること

未確認: macOS版における一部機能（リモートアクセスや自動更新など）の完全な動作確認状況／iPhoneアプリのApp Storeでの審査通過時期およびGoogle Play版のリリース時期


## 7. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

**概要:** icm-architectは、任意のプロセスやアイデア、問題をICM workspace（エージェントアーキテクチャとしてのフォルダ構造）に設計したり、既存のフォルダを再構造化したりするためのエージェントスキルです。

- 言語: Python
- 今週のスター: 3050
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- アイデアやプロセスから最小限のICM workspaceを構築する（Buildモード）（根拠: What it does）

- 既存のフォルダを監査して分類し、移行マップの提案および移行と検証を行う（Restructureモード）（根拠: What it does）


### 利用例

- プロセスのアイデアをエージェント向けのフォルダ構造に設計する（README明記／根拠: What it does）

- 既存のリポジトリやフォルダをICM workspaceに再構造化する（README明記／根拠: What it does）


### 最初に試すこと

icm-architectスキルを配置してエージェントに構造化を依頼する

1. icm-architectフォルダを対応するエージェントのスキルフォルダに配置する

2. エージェントに「ICM this」または「structure this for agents」と依頼する


成功の目安: エージェントがスキルを読み込み、ワークスペースの構築や構造化を開始すること

未確認: Gemini CLIでのスキルインストールに用いる具体的なGit URL


## 8. [stablyai/orca](https://github.com/stablyai/orca)

**概要:** Orcaは、Claude CodeやCodexなどの自分のサブスクリプションを利用してAIエージェントのボット群を実行・管理できるオープンソースのIDE・CLIツールです。デスクトップやモバイル、リモート環境で動作します。

- 言語: TypeScript
- 今週のスター: 19879
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- SlackやLinear、GitHub経由でAIボットにタスクを依頼し、テスト済みのプルリクエストを受け取ることができる。（根拠: Features）

- チャットUIと生CLIの間で、コンテキストを失うことなく会話を移行できる。（根拠: Features）

- 大きなタスクを1つのエージェントに渡し、作業を分割して複数のワーカーエージェントを独立したワークスペースで開始・管理できる。（根拠: Features）


### 利用例

- SlackやLinearからAIボットにバグ修正を依頼し、自動で作成されたプルリクエストを確認する。（README明記／根拠: Features）

- モバイルアプリを使って外出先からエージェントの状況を監視し、必要に応じてチャットで返信する。（README明記／根拠: Features）

- 複数の並行ワークスペースを分割し、複数のエージェントに干渉しあうことなく並行して作業させる。（README明記／根拠: Features）


### 最初に試すこと

Orcaをインストールして起動する

1. orca.devからデスクトップ版をダウンロードするか、macOSの場合は「brew install --cask stablyai/orca/orca」を実行する。


成功の目安: Orcaのデスクトップアプリが正常に起動すること。

未確認: ソースコードからの具体的なビルド手順や開発者向けのセットアップコマンドの詳細／モバイルアプリとデスクトップアプリのペアリングに関する具体的な手順


## 9. [jesdga95/basalt](https://github.com/jesdga95/basalt)

**概要:** Basaltは、NVIDIA Blackwell GPUに最適化されたローカル推論エンジンです。複数の大規模言語モデルをサポートし、OpenAIおよびAnthropic互換のAPIを提供します。

- 言語: C++
- 今週のスター: 2937
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- NVIDIA Blackwell GPUや統合Blackwellを搭載したLinuxおよびWindows環境で動作する（根拠: README冒頭）

- OpenAIおよびAnthropic互換のAPIサーバー機能を提供する（根拠: README冒頭）

- 文書や画像の読み込み、対応モデルでの動画の読み込みをサポートする（根拠: Video）


### 利用例

- ローカル環境で大規模言語モデルの推論サーバーを立ち上げ、API経由でチャット補完などのリクエストを送信する（README明記／根拠: Quick start）

- VRAMに収まりきらない混合専門家モデルの専門家部分をシステムRAMに配置して実行する（README明記／根拠: README冒頭）


### 最初に試すこと

モデルのダウンロードと設定ファイルを用いたサーバーの起動、およびAPI経由でのメッセージ送信の確認

1. uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models

2. basalt_config.jsonを作成しモデル設定を記述する

3. bin/basalt serve --config basalt_config.jsonを実行してサーバーを起動する

4. curlコマンドを使用してAPIにリクエストを送信する


成功の目安: サーバーが起動し、APIからの応答で意図した返信が得られること

未確認: 対応モデルの具体的な精度や内部アーキテクチャの詳細な挙動／マルチGPU環境での詳細なセットアップ手順の全容


## 10. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

**概要:** Hindsightは、会話履歴の記憶にとどまらず、時間の経過とともに学習するAIエージェント向けの高度なメモリシステムです。

- 言語: Python
- 今週のスター: 8856
- ライセンス: MIT
- AI分析状態: ok（キャッシュ）

### できること

- 世界の事実、経験、観測結果、メンタルモデルなどを管理する生体模倣型データ構造のメモリ機能を提供します。（根拠: Core Concepts）

- 保持（retain）、検索（recall）、内省（reflect）の3つの操作により、情報の保存、高度な検索、深い分析を行います。（根拠: Core Concepts）

- マルチリンガルに対応し、入力された言語や固有のスクリプトをそのまま保持します。（根拠: Memory Banks）


### 利用例

- AIチャットボットや対話型エージェントにおいて、個々のユーザーに関連する記憶を保存・検索してパーソナライズを実現します。（README明記／根拠: Use Cases）

- AIプロジェクトマネージャーがプロジェクトのリスクを軽減するために内省機能を使用します。（README明記／根拠: Reflect）

- セールスエージェントが、どのアウトリーチメッセージが応答を得られたかを分析するために内省機能を活用します。（README明記／根拠: Reflect）


### 最初に試すこと

Dockerを使用してHindsightサーバーを起動し、Python等からクライアント接続を確認する

1. export OPENAI_API_KEY=sk-xxx

2. docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY -v hindsight-data:/home/hindsight/.pg0 images.hindsight.ai/hindsight:latest


成功の目安: APIが http://localhost:8888 、UIが http://localhost:9999 でアクセス可能になること

未確認: ローカル実行時における一部の特定のハードウェア環境におけるパフォーマンス詳細／商用クラウド環境における具体的な料金体系の細部



## Zenn

- [Go1.28以降は構造体を渡すのが短く書けそう](https://zenn.dev/aqyuki/articles/go-type-inferred-composite-literal) — しろね

- [決済画面のリニューアルで、コミットの95.3%がAIとの共著になった話](https://zenn.dev/ryh_nkmr/articles/3b86c0bc90c06a) — ryhnkmr

- [AIで仕事は速くなったのに、なぜ私たちは疲れるのか](https://zenn.dev/mkj/articles/f7dd45ec09a336) — Tadashi Onishi

- [Android端末上のLinux(AVF)とClaude Codeで、PWAを作ってAPKまでビルドした話](https://zenn.dev/reality_tech/articles/615bf45b19724e) — Yuu-shi

- [Unity 7 の ECS for All とその裏側](https://zenn.dev/ruccho/articles/unity-7-ecs-status) — ruccho

- [盛り上がったはずのClaude Code交流会に誰も来なくなった話](https://zenn.dev/safie_inc/articles/1a26dcf7454f2d) — yochimonji

- [ローカルLLMでメールから予定を取り出すアプリを作りながら学んだこと](https://zenn.dev/972697325291316/articles/ce108d386849af) — 972697325291316

- [useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns) — calloc134

- [衝動で受けたアジャイルテスター試験から学んだ、AI時代にも大切にしたい考え方](https://zenn.dev/bun913/articles/9c90507338f432) — bun913

- [AI駆動開発をチームで適用しきると、仕事の進め方ごと変わった。開発プロセスを再設計するチームハーネス](https://zenn.dev/nttdata_tech/articles/6b2aa425b54d10) — Kazuma Yoshimoto | 吉本 和真

- [Snowflake Semantic Viewで識別子をどう守る？Projection Policyとハッシュ化を比較してみた](https://zenn.dev/nttdata_tech/articles/39d038be4de685) — Kana Yamatoda

- [AIエージェントの品質評価 ～ここがむずかしいよAIエージェント～](https://zenn.dev/simplex/articles/f420835fd98a65) — Simplex テックブログ運営

- [プレゼンテーションの自己紹介に意図を持たせる](https://zenn.dev/knowledgework/articles/cdca056bf193c0) — munetoshi

- [【Claude Code Remote Control】通勤中に働く分身](https://zenn.dev/upgradetech/articles/3fc9b899552c25) — UG-bat

- [エンジニアに信頼されるPdMになるために、私はシステム構成図を書いた](https://zenn.dev/softbank/articles/1ad6f9bea41ecc) — 中村友哉

- [AIにAWS CLIを実行させるときaws sso loginのprofileさえ制限すれば安心だと思っていたがそんなことはなかった](https://zenn.dev/genda_jp/articles/62d965b8a9fc1c) — なみき

- [週明けに出勤したら、CI の LLM 料金が 15 万円になっていた](https://zenn.dev/timetree/articles/ci-llm-cost-weekend-loop) — yana-gi

- [リグレッションテストほぼ自動化したやで (^_^)v](https://zenn.dev/kauche/articles/8bf74bb1e73085) — 亀井亮介@カウシェ

- [地獄への道は、AI駆動開発の「非決定論×非決定論」で舗装されている](https://zenn.dev/karamage/articles/b43b54961559ea) — karamage

- [人類とAIにuseEffectは早すぎたのでLintで禁止した](https://zenn.dev/microcms/articles/b46c5028f73452) — でぃーすけ


> AI分析はREADMEの要約であり、実行可否・安全性・正確性を保証しません。