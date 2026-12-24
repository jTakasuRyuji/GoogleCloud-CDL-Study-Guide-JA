# Google Cloud Digital Leader (CDL) 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Google Cloud CDL 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/GoogleCloud-CDL-Study-Guide-JA/)**

このスタディガイドは、**Google Cloud Digital Leader** 認定試験に合格するための日本語学習ガイドです。最新の公式試験ガイド（6 分野構成・2026 年準拠）に沿って、DX・データ活用・生成 AI・モダナイゼーション・セキュリティ・SRE/運用を体系的に整理しています。同リポジトリ内の [practice-exam.html](practice-exam.html) をブラウザで開くと、実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#section-1-digital-transformation">分野 1: デジタルトランスフォーメーション (~18%)</a>
3. <a href="#section-2-data-transformation">分野 2: データトランスフォーメーション (~18%)</a>
4. <a href="#section-3-innovating-with-ai">分野 3: Google Cloud AI によるイノベーション (~18%)</a>
5. <a href="#section-4-modernize-infrastructure-and-applications">分野 4: インフラ・アプリのモダナイゼーション (~18%)</a>
6. <a href="#section-5-trust-and-security">分野 5: 信頼とセキュリティ (~18%)</a>
7. <a href="#section-6-scaling-with-cloud-operations">分野 6: クラウドオペレーションによるスケーリング (~10%)</a>
8. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://cloud.google.com/learn/certification/guides/cloud-digital-leader">Cloud Digital Leader Exam Guide (Google Cloud)</a>
- **試験形式**: 90 分 / 50〜60 問 / 受験料 $99 / 技術的前提条件なし / 有効期限 3 年

## Section 1: Digital Transformation
- **クラウドの価値**: CapEx（設備投資）から OpEx（運用費）への転換、スケーラビリティ、アジリティ、グローバル展開、オープンソース＆マルチクラウド戦略。
- **クラウドモデル**: IaaS（Compute Engine）、PaaS（App Engine / Cloud Run）、SaaS（Google Workspace）。ハイブリッド＆マルチクラウド（**GKE Enterprise / Anthos**）。

## Section 2: Data Transformation
- **ストレージ**: **Cloud Storage**（オブジェクトストレージ：Standard / Nearline 30日 / Coldline 90日 / Archive 365日）。
- **データベース**: **Cloud SQL**（MySQL/PostgreSQL/SQL Server）、**Cloud Spanner**（グローバル分散・水平スケール・強整合性 RDB）、**Firestore**（NoSQL ドキュメント）、**Bigtable**（ペタバイト級超低レイテンシーワイドカラム NoSQL、IoT/金融）、**Memorystore**（Redis/Memcached）。
- **データ分析・BI**: **BigQuery**（サーバーレスエンタープライズ DWH・SQL 分析・BigQuery ML）、**Dataflow**（ストリーミング/バッチ ETL）、**Pub/Sub**（非同期メッセージング）、**Looker**（BI・可視化）。

## Section 3: Innovating with AI
- **Vertex AI**: 機械学習および生成 AI（**Gemini** モデル群、Model Garden、Vertex AI Studio、Agent Builder）の統合プラットフォーム。
- **事前学習済み AI API**: **Cloud Vision API**（画像認識）、**Cloud Natural Language API**（自然言語処理）、**Cloud Translation API**（翻訳）、**Speech-to-Text / Text-to-Speech**、**Document AI**（文書構造化抽出）。
- **BigQuery ML**: SQL だけで BigQuery 内のデータから直接 ML モデルを学習・推論。
- **責任ある AI**: バイアス軽減、説明可能性、透明性、プライバシー保護。

## Section 4: Modernize Infrastructure and Applications
- **コンピューティング**: **Compute Engine**（VM、Spot VM、ライブマイグレーション）、**Google Kubernetes Engine (GKE)**（Autopilot / Standard）、**Cloud Run**（サーバーレスコンテナ実行・ゼロスケール対応）、**Cloud Run functions（旧 Cloud Functions）**。
- **ハイブリッド＆API**: **Google Cloud VMware Engine**、**Apigee**（エンタープライズ API 管理プラットフォーム）。

## Section 5: Trust and Security
- **責任共有モデル（Shared Responsibility & Shared Fate）**: Google のセキュアバイデザイン基盤（Titan セキュリティチップ、デフォルト暗号化、専用グローバル光ファイバー）。
- **セキュリティサービス**: **Cloud IAM**（最小権限）、**Security Command Center (SCC)**（リスク・脆弱性・設定ミス検出）、**Google Security Operations（旧 Chronicle）**（統合 SIEM/SOAR）、**Cloud Armor**（DDoS・WAF 防御）、**Identity-Aware Proxy (IAP)**（ゼロトラストアクセス）、**Sensitive Data Protection（旧 Cloud DLP）**（PII 検出・マスキング）、**Confidential Computing**（使用中データの暗号化）、**Model Armor / AI Protection**（生成 AI 向け防御）。

## Section 6: Scaling with Cloud Operations
- **リソース階層**: **組織（Organization） → フォルダ（Folders） → プロジェクト（Projects） → リソース（Resources）**（IAM ポリシーは下位へ継承）。
- **コスト管理**: Cloud Billing レポート、予算アラート、クォータ、**確約利用割引（CUD）**、Spot VM。
- **運用・SRE**: **Google Cloud Observability（旧 Cloud Operations Suite / Stackdriver）**（Cloud Monitoring / Cloud Logging / Cloud Trace / Cloud Profiler / Error Reporting）。**SLI（指標）・SLO（目標）・SLA（契約）**、エラーバジェット。

## Service Name Changes Tracking
| 旧名称 | 現名称（Google Cloud 準拠） | 備考 |
| --- | --- | --- |
| Stackdriver / Cloud Operations Suite | **Google Cloud Observability** | Monitoring / Logging / Trace 等 |
| Cloud DLP | **Sensitive Data Protection** | 機密データ（PII）検出・匿名化 |
| Chronicle Security Operations | **Google Security Operations** | 統合セキュリティ運用（SIEM/SOAR） |
| Cloud Functions (2nd gen) | **Cloud Run functions** | サーバーレス関数実行 |
| Google Container Registry (GCR) | **Artifact Registry** | コンテナ・言語パッケージの統合レジストリ |
| Anthos | **GKE Enterprise** | ハイブリッド・マルチクラウドコンテナ基盤 |
