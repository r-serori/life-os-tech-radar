# Requirements Document

## Introduction

テックニュースと深層ナレッジを統合した学習プラットフォーム「lifeos-tech-radar」の機能要件定義。FireCrawl, Tavily, Jina等の外部APIを活用し、ノイズ除去済みのテックニュースを収集・表示し、ユーザーがニュース内の気になるトピックをクリックすると、内部ナレッジベースから超詳細な解説を即座に提供する。本サービスにより、ユーザーはテックニュースの確認と技術学習を単一プラットフォームで完結できる。

全国のエンジニアがログインするだけで閲覧できる掲示板型プラットフォームとして構築し、コミュニティ機能による知見共有を実現する。収益化はフリーミアムモデル（日次閲覧制限）と将来的な広告掲載を想定する。

## Requirements

### Requirement 1: 認証・ユーザー管理

**Objective:** As a ユーザー, I want 簡単かつ安全にログインしてサービスを利用したい, so that 手間なくパーソナライズされた体験を得られる

#### Acceptance Criteria

1. When ユーザーがログインページにアクセスする, the Auth Service shall GitHub OAuth、Google OAuth、マジックリンク（メールOTP）の3つの認証方式を提供する
2. When ユーザーがOAuthプロバイダーを選択する, the Auth Service shall OAuth 2.0 + PKCE（Authorization Code Flow with PKCE）でプロバイダーに認証リクエストを送信する
3. When OAuth認証が成功する, the Auth Service shall ユーザー情報（表示名、メールアドレス、アバターURL）を取得し、アカウントを作成または既存アカウントに紐付ける
4. When マジックリンク認証が選択される, the Auth Service shall ユーザーのメールアドレスに有効期限10分・1回使用の認証リンクを送信する
5. When 認証が完了する, the Auth Service shall httpOnly・Secure・SameSite=Lax属性のCookieでセッショントークンを発行する
6. When ユーザーがログアウトする, the Auth Service shall サーバーサイドでセッションを即時無効化し、Cookieを削除する
7. The Auth Service shall 同一メールアドレスに対するマジックリンク送信を1分間に1通に制限する
8. The Auth Service shall セッションのリフレッシュトークンをローテーション方式で管理し、1回使用で新トークンを発行する
9. If OAuthプロバイダーが応答しない, the Auth Service shall エラーメッセージを表示し、他の認証方式を案内する

#### ロール定義（RBAC）

| ロール | 権限 |
|--------|------|
| Guest（未認証） | ニュース一覧の閲覧（制限付き）、記事プレビュー（冒頭のみ） |
| User（Free） | 全記事の閲覧（日次制限あり）、ナレッジ解説（日次制限あり）、検索、ブックマーク、閲覧履歴、コメント投稿 |
| User（Premium） | 全記事・ナレッジの無制限閲覧、高度なフィルタリング、ナレッジリクエスト、ウィークリーダイジェスト |
| Admin（管理者） | 全権限、ユーザー管理、ニュース収集パイプライン管理、ナレッジ管理、ソース管理、分析ダッシュボード |

---

### Requirement 2: テックニュース記事の自動収集

**Objective:** As a エンジニア, I want 最新のテックニュースが外部APIから自動で収集される, so that 自分で複数のニュースソースを巡回する手間が省ける

#### Acceptance Criteria

1. When ニュース収集ジョブが実行される, the News Collector shall FireCrawl, Tavily, Jina のAPIを呼び出し、最新のテックニュース記事を取得する
2. When 複数のAPIから同一記事が取得された, the News Collector shall URLの正規化と本文のハッシュ比較により重複を検出し、1つの記事として統合する
3. When 新規記事が取得された, the News Collector shall 記事のタイトル、本文、ソースURL、公開日時、カテゴリ、ソースタイプ、著者情報をデータベースに保存する
4. When 管理者がシードURL（RSSフィード/サイトURL）を登録する, the News Collector shall 自動フィード検出 → テストクロール → 承認フローを経て収集対象に追加する
5. The News Collector shall ソースの更新頻度に基づきクロール間隔を自動調整する（Adaptive Crawling）
6. If いずれかの外部APIが応答しない, the News Collector shall 他のAPIからの収集を継続し、エラーをログに記録する
7. If すべての外部APIが応答しない, the News Collector shall リトライスケジュールに従い再試行し、管理者に通知する

