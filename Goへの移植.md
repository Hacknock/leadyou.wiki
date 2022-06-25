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
* func Open() (bool, error): データベースに接続する。
* func Close() (bool, error): データベースを切断する。
* func DeleteRepo(p WhereParams) (bool, error): リポジトリ情報を削除する。
* func InsertRepo(p WhereParams) (bool, error): リポジトリ情報を挿入する。
* func UpdateRepo(p WhereParams) (bool, error): リポジトリ情報を更新する。
* func GetRepoInfo(p WhereParams) (info RepoInfo, error): リポジトリ情報を取得する。
* func GetRepoBranchNull(limit int) (infos []RepoInfo, error): ブランチがnullなリポジトリを取得。
* func GetRepoBranchNotNull(limit int) (infos []RepoInfo, error): ブランチがnullではないリポジトリを取得。
* func UpdateDefaultBranch(p RepoInfo) (bool, error): デフォルトブランチを更新。