# 非SAORI プラグイン
> [!WARNING]
> 現在この機能は試験実装で、意見募集中です。  
> バージョンチェック機構が不完全かつ、互換性のない変更も予定されているため、十分注意して使ってください。  
> バグ報告やご意見などは issue や直接ご連絡いただけると嬉しいです。

蒼空には「SAORIではない」機能拡張(以下プラグイン)を提供する準備があります。  
現在は試験実装であり、意見募集の段階ですが、試験実装を利用して動かすことが可能です。

## 「非SAORI」とは
SAORIではないことによる違いと恩恵について、下記のとおりです。  
特に蒼空専用にしたことで蒼空のデータに幅広くアクセスすることができるメリットがあります。

* 蒼空専用、ほかのSHIORIでは使用不可
* 相互呼び出しが可能
  * 蒼空の関数をプラグインから呼び出せる
* ネイティブなデータ交換
  * SAORIのようにいちど平文に変換されず、そのままのデータ型で扱える
  * 連想配列や線形配列にもアクセス可能
* テンプレートとラッパーライブラリがあってうれしい
  * C++, Rust の実装があるので、すぐに作り始められます

## プラグインの使用方法
PluginManager を使って相対パスでゴーストにプラグインDLLをロードできます。  
ロード関数は、プラグイン側の実装によってさまざまな結果を返すので、プラグインごとの使い方を参照します。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```

## 実装方法
C++ と Rust にラッパーライブラリとサンプルを用意しているので、サンプルとラッパーライブラリのコメントを参考に、さわってみてください。 

### 共通の注意点
* (SAORI同様ですが) SSPを巻き込んで落ちるため、キャッチしてないC++例外、Rustのパニック、その他メモリ違反などが呼び出し側に影響しないようにしてください
* 文字列データはUTF-8で扱われます
  * Rustはそのままでよく、C++はコンパイラオプションに /utf8 を指定する形で対応しています
* 非同期処理には対応していません
  * プラグインがスレッドを作ることを妨げるわけではないですが、蒼空との通信は、蒼空からプラグイン関数が呼び出されてから帰る前の間にそのスレッドでだけ行ってください

## C++ で作る
aosora-shiori.sln の aosora-plugin-sample プロジェクトが最小構成のサンプルです。  
変更してビルドすることで、プラグインが作れます。
ビルドすると ssp/ghost/test/ghost/master に plugin_sample.dll が配置されるようになっています。

aosora-plugin-wrapper-cpp はプラグインをつくるためのラッパーライブラリで、プラグインプロジェクトはこれを参照しています。

### aosora_plugin_get_version()
これはバージョンチェック関数で、プラグインを読み込むときに実行されます。必須の実装です。  
実装通り、CheckBinaryCompatibility() が true を返したなら、VersionCheckOk() を呼び出してください。  
```
if (!versionInfo.CheckBinaryCompatibility()) {
    return;
}
versionInfo.VersionCheckOk();
```
本来、versionInfoに蒼空のバージョンが通知されるので、CheckBinaryCompatibility() によるラッパーライブラリのチェックのあと、作者が任意にバージョンチェックを行うことを想定しています。

VersionCheckOk() を呼び出さなければ蒼空はプラグインが非対応バージョンであると認識してプラグインのロードをとりやめます。

### aosora_plugin_load()
プラグインのバージョンチェックに成功し、蒼空がプラグインに起動を指示したときに呼び出されます。必須の実装です。  
ここで必要な情報を準備するとともに、プラグイン実体を示すオブジェクトを返すようにします。  

サンプルではこのような処理を行っています。
```
auto m = accessor.CreateMap(); // 1.
m.MapSetValue("TestFunction", accessor.CreateFunction(TestFunction)); // 2.
accessor.SetReturnValue(m); // 3.
```

1. 連想配列を作成します
2. C++ 側で実装した関数から蒼空で呼び出せる関数オブジェクトを作成し、"TestFunction" というキーで連想配列に格納します。
3. aosora_plugin_load() の実行結果として返すオブジェクトを SetReturnValue() で指定します。

蒼空から見るとプラグインはこのように使います。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```
TestFunction はプラグインが用意したC++側の関数につながっていて、呼び出すとプラグイン側の関数が呼び出されています。