#### ソースタイプ分類

収集する記事を以下のソースタイプで分類する:

| ソースタイプ | 説明 | 例 |
|---|---|---|
| `official_doc` | 公式ドキュメント・APIリファレンス | React Docs, MDN |
| `release_note` | バージョンリリース情報・Changelog | GitHub Releases |
| `official_blog` | 企業・プロジェクト公式ブログ | Vercel Blog, Rust Blog |
| `personal_blog` | 個人エンジニアのブログ・体験記 | Zenn, Qiita, 個人ブログ |
| `paper` | 学術論文・ホワイトペーパー | arXiv, ACM, IEEE |
| `tutorial` | チュートリアル・ガイド記事 | — |
| `news_article` | テックメディアの報道記事 | TechCrunch, The Verge |

#### カテゴリ管理

- 初期カテゴリは管理者が設定する（管理者の関心領域から開始）
- ユーザーからのアンケート/投票で新規カテゴリを追加可能にする（Requirement 13参照）
- 各記事に1つ以上のトピックタグ（`#react`, `#kubernetes` 等）を自動付与する

#### ソースメタデータ

各ソースに以下のメタデータを保存する:
- `source_url` — 正規化されたURL
- `source_domain` — ドメイン
- `source_type` — 上記のソースタイプ分類
- `source_authority_score` — ソースの信頼性スコア（0-100）
- `author_name` / `author_url` — 著者情報
- `published_at` — 公開日時
- `discovered_at` — 収集日時
- `feed_url` — RSS/Atom フィードURL
- `crawl_frequency` — クロール頻度
- `last_crawled_at` — 最終クロール日時
- `tags` — トピックタグ（配列）
- `primary_technology` — 主要関連技術
- `is_paywalled` — ペイウォール有無
- `language` — コンテンツの言語

---

### Requirement 3: ノイズフィルタリング

**Objective:** As a エンジニア, I want 広告・スパムリンク・無関係なコンテンツが除去された純粋な技術記事のみを閲覧したい, so that 質の高い技術情報に集中できる

#### Acceptance Criteria

1. When 記事が外部APIから取得された, the Noise Filter shall 広告ブロック、スポンサーリンク、ナビゲーション要素を除去する
2. When 記事本文が抽出された, the Noise Filter shall 関連性のないサイドバーコンテンツ、フッター、ポップアップ要素を除去する
3. When フィルタリングが完了した, the Noise Filter shall クリーンな記事本文、メタデータ、主要画像のみを保持する
4. When 記事にコンテンツ品質スコアを算出する, the Noise Filter shall テキスト/ノイズ比率、コードブロックの有無、画像の関連性を基に0-100のスコアを付与する
5. The Noise Filter shall フィルタリング前後のコンテンツ比率をログに記録し、品質監視を可能にする
6. If 品質スコアが閾値以下の記事が検出された, the Noise Filter shall 管理者レビューキューに自動フラグする

---

### Requirement 4: ニュース記事一覧の表示

**Objective:** As a エンジニア, I want 収集されたテックニュースを一覧で確認したい, so that 最新の技術トレンドを素早く把握できる

#### Acceptance Criteria

1. When ユーザーがニュース一覧ページにアクセスする, the Tech Radar UI shall 収集済み記事を公開日時の降順で一覧表示する
2. When 記事一覧が表示される, the Tech Radar UI shall カードで、各記事のタイトル、AI 1行要約、ソース名、ソースタイプバッジ、公開日時、トレンドスコア（該当時）を表示する
3. When ユーザーがカテゴリフィルタを選択する, the Tech Radar UI shall 選択されたカテゴリに該当する記事のみを表示する
4. When ユーザーがソースタイプフィルタを選択する, the Tech Radar UI shall 公式/ブログ/論文/ニュース等のソースタイプで記事を絞り込む
5. When ユーザーが一覧をスクロールして末端に到達する, the Tech Radar UI shall 追加の記事を自動的に読み込む（無限スクロールまたはページネーション）
6. When トレンドトピックが存在する, the Tech Radar UI shall 一覧上部に「今週のトレンド」セクションを表示する（Requirement 9参照）
7. While 記事データを読み込み中, the Tech Radar UI shall ローディングインジケーターを表示する

