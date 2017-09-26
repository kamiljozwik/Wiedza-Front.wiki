## Tworzenie middleware
Podstawowa składnia dla middleware:
``` javascript 
export default function({ dispatch }) {  // wywołujemy funkcję z parameterm dispatch - zawsze.
  return next => action => {  // zwracamy kolejną funkcję, którą wywołujemy z parameterm 'next' a następnie zwracamy kolejną funkcję wywoływaną z parameterm 'action' 
  console.log(action);  // tutaj umieszszamy logikę, która zostanie wykonany za każdym razem, gdy action creator zwróci nam akcję

  next(action);  // przechodzimy do kolejnego middleware po wykonaniu tego middleware
 }
}
```


Gdy stworzymy już nasz middleware, następnie dodajemy go w głównym pliku index.js do Reduxowego `Store`
```
import Async from './middlewares/async';
const createStoreWithMiddleware = applyMiddleware(Async)(createStore);
```
a następnie normalnie dodajemy `Provider` do naszej aplikacji React:
```
ReactDOM.render(
  <Provider store={createStoreWithMiddleware(reducers)}>
    <App />
  </Provider>
  , document.querySelector('.container'));
```
