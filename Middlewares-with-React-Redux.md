Pełen kod middleware: https://github.com/kamiljozwik/AdvancedReduxCode/blob/master/middlewares/src/middlewares/async.js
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
Jeżeli chcemy sprawdzić, czy action zwrócona przez action creator jest Promisem, możemy sprawdzić, czy posiada property *then*:
``` javascript
if (!action.payload || !action.payload.then) { // jeżeli action nie posiada payload albo action nie jest promisem, nic nie rób z tą akcją, tylko przekaż ją do kolejnego middleware
      return next(action);
    }
```
Jeżeli mamy do czynienia z Promisem, wtedy dopinamy do niego `.then` i zwróconą wartość z promisa, przekazujemy dalej jako nowy *action*, który następnie znowu przechodzi przez wszystkie middleware, ale, że już nie jest promisem, więc middleware obsługujący promisy przepuści go dalej. 
``` javascript 
// Make sure the action's promise resolves
    action.payload
      .then(function(response) {
        // create a new action with the old type (action.type), but
        // replace the promise with the reponse data
        const newAction = { ...action, payload: response };
        dispatch(newAction);  // wysyłamy nową akcję znowu przez wszystkie middleware od początku
      });
```

## Dodanie middleware do Reduxa
Gdy stworzymy już nasz middleware, następnie dodajemy go w głównym pliku index.js do Reduxowego `Store`
``` javascript
import Async from './middlewares/async';
import Logger from './middlewares/loger';
const createStoreWithMiddleware = applyMiddleware(Async, Logger)(createStore);
```
a następnie normalnie dodajemy `Provider` do naszej aplikacji React:
``` javascript
ReactDOM.render(
  <Provider store={createStoreWithMiddleware(reducers)}>
    <App />
  </Provider>
  , document.querySelector('.container'));
```
