// 日本語（後で英語に訳す）
# アーキテクチャ

![Architecture](https://user-images.githubusercontent.com/20036649/173223323-e5ebe1a0-21c2-46e9-9dc7-42d66d911f32.png)

# 各層のメソッド設計

## プレゼンテーション層
前回のコードを流用するので、後回し

## アプリケーション層
### [RecordLogFile](https://github.com/Hacknock/leadyou/wiki/RecordLogFile)
* struct {level int, file_path string}: ログを記録するための必要情報。levelは記録するレベル（0~3）。0であれば全て記録。
* func Error(mess string) (rec string, error): エラーを記録するための関数。レベル3。
* func Warn(mess string) (rec string, error): 警告を記録するための関数。レベル2。
* func Log(mess string) (rec string, error): ログを記録するための関数。レベル1。
* func Debug(mess string) (rec string, error): デバッグ情報を記録するための関数。レベル0。

### UpdateCatalog
カタログをアップデートするメソッド。
* struct {limit int}: 更新する数のデフォルト値 
* func Update(limit int) error: カタログのアップデートをする。limitは更新する数。
* func UpdateCatalogInfo(limit int, token String): 作成されたリポジトリの情報をDBから取得し、デフォルトブランチをGitHubから取得する。

### func CustomScript
custom scriptの取得及び実行

### GetRepoData
リポジトリのデータを取得するメソッド。
* struct {limit int, token string}: 更新する数のデフォルト値、TOKENの登録（正しい値）
* func GetValues(p WhereParams): formで利用するデータ（Badge, Contributorなど）を取得する。
* func GetCount(): 作成されたREADMEの数を取得する。
* func CountUp(p WhereParams): 指定されたリポジトリをDBに追加する。
* func GetList(): 作成されたREADMEの一覧を取得する
* func UpdateCatalog(token String, limit int): カタログをアップデートする。limitは更新する上限。
* func ShowGeneratedTable(token String, limit int): 作成されたREADMEの一覧を取得する // GetListとダブっている（？）ので、削除

### func ShowGeneratedTable
作成されたREADMEの情報を取得する

## データ層
### 型
#### WhereParams
MariaDBのwhere句に入れるパラメータ
* owner string: GitHubユーザー名
* repo string: GitHubリポジトリ名

#### RepoInfo
MariaDBに入っているレコードの情報
* owner string: GitHubユーザー名
* repo string: GitHubリポジトリ名
* branch string: メインブランチ名

### func [MonitorMemory](https://github.com/Hacknock/leadyou/wiki/MonitorMemory)
メモリの仕様状況をモニタリングして、記録する。

### [MDB（MariaDB / MySQL）](https://github.com/Hacknock/leadyou/wiki/MDB%EF%BC%88MariaDB---MySQL%EF%BC%89)
* struct {host, user, password, database string}: データベースに接続するための情報を格納する構造体。
* func Open() (error): データベースに接続する。
* func DeleteRepo(p WhereParams) (error): リポジトリ情報を削除する。
* func InsertRepo(p WhereParams) (error): リポジトリ情報を挿入する。
* func UpdateRepo(p WhereParams) (error): リポジトリ情報を更新する。
* func GetRepoInfo(p WhereParams) (info RepoInfo, error): リポジトリ情報を取得する。
* func GetRepoBranchNil(limit int) (infos []RepoInfo, error): ブランチがnilなリポジトリを取得。
* func GetRepoBranchNotNil(limit int) (infos []RepoInfo, error): ブランチがnilではないリポジトリを取得。
* func UpdateDefaultBranch(p RepoInfo) (error): デフォルトブランチを更新。

### [GitHubAPI]()
* struct {token string}: GitHub APIに接続するために必要なトークン
* func fetchReadme(p WhereParams) (branch string, error): READMEを確認して、メインブランチを取得？

### [WebhookUpdateDB]()
データベースのアップデートをWebhookでDiscordに伝える
