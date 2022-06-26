# MDB
MySQLの操作をするインターフェイス。

## 型
### WhereParams
MariaDBのwhere句に入れるパラメータ

* Owner string: GitHubユーザー名
* Repo string: GitHubリポジトリ名

### RepoInfo
MariaDBに入っているレコードの情報

* Owner string: GitHubユーザー名
* Repo string: GitHubリポジトリ名
* Branch string: メインブランチ名

## メソッド内変数
**host string**: ホスト名  
**user string**: ユーザー名  
**password string**: パスワード  
**database string**: データベース名  

## Open
データベースに接続する関数。

### 引数
なし

### 戻り値
* db *sql.DB: 作成したDBとのコネクション…？
* error: エラーがあればエラー

## DeleteRepo
リポジトリ情報を削除する。

### 引数
* p WhereParams: 削除するリポジトリ情報

### 戻り値
* error: エラーがあればエラー
  
**その他、出力として、指定したレコードのみが削除されたかどうかを確認する。**

**その他、出力として、レコードがデータベースにInsertされたかどうかを確認する。**
