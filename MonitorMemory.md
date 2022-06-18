# (func) MonitorMemory
メモリの仕様状況をモニタリングして、記録する。

## メソッド内変数
Path string: 保存する先のファイルパス
File_name string: ファイル名

## recMemory
メモリの仕様状況をモニタリングして、記録する。

### 引数
* disp bool: コンソールに出力するか。trueならする、falseならしない。

### 戻り値
* rec string: 記録した文字列
* console_out bool: コンソール出力の有無
* error: エラーがあればエラー
  
**その他、出力として、ファイルパスへログが記録されたことを確認。**