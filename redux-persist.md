React通過redux-persist持久化資料儲存
redux-persist會將redux的store中的資料快取到瀏覽器的localStorage中

[redux-persist](https://github.com/rt2zz/redux-persist)
pancake-frontend/src/state/[index.ts](https://github.com/pancakeswap/pancake-frontend/blob/develop/src/state/index.ts)

pancake-frontend\src\state\index.ts
```js
import { persistStore } from 'redux-persist'
export const persistor = persistStore(store)
```

pancake-frontend\src\pages\_app.tsx

```js
import { PersistGate } from 'redux-persist/integration/react'
import { useStore, persistor } from 'state'
<PersistGate loading={null} persistor={persistor}>
   <App {...props} />
</PersistGate>
```


### commit [feat: redux-persist](https://github.com/JacobHsu/react-redux-ts/commit/584346d6c2cabfdffd5b001b2ecf52cb248e8115)

devTool> Application > Local Storage  
key | persist:primary
Value | {"counter":"{\"value\":0,\"status\":\"idle\"}","decrement":"{\"value\":0,\"status\":\"idle\"}","_persist":"{\"version\":-1,\"rehydrated\":true}"}

