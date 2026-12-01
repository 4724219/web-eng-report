# 第9回 Webエンジニアリング演習 レポート
## 学籍番号
4724219
## Stateの一覧と役割
todos: 画面に表示するTODOの一覧データを保持する。新しいTODOの追加や、完了状態の切り替えによって更新される。
title: 入力フォームに現在入力されている文字列を保持する。文字入力のたびに更新され、TODOの追加後には空文字 `""` にリセットされる。

## 完了ボタンから画面更新まで
1. 子コンポーネントであるTodoItemの完了ボタンがクリックされると、Propsとして受け取ったonToggle(todo.id)が呼ばれる。
2. TodoListを経由して親コンポーネントであるAppが持つtoggleTodo(id)関数が実行される。
3. AppでsetTodosが呼ばれ、該当するIDのcompletedプロパティを反転させた新しい配列でtodosStateが更新される。
4. Stateの更新を検知したReactが再レンダリングを行い、更新後のtodosがPropsとしてTodoListTodoItemへ渡されて画面表示が更新される。

## 空白入力を防ぐコードと確認結果
function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
  event.preventDefault();

  const normalizedTitle: string = title.trim();
  if (normalizedTitle === "") {
    return;
  }

  const newTodo: Todo = {
    id: Date.now(),
    title: normalizedTitle,
    completed: false,
  };

  setTodos((current) => [...current, newTodo]);
  setTitle("");
}

空文字のまま送信: 一覧の件数は変わらず、追加されなかった。
半角スペース3文字を送信: 一覧の件数は変わらず、追加されなかった。
「 レポートを書く 」を送信: 前後の空白が取り除かれた「レポートを書く」として1件追加された。
「Reactを復習する」をEnterで送信: 1件追加され、入力欄が空に戻った。
追加したTODOの完了ボタン: クリックするたびに「完了にする」「未完了に戻す」の表示が切り替わった。


