## エントリーファイル

webpackのエントリーポイントになるファイル
メインコンポーネントをレンダーするだけ。

```javascript
ReactDOM.render(
  <App />,
  document.getElementById("main-content")
);
```

## メインコンポーネント

コンポーネントはツリー構造になっていて、
全てのデータはルートコンポーネントからサブのコンポーネントに渡るようにする。

メインコンポーネントは Storeからデータをgetする。
storeのメソッドを使ってイベントリスナを登録し、イベントが発生した際にコンポーネントのStateが更新されるようにする。

## コンポーネント

イベントが発生した際に、Actionのメソッドにイベントに関する情報を渡してを呼び出す。

## ActionCreator

コンポーネントから呼び出され、DispatcherのdispatchメソッドにActionを渡して呼び出す。

## Action

dispatchメソッドの引数。
Actionのタイプを表すActionType属性と、Actionに関する情報を保持する。
ActionTypeの値は定数として定義されたものを使う。

## Dispatcher

Dispatcherはdispatchメソッドとregisterを持つ。
fluxで提供されているクラスをそのまま用いる。

```javascript
import { Dispatcher } from 'flux';

export default new Dispatcher();
```

registerメソッドはdispatchされたActionを処理する関数を登録する関数。
registerメソッドの引数となる関数はActionを引数にとり、
storeが保持するデータを変更し、イベントをemitする。
emitすることでコンポーネントが登録したイベントリスナが実行され、
コンポーネントのstateが変わり、viewが更新される。

## Store

* データの保持
* getterの提供
* イベントリスナの登録メソッドの提供
* イベントのemitメソッドの提供

## ディレクトリ構成

https://github.com/facebook/flux/tree/master/examples/flux-todomvc/js

```
actions/
components/
constants/
dispatcher/
stores/
app.js
```