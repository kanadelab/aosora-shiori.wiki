# Saori

SAORI-universal(dll形式のSAORI) を読み込むことができます。SAORI-basic(exe形式)は対応していません。代わりにProxy DLLを使うと動くかもしれません。

## Saori.Load() 
SAORIをロードします。  
返ってきたオブジェクトにRequest()でSAORIを呼び出せます。  

Requestの戻り値は連想配列で、Resultに実行結果が含まれます。また、エラーを返した場合はErrorにエラー内容が含まれます。ロード時にエラーが返った場合は、実行時エラーになります。
```
//Satori as SAORIを呼んでみる例
local saori = Saori.Load("satori.dll");
function OnSaoriTest {
  return saori.Request("OnSaoriTest").Result;
}
```