---

### Requirement 5: ニュース記事詳細の表示（プログレッシブ3層表示）

**Objective:** As a エンジニア, I want ノイズ除去済みの記事をクリーンなレイアウトで読みたい, so that 内容に集中して技術情報を理解できる

#### Acceptance Criteria

1. When ユーザーが記事一覧から記事（カード）を選択する, the Tech Radar UI shall ノイズ除去済みの画像を含む記事本文を読みやすいレイアウトで表示する
2. When 記事が表示される, the Tech Radar UI shall 記事内のナレッジ連動可能なキーワード・概念を点線下線 + 微妙な背景色でハイライト表示する
3. When 記事が表示される, the Tech Radar UI shall 元記事のソースURL、著者、公開日時、ソースタイプバッジを表示する
4. When ハイライトキーワードにホバーする（デスクトップ）, the Tech Radar UI shall 1-2行の要約をツールチップで表示する（Layer 1: ホバープレビュー）
5. When ハイライトキーワードをクリックする, the Tech Radar UI shall 右サイドパネルをスライドインし、構造化されたナレッジ解説を表示する（Layer 2: サイドパネル）
6. When サイドパネル内の「詳細ページへ」リンクをクリックする, the Tech Radar UI shall フルナレッジページに遷移する（Layer 3: フルページ）
7. When モバイル端末で記事を閲覧する, the Tech Radar UI shall ホバーの代わりにタップでツールチップ、サイドパネルの代わりにボトムシート（ハーフ→フル ドラッグ対応）を表示する
8. The Tech Radar UI shall 記事本文をレスポンシブデザインで表示し、デスクトップ・モバイル両方で快適に閲覧可能にする

#### AI解説セクション

9. When 記事詳細画面が表示される, the Tech Radar UI shall 記事本文の下部に「この記事のポイント」セクションを表示する
10. When AI解説セクションが表示される, the Tech Radar UI shall 背景（なぜ重要か）、技術的詳細（内部ナレッジ引用）、関連トピックを構造化して表示する
11. The Tech Radar UI shall AI解説では公式ドキュメントからの引用をメインとし、引用元を明示する

#### ナレッジ深度の視覚的ヒント

- ナレッジの深さをキーワード横のアイコンで表示する:
  - 簡易解説のみ: `📋`
  - 詳細解説あり: `📚`
  - 超詳細（歴史・背景含む）: `🎓`
- ナレッジ未登録のキーワードは薄いグレーの下線で表示する

---

### Requirement 6: 内部ナレッジベースの管理

**Objective:** As a ナレッジ管理者, I want 技術トピックに関する詳細な解説をナレッジベースに蓄積・管理したい, so that ユーザーに深層的な技術解説を提供できる

#### Acceptance Criteria

1. When ナレッジエントリが作成される, the Knowledge Base shall トピック名、カテゴリ、分類タイプ、歴史・背景、技術的詳細、具体的な使用例、参考文献、関連バージョンを保存する
2. When ナレッジエントリが更新される, the Knowledge Base shall 更新履歴を保持し、以前のバージョンを参照可能にする
3. When 新しい記事が収集される, the Knowledge Base shall 記事内のキーワードと既存ナレッジエントリの関連付けを自動的に提案する
4. When 未登録キーワードが新規記事内で検出される, the Knowledge Base shall 管理者に「このトピックのナレッジを作成しますか？」と提案する
5. The Knowledge Base shall 各エントリにタグとカテゴリを付与し、検索・フィルタリングを可能にする

#### ナレッジ分類タイプ

