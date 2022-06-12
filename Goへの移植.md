// 日本語（後で英語に訳す）
# アーキテクチャ

![Architecture](https://user-images.githubusercontent.com/20036649/173223323-e5ebe1a0-21c2-46e9-9dc7-42d66d911f32.png)

# 各層のメソッド設計

## プレゼンテーション層
前回のコードを流用するので、後回し

## アプリケーション層
## データ層
### MDB（MariaDB / MySQL）
* struct {host, user, password, database string}: データベースに接続するための情報を格納する構造体
* func Open() (bool, error): データベースに接続する。
* func Close() (bool, error): データベースを切断する。
