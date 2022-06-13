// 日本語（後で英語に訳す）
# アーキテクチャ

![Architecture](https://user-images.githubusercontent.com/20036649/173223323-e5ebe1a0-21c2-46e9-9dc7-42d66d911f32.png)

# 各層のメソッド設計

## プレゼンテーション層
前回のコードを流用するので、後回し

## アプリケーション層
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

### MDB（MariaDB / MySQL）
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