| 分類タイプ | 説明 | テンプレート内容 | 例 |
|---|---|---|---|
| `resource` | フレームワーク、ライブラリ、ツール | 歴史・背景、アーキテクチャ、主要機能、使用例、比較 | React, Docker, PostgreSQL |
| `algorithm` | アルゴリズム、ロジック、プロトコル | 歴史・背景、仕組み（図解）、計算量、実装例、応用例 | Raft, MapReduce, JWT |
| `concept` | 設計パターン、アーキテクチャ概念 | 定義、背景・動機、メリット/デメリット、適用条件、具体例 | マイクロサービス, CQRS, Event Sourcing |

#### 初期シーディング

- 管理者がローカルでClaude Codeを使用し、上記の分類タイプに応じたテンプレートでナレッジエントリを生成する
- 各エントリには `technology_version`（例: `React 19.1`）、`last_verified_at`、`confidence_level`（high/medium/low）フィールドを含める

---

### Requirement 7: コンテキスト連動型学習

**Objective:** As a エンジニア, I want ニュース記事内の気になるキーワードをクリックするだけで詳細な技術解説を確認したい, so that 外部検索なしで技術を深掘りできる

#### Acceptance Criteria

1. When ユーザーがハイライトされたキーワードをクリックする, the Tech Radar UI shall 該当するナレッジエントリの解説をサイドパネル形式で表示する（Requirement 5 Layer 2）
2. When ナレッジ解説が表示される, the Tech Radar UI shall 歴史・背景、技術的詳細、ロジック・アルゴリズムの説明を構造化して表示する
3. When ナレッジ解説内に関連トピックがある, the Tech Radar UI shall 関連するナレッジエントリへのリンクを表示し、さらなる深掘りを可能にする
4. When サイドパネル内でタブを切り替える, the Tech Radar UI shall 「概要」「技術詳細」「歴史・背景」のタブでコンテンツを切り替え表示する
5. If クリックされたキーワードに対応するナレッジエントリが存在しない, the Tech Radar UI shall 「ナレッジ未登録」である旨を表示し、ナレッジリクエスト（Premium）またはAI要約（Free）を提供する
6. While ナレッジ解説を読み込み中, the Tech Radar UI shall ローディング状態を表示し、記事本文の閲覧を妨げない

---

### Requirement 8: 検索・発見

**Objective:** As a エンジニア, I want ナレッジベース内のトピックや過去の記事を横断的に検索したい, so that 必要な技術情報に素早くアクセスできる

#### Acceptance Criteria

1. When ユーザーが検索キーワードを入力する, the Search Service shall ニュース記事とナレッジエントリの両方を対象に全文検索を実行する
2. When 検索結果が表示される, the Search Service shall 記事とナレッジを区別してスコア順に表示する
3. When ユーザーが検索キーワードを入力中, the Search Service shall インクリメンタルサーチ（タイプ先行検索）でリアルタイムに候補を表示する
4. When 検索結果にフィルタが適用される, the Search Service shall ソースタイプ、カテゴリ、日付範囲、ナレッジ分類タイプでの絞り込みを提供する
5. If 検索結果が0件の場合, the Search Service shall 類似キーワードの提案またはカテゴリブラウズへの誘導を表示する

---

### Requirement 9: トレンド検出・ヒートマップ

**Objective:** As a エンジニア, I want 今注目されている技術トピックを一目で把握したい, so that 業界のトレンドに素早くキャッチアップできる

#### Acceptance Criteria

1. When ニュース記事が収集される, the Trend Detector shall 記事内のトピック・技術用語の出現頻度を集計し、ベースライン（過去30日平均）との比較で異常な増加を検出する
2. When トレンドスコアが算出される, the Trend Detector shall 加速度（velocity）、ソース多様性（3つ以上の独立ソースでの同時言及）、権威あるソースからのメンションを加重して総合スコアを算出する
3. When 「今週のトレンド」セクションが表示される, the Tech Radar UI shall トレンドスコア上位のトピックをランキング形式で表示し、各トピックの関連記事数・ソース数を付記する
4. When ユーザーがトレンドトピックをクリックする, the Tech Radar UI shall そのトピックに関連する記事一覧とナレッジ解説を表示する
5. The Trend Detector shall 複数の時間窓（6時間、24時間、7日）でトレンドを分析し、「急上昇」「持続トレンド」「定番」を区別する

