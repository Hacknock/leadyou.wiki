# GitHubAPI
GitHubAPIを通して、リポジトリが存在するか、READMEが存在するか、READMEにタグが埋め込まれているか、タグが埋め込まれているREADMEのブランチ名を取得する。

## メソッド内変数
**token** string: GitHub API トークン

## fetchReadme
READMEを確認して、メインブランチ名を取得（？）

### 引数
* p WhereParams: メインブランチを取得するリポジトリ情報

### 戻り値
* branch string: メインブランチ名
* error: エラーがあればエラー