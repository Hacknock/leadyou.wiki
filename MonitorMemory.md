# (func) MonitorMemory
メモリの仕様状況をモニタリングして、記録する。

## 仕様

### 引数
* disp bool: コンソールに出力するか。trueならする、falseならしない。

### 戻り値
* rec string: 記録した文字列
* console_out bool: コンソール出力の有無
* error: エラーがあればエラー
  
**その他、出力として、ファイルパスへログが記録されたことを確認。**