#### トレンドスコア算出

```
trend_score =
  0.35 * normalized_velocity +          // 加速度（0-1）
  0.30 * cross_source_diversity +        // ソース多様性（0-1）
  0.20 * engagement_rate +               // エンゲージメント率（0-1）
  0.15 * authority_weighted_mentions     // 権威ソースからのメンション（0-1）
```

---

### Requirement 10: コミュニティ機能

**Objective:** As a エンジニア, I want 記事やナレッジについて他のエンジニアと議論・共有したい, so that 多角的な知見を得られる

#### Acceptance Criteria

1. When ユーザーが記事詳細画面を閲覧する, the Community Service shall 記事に対するコメントスレッドを表示する
2. When ユーザーがコメントを投稿する, the Community Service shall マークダウン対応（コードブロック、リンク）のコメントを保存し、最大2レベルのネスト返信をサポートする
3. When ユーザーがコメント・記事にリアクションする, the Community Service shall 「参考になった」「同意」等の軽量リアクションを記録・表示する
4. When ユーザーが記事をUpvoteする, the Community Service shall Upvote数を記録し、記事の表示順やトレンドスコアに反映する
5. When ユーザーが「使ってみたレポート」を投稿する, the Community Service shall 実体験に基づくレポートを記事に紐付けて表示する

#### モデレーション

6. When ユーザーが不適切コンテンツをフラグする, the Community Service shall フラグ数が閾値に達した時点でモデレーターレビューキューに追加する
7. The Community Service shall 新規ユーザーのコメント投稿頻度を制限する（1コメント/3分）
8. The Community Service shall コメント内のリンクをスパムフィルタで検証する

#### 信頼レベル（将来拡張）

| レベル | 条件 | 権限 |
|---|---|---|
| Level 0 | 新規登録 | 読み取り専用 |
| Level 1 | 登録7日以上 + コメント3件以上 | コメント可能（リンク制限あり） |
| Level 2 | Level 1 + Upvote累計10以上 | フルコメント + フラグ権限 |
| Level 3 | 管理者付与 | モデレーション支援 |

---

### Requirement 11: パーソナル学習トラッカー

**Objective:** As a エンジニア, I want 自分の閲覧履歴と学習進捗を可視化したい, so that 知識の偏りを把握し、効率的に学習を進められる

#### Acceptance Criteria

1. When ユーザーが記事やナレッジを閲覧する, the Learning Tracker shall 閲覧した記事ID、ナレッジID、タイムスタンプ、滞在時間を記録する
2. When ユーザーが学習ダッシュボードにアクセスする, the Learning Tracker shall 閲覧履歴をカテゴリ別の知識マップとしてグラフ表示する（例: 「React周辺は詳しいが、インフラ系はまだ未読」）
3. When ユーザーが記事をブックマークする, the Learning Tracker shall ブックマーク一覧に追加し、後で読むリストとして管理する
4. When 1週間が経過する, the Learning Tracker shall Premiumユーザーに対して、読んだ記事のサマリーと「まだ読んでいない注目記事」をメール通知する（ウィークリーダイジェスト）
5. When ユーザーが閲覧履歴・検索履歴の削除を要求する, the Learning Tracker shall 対象データを個別または一括で完全に削除する

---

### Requirement 12: ナレッジ鮮度管理

**Objective:** As a ナレッジ管理者, I want 古くなったナレッジを自動検出して更新を促したい, so that ユーザーに常に正確で最新の技術解説を提供できる

#### Acceptance Criteria

1. When ナレッジエントリが作成される, the Freshness Manager shall 分類タイプに基づくTTL（Time To Live）を自動設定する
2. When TTLが経過したナレッジエントリが検出される, the Freshness Manager shall 管理者に「レビュー必要」フラグを付与し通知する
3. When 新バージョンのリリースニュースが収集される, the Freshness Manager shall 関連するナレッジエントリの `technology_version` と最新バージョンを比較し、不一致がある場合に「要更新」フラグを付与する
4. When ナレッジ内の外部参照リンクが定期ヘルスチェックで404/リダイレクトを返す, the Freshness Manager shall 該当リンクに「要更新」フラグを付与する
5. When ユーザーがナレッジを閲覧する, the Tech Radar UI shall 最終更新日時とコンテンツ年齢バッジを表示する（6ヶ月以上未更新: 黄色バッジ、12ヶ月以上: 赤色バッジ）

