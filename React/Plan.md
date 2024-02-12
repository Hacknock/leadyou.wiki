# React版の方針

1. 基本的な構成はWebComponent版と変えない
   - template.jsonからフォームを生成する
   - カスタムスクリプトでAuto Fillする
   - Markdownを使い倒す
2. メンテナンスコストを極力下げる
   - 宣言的UIをベースにした単方向データフローで可読性を上げる
   - TypeScriptとYAMLさえ書ければいい状態にする
3. ランニングコストを極力下げる
   - サーバーは別途用意せずに`GitHub Pages`と`GitHub Actions`でできる範囲でやる

## 計画

カタログ機能はやはり欲しい。

GitHub Actionsの定期実行を活用して、LEADYOUを使ってREADMEを作って実際に掲載しているリポジトリを定期的に収集したい。

GitHub Actionsでリポジトリ内のファイルを書き換えることができるのは確認済みなので、あとはクローリングさえできればいい。

GitHub Actionsの中でなら、実はGitHub APIも叩きやすい。
