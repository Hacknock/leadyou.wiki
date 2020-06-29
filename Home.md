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


# 公開レポジトリのソースツリー

github.com/repo  
  ├──setting.json  
  ├──script  
  │   └──sample.js // auto collectのvalueをとってくる。スクリプト入力はgithub-urlで固定。出力はtypeの型  
  └──custom-elements  
      └──wrap-example-field.js // html template
 


┌ ┬ ┐├ ┼ ┤└ ┴ ┘ ─│