#### カテゴリ別TTL設定

| カテゴリ | TTL | 理由 |
|---|---|---|
| Release Notes / 速報 | 24-72時間 | 速報は即座に陳腐化 |
| Tutorial / How-to | 6-12ヶ月 | 技術バージョンに依存 |
| Concept / Architecture | 12-24ヶ月 | 概念的な解説は長寿命 |
| Historical / Background | TTLなし | 歴史は変わらない |
| API Reference | バージョン連動 | 新バージョンリリースで自動的に陳腐化候補 |

#### 鮮度スコア

```
freshness_score =
  base_ttl_factor *                   // カテゴリ別TTLに基づく基本鮮度（0-1）
  version_alignment_factor *          // 最新バージョンとの整合性（0-1）
  reference_health_factor *           // 参照リンクの生存率（0-1）
  community_validation_factor         // 最近の「参考になった」投票の有無（0-1）
```

---

### Requirement 13: ユーザーフィードバック・アンケート

**Objective:** As a プロダクトオーナー, I want ユーザーの要望やサービスへの評価を収集したい, so that ユーザーのニーズに基づいてサービスを改善できる

#### Acceptance Criteria

1. When ユーザーが初回ログインする, the Feedback Service shall オンボーディングフローで興味のある技術カテゴリを最低3つ選択させる
2. When ユーザーが記事やナレッジの閲覧後, the Feedback Service shall 「この記事は役に立ちましたか？」のマイクロサーベイ（1-2問）を非ブロッキングで表示する
3. When ユーザーがカテゴリ優先度投票ページにアクセスする, the Feedback Service shall 候補カテゴリの中から関心のあるものを投票させ、結果を管理者に集計表示する
4. When ユーザーがフィードバックページ（`/feedback`）にアクセスする, the Feedback Service shall 機能リクエストの投稿・他ユーザーのリクエストへのUpvote・ステータス確認を可能にする
5. When 機能リクエストのステータスが更新される, the Feedback Service shall ステータス変更（`Under Review` → `Planned` → `In Progress` → `Shipped`）を投票者に通知する
6. The Feedback Service shall ユーザーの閲覧パターン（滞在時間、クリック傾向）から暗黙的に嗜好を学習し、記事レコメンドに反映する

---

### Requirement 14: 管理者ダッシュボード

**Objective:** As a 管理者, I want ニュース収集パイプライン、ナレッジ、ユーザーを一元管理したい, so that サービスの品質と運用を効率的にコントロールできる

#### Acceptance Criteria

##### ソース管理

1. When 管理者がソース管理画面にアクセスする, the Admin Dashboard shall 登録済みソースの一覧（ドメイン、ソースタイプ、ステータス、最終クロール、成功率）を表示する
2. When 管理者が新規ソースを追加する, the Admin Dashboard shall URL入力 → 自動フィード検出 → テストクロール → 承認のウィザードフローを提供する
3. When 管理者がクロールスケジュールを設定する, the Admin Dashboard shall ソースごとのクロール頻度、優先度、レート制限の設定を可能にする
4. When クロールに失敗するソースが検出される, the Admin Dashboard shall ヘルスモニターにエラー率、レスポンスタイムを表示し、アラートを発する

##### カテゴリ・タグ管理

5. When 管理者がカテゴリを編集する, the Admin Dashboard shall カテゴリの追加・統合・分割・階層変更をGUIで提供する
6. When 管理者がタグルールを設定する, the Admin Dashboard shall キーワード・ソースドメインに基づく自動分類ルールの設定を可能にする

##### コンテンツ管理

7. When 品質スコアが閾値以下の記事がフラグされる, the Admin Dashboard shall レビューキューに表示し、承認/却下/編集のアクションを提供する
8. When コミュニティフラグが閾値に達する, the Admin Dashboard shall モデレーションキューに表示し、非表示/削除/警告のアクションを提供する

