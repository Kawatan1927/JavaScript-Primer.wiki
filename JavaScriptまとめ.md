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

# 関数と宣言
## 関数の引数
### 呼び出し時の引数が少ないとき
：余った仮引数にundefinedを代入
```javascript
function echo(x) {
    return x;
}
console.log(echo()); // => undefined

function argumentsToArray(x, y) {
    return [x, y];
}
// 仮引数のxには1、yにはundefinedが入る
console.log(argumentsToArray(1)); // => [1, undefined]
```
### デフォルト引数
```javascript
function 関数名(仮引数1 = デフォルト値1, 仮引数2 = デフォルト値2) {

}
```
デフォルト引数が導入される以前はOR演算子を使ったデフォルト値の指定が行われていたがfalsyな値の処理がバグに繋がりやすいことから不適切  
Nullish coalescing演算子(??)を利用することでも、 OR演算子（||）の問題を避けつつデフォルト値を指定できる
### 呼び出し時の引数が多いとき
：あふれた引数は単純に無視
## 可変長引数
：固定した数ではなく任意の個数を受け取れること
### Rest parameters
：仮引数名の前に…をつけた仮引数  
　関数に渡された値が配列として代入される  
　通常の仮引数と組み合わせても定義することができ、その際は必ず末尾の仮引数として定義する必要がある。
### Spread構文
：配列の前に…をつけた構文  
　配列の値を展開したものが引数として渡される。
### arguments
：関数に渡された引数の値が全て入ったArray-likeなオブジェクト  
　配列のようにインデックスで要素へアクセスできるが、Arrayのメソッドは利用できない。  
Rest paramentersが利用できる環境ではargumentsを利用すべきではない。理由は以下の通り
* Arrow Functionでは利用できない（Arrow Functionについては後述）
* Array-likeオブジェクトであるため、Arrayのメソッドを利用できない
* 関数が可変長引数を受けつけるのかを仮引数だけを見て判断できない
## 関数の引数と分割代入
関数の引数においても分割代入が利用可能
* 配列の場合
```javascript
function print([first, second]) {
    console.log(first); // => 1
    console.log(second); // => 2
}
const array = [1, 2];
print(array);
```
* オブジェクトの場合
```javascript
// 第1引数のオブジェクトから`id`プロパティを変数`id`として定義する
function printUserId({ id }) {
    console.log(id); // => 42
}
const user = {
    id: 42
};
printUserId(user);
```
##関数はオブジェクト
：()をつけずに関数を呼び出せば、関数をオブジェクトとして参照可能  
　→変数へと代入したり、関数の引数として渡すことが可能(ファーストクラスファンクション)
```javascript
function fn() {
    console.log("fnが呼び出されました");
}
// 関数`fn`を`myFunc`変数に代入している
const myFunc = fn;
myFunc()
```
### 関数式
：最初から関数を値として定義し、変数へ代入している式のこと  
* functionキーワードを使った方法
```javascript
// 関数式
const 変数名 = function() {
    // 関数を呼び出したときの処理
    // ...
    return 関数の返り値;
};
```
* 関数名は省略可能(変数名で参照できるため)
* 関数名をつけることも可能だが、関数の中からしか呼び出せない  
　→これを利用して再帰的に関数を呼び出すことが可能
```javascript
// factorialは関数の外から呼び出せる名前
// innerFactは関数の外から呼び出せない名前
const factorial = function innerFact(n) {
    if (n === 0) {
        return 1;
    }
    // innerFactを再帰的に呼び出している
    return n * innerFact(n - 1);
};
console.log(factorial(3)); // => 6
```
* Arrow Functionを利用した方法
```javascript
// Arrow Functionを使った関数定義
const 変数名 = () => {
    // 関数を呼び出したときの処理
    // ...
    return 関数の返す値;
};
```
* functionキーワードに比べて短く書くことができる
* **関数の仮引数が1つのときは()を省略できる**
* **関数の処理が1つの式であるときはブロックとreturn文を省略できる**
```javascript
const fnA = x => x * x;
```
Arrow Function に関する特徴  
* 名前を付けることができない
* thisが静的に決定できる
* newできない
→できることできないことがはっきりしているので人による解釈や実装の違いが生まれにくい

## 同じ名前の関数宣言は上書きされる
：functionキーワードでの関数宣言とvarキーワードを使った関数式のとき、同じ名前で関数を宣言すると、後ろで宣言された関数によって上書きされる  
　→別々の名前で定義するか関数の内部で引数の値で処理を分岐する必要がある
## コールバック関数
：関数にその場で作った無名関数を関数の引数として渡すことが可能  
　引数として渡される関数のことをコールバック関数という  
　コールバック関数を引数として使う関数やメソッドは高階関数と呼ぶ
## メソッド
：オブジェクトのプロパティである関数  
　メソッドを呼び出す場合は関数呼び出しと同様にオブジェクト.メソッド名()と書くことで呼び出せる
```javascript
const obj = {
    method: function() {
        return "this is method";
    }
};
console.log(obj.method()); // => "this is method"
```
### メソッドの短縮記法
：メソッド名(){ /*メソッドの処理*/ } と書くことが可能
```javascript
const obj = {
    method() {
        return "this is method";
    }
};
console.log(obj.method()); // => "this is method"
```