プラグインと蒼空のやりとりはすべて aosora::AosoraAccessor クラスで行います。  
できることはこのクラスのコメントにまとめて書いてあるので、見てみてください。  
また、AosoraAccessor で作成した蒼空上のデータ（例だと関数や連想配列）は、明示的な破棄は必要ありません。  
(スマートポインタとガベージコレクションによって自動的に破棄されます。)

スマートポインタを抜いた raw実装も存在しています（AosoraAccessorはraw実装のラッパーという位置づけ）が、難易度は高いくメリットも微妙なので説明は省略します。

### aosora_plugin_unload()
サンプルに実装していなかったですが、プラグインが解放されるタイミングでこの関数があれば呼び出されます。  
引数はありません。実装していなくても構いません。

## Rust で作る
> [!NOTE]
> 開発者は Rust の初心者です。むずかしいね！

aosora-plugin-rust-sample フォルダが、最小構成のプラグインサンプルです。  
build.bat を実行するとビルドできます。(Cargo でビルドして、サンプルゴーストのフォルダにコピーしています)

### aosora_plugin_get_version()
これはバージョンチェック関数で、プラグインを読み込むときに実行されます。必須の実装です。  
実装通り、check_binary_compatibility() が true を返したなら、version_check_ok() を呼び出してください。  

```
// aosora plugin バージョンチェック
#[no_mangle]
pub extern "C" fn aosora_plugin_get_version(version_info: aosora::PluginVersionInfo) {
	if version_info.check_binary_compatibility() {
		version_info.version_check_ok();
	}
}
```
本来、version_infoに蒼空のバージョンが通知されるので、check_binary_compatibility() によるラッパーライブラリのチェックのあと、作者が任意にバージョンチェックを行うことを想定しています。

version_check_ok() を呼び出さなければ蒼空はプラグインが非対応バージョンであると認識してプラグインのロードをとりやめます。

### aosora_plugin_load()
プラグインのバージョンチェックに成功し、蒼空がプラグインに起動を指示したときに呼び出されます。必須の実装です。  
ここで必要な情報を準備するとともに、プラグイン実体を示すオブジェクトを返すようにします。  

サンプルではこのような処理を行っています。
```
accessor.proc(|| {  // 1.
		let map = accessor.create_map();    // 2. 
		map.set_value_with_string_key("TestFunction", &accessor.create_function(None, test_function))?; // 3.

		return Ok(Some(map));   // 4/
	});
```

1. proc() で処理をラップします。Result&lt;T&gt;で返した結果を蒼空に渡すラッパーです。中身を見ればわかりますが、無理に使わない方法もあります
2. 連想配列を作成します
2. Rust 側で実装した関数から蒼空で呼び出せる関数オブジェクトを作成し、"TestFunction" というキーで連想配列に格納します。
3. aosora_plugin_load() の実行結果として返すオブジェクトをResult形式で返却します。

蒼空から見るとプラグインはこのように使います。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```
TestFunction はプラグインが用意したRust側の関数につながっていて、呼び出すとプラグイン側の関数が呼び出されています。

プラグインと蒼空のやりとりはすべて aosora::AosoraAccessor クラスで行います。  
できることはこのクラスのコメントにまとめて書いてあるので、見てみてください。  
また、AosoraAccessor で作成した蒼空上のデータ（例だと関数や連想配列）は、明示的な破棄は必要ありません。  
(Rustのオブジェクト管理と蒼空のガベージコレクションによって自動的に破棄されます。)

スマートポインタを抜いた raw実装も存在しています（AosoraAccessorはraw実装のラッパーという位置づけ）が、難易度は高いくメリットも微妙なので説明は省略します。