##### 分析

9. When 管理者が分析画面にアクセスする, the Admin Dashboard shall DAU/MAU、記事閲覧数、ナレッジ利用数、カテゴリ別人気度、検索キーワード統計を表示する

---

### Requirement 15: フリーミアム・収益化

**Objective:** As a プロダクトオーナー, I want 持続可能な収益モデルを実装したい, so that サービスの継続的な改善と運用が可能になる

#### Acceptance Criteria

##### 日次閲覧制限（Content Metering）

1. When Freeユーザーが記事詳細を閲覧する, the Rate Limiter shall サーバーサイドでユーザーIDごとの日次閲覧数をカウントする
2. When Freeユーザーの日次閲覧数が上限に近づく, the Rate Limiter shall 残り閲覧数を表示し、残り2件でアップグレードバナーを表示する
3. When Freeユーザーの日次閲覧数が上限に達する, the Rate Limiter shall 記事詳細へのアクセスを制限し、モーダルでアップグレード案内を表示する（記事一覧は制限なし）
4. When 制限に達したFreeユーザーがナレッジ解説にアクセスする, the Rate Limiter shall 冒頭200文字のプレビューのみ表示し、全文はPremiumへの案内を表示する

##### 制限値

| 対象 | Free | Premium |
|---|---|---|
| 記事詳細閲覧 | 5件/日 | 無制限 |
| ナレッジ解説閲覧 | 3件/日 | 無制限 |
| 検索 | 制限なし | 高度なフィルタリング |
| コメント | 可能 | 可能 |
| ウィークリーダイジェスト | なし | あり |
| ナレッジリクエスト | なし | あり |

##### 将来的な広告（Phase 2以降: DAU 1,000+）

5. When 広告が表示される, the Ad Service shall 技術系に限定したネイティブ広告のみを記事一覧内に配置し、記事詳細画面には広告を表示しない
6. The Ad Service shall 広告コンテンツにも品質フィルタリングを適用し、ノイズフリーの原則を維持する

---

### Requirement 16: 非機能要件

**Objective:** As a システム管理者, I want システムが安定的・セキュア・プライバシー遵守で稼働する, so that ユーザーに信頼性の高いサービスを提供できる

#### パフォーマンス

1. The Tech Radar System shall ページの初回表示を3秒以内に完了する（LCP基準）
2. The Tech Radar System shall 外部APIのレスポンスタイムアウトを10秒に設定し、タイムアウト時はキャッシュされたデータを表示する

#### セキュリティ

3. The Tech Radar System shall すべてのAPIエンドポイントにレート制限を適用する（Guest: 30req/分、Free: 60req/分、Premium: 300req/分、Admin: 600req/分）
4. The Tech Radar System shall ユーザー入力をサニタイズし、XSS・SQLインジェクション等の攻撃を防止する
5. The Tech Radar System shall 環境変数でAPIキーを管理し、ソースコードにシークレットを含めない
6. The Tech Radar System shall すべてのAPI呼び出しとエラーを構造化ログとして英語で記録する
7. The Tech Radar System shall レート制限超過時にHTTP 429 + `Retry-After` ヘッダー + `RateLimit-Remaining` ヘッダーを返す

#### プライバシー（個人情報保護法/GDPR準拠）

8. The Tech Radar System shall すべての個人データを保存時に暗号化する（AES-256）
9. The Tech Radar System shall ログ内に個人情報（メールアドレス等）を含めず、ユーザーIDのみ記録する
10. The Tech Radar System shall ユーザーが自分の全データをJSON/CSVでエクスポートする機能を提供する（アクセス権）
11. The Tech Radar System shall アカウント削除時に30日間の猶予期間を設け、その後全個人データを完全削除する（削除権）
12. The Tech Radar System shall Cookieのうち分析目的のものはオプトイン同意を取得する
13. The Tech Radar System shall ユーザーが閲覧履歴・検索履歴を個別/一括で削除できる機能を提供する
14. The Tech Radar System shall 24ヶ月間ログインのないアカウントに通知を送信後、無効化する
