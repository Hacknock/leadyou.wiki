![banner](https://github.com/Kyome22/Kyome22/blob/master/banner.png =100x20)

# 命名規則

- ファイル名: チェインケース
- attribute class: チェインケース
- attribute id: チェインケース
- jsの変数関数: キャメルケース
- jsonのキー： スネークケース

# setting.jsonに必要な項目

- repository_url
- project_icon
- sections
  - title: string
  - hidden_title: boolean
  - required: boolean
  - multiple: boolean
  - script: string
  - form
    - component: string
    - type: string
    - description: string
    - place_holder: string (optional)
    - parameters (depends on custom element spec)
      - maxlength: number
      - attribute: string
      - kinds_of_file: string
  - child_content (optional)

## 検討項目

- valueが複数のとき、パラグラフにするか、リストにするか、タグにするか指定する方法が必要


# 公開レポジトリのソースツリー

```
github.com/repo  
  ├──setting.json  
  ├──script  
  │   └──sample.js // auto collectのvalueをとってくる。スクリプト入力はgithub-urlで固定。出力はtypeの型  
  └──custom-elements  
      └──wrap-example-field.js // html template
``` 

`┌ ┬ ┐├ ┼ ┤└ ┴ ┘ ─│`


# scriptの仕様

- 引数は[レポジトリのURL、認証のトークン、シクレットトークン]
- 戻り値はtitleとvaluesを含めたオブジェクト
- 中でGitHub APIにアクセスしたり、独自の何かエンジンを通していい感じに値を加工してtitleとvaluesのオブジェクトを生成する


# フローチャート

1. フロント[レポジトリのURLとAuto Fillの可否を入力する]
2. バック[Auto Fillされたjsonを返す] ?url=github_url&autofill=trueに基づいてなんかやる
　- レポジトリのURLとアプリのトークンとシークレットトークンを各スクリプトに渡してオブジェクトを作ってもらう
　- Auto Fill jsonを生成する
　- フロントに返す
3. フロント[ユーザがフォームを入力してgenerateボタンを押す]
　- GETリクエストする（contents.jsonをバックに渡す）
4. バック[生成したreadme.mdを返す]
