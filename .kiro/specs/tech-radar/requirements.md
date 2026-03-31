# Requirements Document

## Introduction
テックニュースと深層ナレッジを統合した学習プラットフォーム「lifeos-tech-radar」の機能要件定義。FireCrawl, Tavily, Jina等の外部APIを活用し、ノイズ除去済みのテックニュースを収集・表示し、ユーザーがニュース内の気になるトピックをクリックすると、内部ナレッジベースから超詳細な解説を即座に提供する。本サービスにより、ユーザーはテックニュースの確認と技術学習を単一プラットフォームで完結できる。

## Requirements

### Requirement 1: テックニュース記事の自動収集
**Objective:** As a エンジニア, I want 最新のテックニュースが外部APIから自動で収集される, so that 自分で複数のニュースソースを巡回する手間が省ける

#### Acceptance Criteria
1. When ニュース収集ジョブが実行される, the News Collector shall FireCrawl, Tavily, Jina のAPIを呼び出し、最新のテックニュース記事を取得する
2. When 複数のAPIから同一記事が取得された, the News Collector shall 重複を検出し、1つの記事として統合する
3. When 新規記事が取得された, the News Collector shall 記事のタイトル、本文、ソースURL、公開日時、カテゴリをデータベースに保存する
4. If いずれかの外部APIが応答しない, the News Collector shall 他のAPIからの収集を継続し、エラーをログに記録する
5. If すべての外部APIが応答しない, the News Collector shall リトライスケジュールに従い再試行し、管理者に通知する

### Requirement 2: ノイズフィルタリング
**Objective:** As a エンジニア, I want 広告・スパムリンク・無関係なコンテンツが除去された純粋な技術記事のみを閲覧したい, so that 質の高い技術情報に集中できる

#### Acceptance Criteria
1. When 記事が外部APIから取得された, the Noise Filter shall 広告ブロック、スポンサーリンク、ナビゲーション要素を除去する
2. When 記事本文が抽出された, the Noise Filter shall 関連性のないサイドバーコンテンツ、フッター、ポップアップ要素を除去する
3. When フィルタリングが完了した, the Noise Filter shall クリーンな記事本文、メタデータ、主要画像のみを保持する
4. The Noise Filter shall フィルタリング前後のコンテンツ比率をログに記録し、品質監視を可能にする

### Requirement 3: ニュース記事一覧の表示
**Objective:** As a エンジニア, I want 収集されたテックニュースを一覧で確認したい, so that 最新の技術トレンドを素早く把握できる

#### Acceptance Criteria
1. When ユーザーがニュース一覧ページにアクセスする, the Tech Radar UI shall 収集済み記事を公開日時の降順で一覧表示する
2. When 記事一覧が表示される, the Tech Radar UI shall カードで、各記事のタイトル、要約、ソース名、公開日時を表示する
3. When ユーザーがカテゴリフィルタを選択する, the Tech Radar UI shall 選択されたカテゴリに該当する記事のみを表示する
4. When ユーザーが一覧をスクロールして末端に到達する, the Tech Radar UI shall 追加の記事を自動的に読み込む（無限スクロールまたはページネーション）
5. While 記事データを読み込み中, the Tech Radar UI shall ローディングインジケーターを表示する

### Requirement 4: ニュース記事詳細の表示
**Objective:** As a エンジニア, I want ノイズ除去済みの記事をクリーンなレイアウトで読みたい, so that 内容に集中して技術情報を理解できる

#### Acceptance Criteria
1. When ユーザーが記事一覧から記事（カード）を選択する, the Tech Radar UI shall ノイズ除去済みの画像を含む記事本文を読みやすいレイアウトで表示する
2. When 記事が表示される, the Tech Radar UI shall 記事内のナレッジ連動可能なキーワード・概念をハイライト表示する
3. When 記事が表示される, the Tech Radar UI shall 元記事のソースURL、著者、公開日時を表示する
4. The Tech Radar UI shall 記事本文をレスポンシブデザインで表示し、デスクトップ・モバイル両方で快適に閲覧可能にする

### Requirement 5: 内部ナレッジベースの管理
**Objective:** As a ナレッジ管理者, I want 技術トピックに関する詳細な解説をナレッジベースに蓄積・管理したい, so that ユーザーに深層的な技術解説を提供できる

#### Acceptance Criteria
1. When ナレッジエントリが作成される, the Knowledge Base shall トピック名、カテゴリ、歴史・背景、技術的詳細、関連リソースを保存する
2. When ナレッジエントリが更新される, the Knowledge Base shall 更新履歴を保持し、以前のバージョンを参照可能にする
3. When 新しい記事が収集される, the Knowledge Base shall 記事内のキーワードと既存ナレッジエントリの関連付けを自動的に提案する
4. The Knowledge Base shall 各エントリにタグとカテゴリを付与し、検索・フィルタリングを可能にする

### Requirement 6: コンテキスト連動型学習
**Objective:** As a エンジニア, I want ニュース記事内の気になるキーワードをクリックするだけで詳細な技術解説を確認したい, so that 外部検索なしで技術を深掘りできる

#### Acceptance Criteria
1. When ユーザーがハイライトされたキーワードをクリックする, the Tech Radar UI shall 該当するナレッジエントリの解説をインラインまたはパネル形式で表示する
2. When ナレッジ解説が表示される, the Tech Radar UI shall 歴史・背景、技術的詳細、ロジック・アルゴリズムの説明を構造化して表示する
3. When ナレッジ解説内に関連トピックがある, the Tech Radar UI shall 関連するナレッジエントリへのリンクを表示し、さらなる深掘りを可能にする
4. If クリックされたキーワードに対応するナレッジエントリが存在しない, the Tech Radar UI shall 「ナレッジ未登録」である旨を表示し、ナレッジ作成を提案する
5. While ナレッジ解説を読み込み中, the Tech Radar UI shall ローディング状態を表示し、記事本文の閲覧を妨げない

### Requirement 7: 検索・発見
**Objective:** As a エンジニア, I want ナレッジベース内のトピックや過去の記事を横断的に検索したい, so that 必要な技術情報に素早くアクセスできる

#### Acceptance Criteria
1. When ユーザーが検索キーワードを入力する, the Search Service shall ニュース記事とナレッジエントリの両方を対象に全文検索を実行する
2. When 検索結果が表示される, the Search Service shall 記事とナレッジを区別してスコア順に表示する
3. When ユーザーが検索キーワードを入力中, the Search Service shall インクリメンタルサーチ（タイプ先行検索）でリアルタイムに候補を表示する
4. If 検索結果が0件の場合, the Search Service shall 類似キーワードの提案またはカテゴリブラウズへの誘導を表示する

### Requirement 8: 非機能要件
**Objective:** As a システム管理者, I want システムが安定的かつセキュアに稼働する, so that ユーザーに信頼性の高いサービスを提供できる

#### Acceptance Criteria
1. The Tech Radar System shall ページの初回表示を3秒以内に完了する（LCP基準）
2. The Tech Radar System shall 外部APIのレスポンスタイムアウトを10秒に設定し、タイムアウト時はキャッシュされたデータを表示する
3. The Tech Radar System shall すべてのAPIエンドポイントにレート制限を適用する
4. The Tech Radar System shall ユーザー入力をサニタイズし、XSS・SQLインジェクション等の攻撃を防止する
5. The Tech Radar System shall 環境変数でAPIキーを管理し、ソースコードにシークレットを含めない
6. The Tech Radar System shall すべてのAPI呼び出しとエラーを構造化ログとして英語で記録する
