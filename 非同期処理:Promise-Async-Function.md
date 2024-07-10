# 非同期処理:Promise/Async Function
## 同期処理
：コードを順番に処理していき、ひとつの処理が終わるまで次の処理を行わない処理のこと。  
　JavaScriptは基本的にブラウザのメインスレッドで実行されるため、JavaScriptの処理で専有されると表示が更新されなくなり、フリーズしたようになる  
## 非同期処理
：コードを順番に処理しながらも、ひとつの非同期処理が終わるのを待たずに次の処理を評価する処理のこと。  

代表的な関数：setTimeout関数  
setTimeout(コールバック関数, delay);  
：delayミリ秒後に、コールバック関数を呼び出すようにタイマーへ登録する非同期処理
```javascript
function taskA() {
    console.log("タスクAを実行 at " + Date.now());
}
function taskB() {
    console.log("タスクBを実行 at " + Date.now());
}
function taskAsync() {
    console.log("非同期のタスクを実行 at " + Date.now());
}

taskA();
setTimeout(() => {taskAsync();}, 1000);
taskB();
```
## 非同期処理はメインスレッドで実行される
JavaScriptでは一部の例外を除き非同期処理が処理を一定の単位ごとに分けて処理を切り替えながら実行する並行処理（Concurrent）として扱われる。  
→JavaScriptの大部分の非同期処理は非同期的なタイミングで実行される処理であると理解しておく必要がある
## 非同期処理と例外処理
非同期処理は処理の流れが異なることから例外処理にも大きな影響を与える

