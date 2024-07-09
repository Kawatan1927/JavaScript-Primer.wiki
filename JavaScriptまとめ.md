# 変数と宣言

# データ型とリテラル

# 演算子
## 論理演算子
### 短絡評価
AND演算子などは、左辺の値が決まった時点でそれ以上評価せず(短絡評価)、左辺を評価する際に左辺を真偽値へと暗黙的な型変換をしてから判定
以下の値はfalseへ変換される→falsyな値
* false
* undefined
* null
* 0
* 0n
* NaN
* ""（空文字列）

```javascript
// 左辺がfalsyであるため、評価結果として左辺を返す
console.log("" && "右辺の値"); // => ""
console.log(0 && "右辺の値"); // => 0
console.log(null && "右辺の値"); // => null
```
### NOT演算子

NOT演算子は必ず真偽値を返すため、2つNOT演算子を重ねて真偽値へと変換する使い方もみられる
```javascript
const str = "";
// 空文字列はfalsyであるため、true -> falseへと変換される
console.log(!!str); // => false
```
→より明示的な方法で真偽値を得ることができるため使用は避けるべき

## Nullish coalescing演算子
Nullish coalescing演算子(??)とOR演算子（||）は、値のデフォルト値を指定する場合によく利用される。
OR演算子は左辺がfalsyな値の時に右辺を評価するため意図しない結果となることから、Nullish coalescing演算子を用いることが望ましい。
```javascript
//OR演算子の場合
const inputValue = 任意の値または未定義;
// `inputValue`がfalsyの場合は、`value`には`42`が入る
// `inputValue`が`0`の場合は、`value`に`42`が入ってしまう
const value = inputValue || 42;
console.log(value);

//Nullish coalescing 演算子の場合
const inputValue = 任意の値または未定義;
// `inputValue`がnullishの場合は、`value`には42が入る
// `inputValue`が`0`の場合は、`value`に`0`が入る
const value = inputValue ?? 42;
console.log(value);
```

## 三項演算子

if文との違い：条件式として書くことができるため、値を返すことが可能
→条件によって変数の初期値が違う場合などに用いられる
```javascript
function addPrefix(text, prefix) {
    // `prefix`が指定されていない場合は"デフォルト:"を付ける
    const pre = typeof prefix === "string" ? prefix : "デフォルト:";
    return pre + text;
}

console.log(addPrefix("文字列")); // => "デフォルト:文字列"
console.log(addPrefix("文字列", "カスタム:")); // => "カスタム:文字列"
```
→constを使って宣言と同時に代入することが可能！
※if文を使った場合は、宣言と代入を分ける必要があるため、const使用不可。letを使う必要あり

# 明示的な型変換
## 暗黙的な型変換とは
### 等価演算子の暗黙的な型変換
等価演算子はオペラント同士が同じ型となるように暗黙的な型変換をしてから比較するため、問題がある
[等価演算子の暗黙的な型変換対照表](https://dorey.github.io/JavaScript-Equality-Table/)
### 様々な暗黙的な型変換
プラス演算子：数値の加算と文字列の結合を両方実行できるように定義されている
　　　　　　　JavaScriptでは文字列の結合を優先する使用
## 明示的な型変換
### 任意の値→真偽値
Booleanコンストラクタ関数を使うことで、任意の値をtrueまたはfalseの真偽値に変換可能
falsyな値がfalseに変換され、それ以外の値はtrueへと変換される
### 数値等→文字列
Stringコンストラクタ関数を使うことで、真偽値、数値、文字列、undefined、null、シンボルのプリミティブ型の値を文字列に変換可能
配列・オブジェクトの変換に対してはより適切なメソッドがあるのでそちらを使うべき(join/JSON.stringfy)
### 文字列→数値
Numberコンストラクタ関数:文字列から数値へ明示的に変換
Number.parseInt(文字列, 基数):文字列から整数を取り出して基数として変換
```javascript
// ユーザー入力を文字列として受け取る
const input = window.prompt("数字を入力してください", "42");
// 文字列を数値に変換する
const num = Number(input);
console.log(typeof num); // => "number"
console.log(num); // 入力された文字列を数値に変換したもの

// "1"をパースして10進数として取り出す
console.log(Number.parseInt("1", 10)); // => 1
// 余計な文字は無視してパースした結果を返す
console.log(Number.parseInt("42px", 10)); // => 42
console.log(Number.parseInt("10.5", 10)); // => 10
// 文字列をパースして浮動小数点数として取り出す
console.log(Number.parseFloat("1")); // => 1
console.log(Number.parseFloat("42.5px")); // => 42.5
console.log(Number.parseFloat("10.5")); // => 10.5
```

* 数字以外の文字列を渡すとNaNを返す
→任意の値から数値へ変換したい場合はNaNになってしまった場合の処理を記述する必要あり
### NaNについて
* NaNは何と演算しても結果はNaNになる
* Number型の一種
* 自分自身と一致しない→この特徴を利用してNaNであるかの判定可能

### 空文字列かどうかを判定する
空文字列とは「String型で文字長が0の値」であると定義することで判定可能
```javascript
// 空文字列かどうかを判定
function isEmptyString(str) {
    // String型でlengthが0の値の場合はtrueを返す
    return typeof str === "string" && str.length === 0;
}
console.log(isEmptyString("")); // => true
// falsyな値でも正しく判定できる
console.log(isEmptyString(0)); // => false
console.log(isEmptyString()); // => false
```

