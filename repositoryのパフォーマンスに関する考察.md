https://qiita.com/jonakp/items/58c9c383473d02479ea7
のコードを拝借
```js
import React, { createContext, useState, useContext, useCallback } from 'react'
import './App.scss'

type TTexts = {
  component1: string,
  component2: string
}

type TTextsContext = {
  texts: TTexts,
  setTexts: React.Dispatch<React.SetStateAction<TTexts>>
}

const initialValue = {
  component1: 'Component1(use Context)',
  component2: 'Component2(use Context)',
}

const TextsContext = createContext({} as TTextsContext)

const App = () => {
  const [texts, setTexts] = useState(initialValue) // <- ①
  console.log('rendering App')

  return (
    <TextsContext.Provider value={{ texts, setTexts }}> {/* <- ①' */}

      <div className="App" >
        <div className="app-text">App Component</div>
        <Component1 />
        <Component2 />
        <Component3 />
      </div>
    </TextsContext.Provider>
  )
}

const Component1 = () => {
  const { texts, setTexts } = useContext(TextsContext) // <- ②

  console.log('rendering Component1')

  return (
    <div className="component1">
      {texts.component1}
      <button onClick={() => setTexts({ ...texts, component1: 'checked(use Context)' })}>Checked</button>
    </div>
  )
}

const Component2 = () => {
  const { texts, setTexts } = useContext(TextsContext) // <- ②

  console.log('rendering Component2')
  return (
    <div className="component2">
      {texts.component2}
      <button onClick={() => setTexts({ ...texts, component2: 'checked(use Context)' })}>Checked</button>
    </div>
  )
}

const Component3 = () => {
  const [text, setText] = useState({ component3: 'Component3(use LocalState)'})

  const onClick = useCallback(() => setText({ component3: 'checked(use LocalState)' }), [setText])

  console.log('rendering Component3')
  return (
    <div className="component3">
      {text.component3}
      <button onClick={onClick}>Checked</button>
    </div>
  )
}

export default App;
```

1. ①, ①' でContextに `texts` と `setTexts`の参照を渡す
2. ②で①で渡した参照を取得
3. `setTexts`を呼び出すと、`App`の`texts` stateが更新され、re-renderingされる

## 今回実装したTaskRepositoryの場合
https://github.com/oisikurumeronpan/recoil-sample/blob/9a09e89f6471bffdbba28123649ffb08ac784e7d/src/App.tsx#L1-L21
```ts
import React, { createContext } from 'react';
import './App.css';


import { RecoilRoot } from 'recoil';
import { ITaskRepository } from './repository/taskRepository/taskRepository';
import { MockTaskRepository } from './repository/taskRepository/mockTaskRepository';
import { TaskPage } from './pages/task';


export const RepositoryContext = createContext<ITaskRepository>(new MockTaskRepository());


function App() {
  return (
    <RepositoryContext.Provider value={new MockTaskRepository()}>
      <RecoilRoot>
        <TaskPage />
      </RecoilRoot>
    </RepositoryContext.Provider>
  );
}


export default App;
```

このコードでは、 `MockTaskRepository` への参照を `Context`に渡している。

`MockTaskRepository`から `App`のstateを変更できないので、re-renderingは起こらない。

そのため、 **GlobalなfunctionalなContextはパフォーマンスへの影響はない**と考えられる。