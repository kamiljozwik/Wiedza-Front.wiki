## Installing:
* https://www.meteor.com/

`meteor create nazwaProjektu` - Stworzenie projektu. Wewnątrz folderu projektu polecenie `meteor npm install` zainstaluje dependencies, natomiast polecenie `meteor` uruchomi nasz dev server.

Dependencies to install to run react: `react` and `react-dom`.

## Meteor
Wewnątrz każdego projektu Meteor, mamy folder *client*. To co tam się znajduje zostanie zawsze wykonane zaraz po otworzeniu strony na dev-serwerze. Od razu też wykonana się skrypt .js, więc, aby go wykonać po załadowaniu całego HTML na stronie, możemy skorzystać z metody `Meteor.startup()`. Jako argument podajemy funkcję, którą chcemy wykonać po załadowaniu HTML, np. `ReactDOM. render()`.

Kolejny ważny folder to *import*. Ten folder jest "współdzielony" przez folder *client* oraz folder *server*. Zawartość tego folderu (skryptu .js) wykonają się przed wykonaniem skryptów w folderze *client* oraz *server*. Dobre miejsce to make aplication setups and declare initial values.

Folder *server* - wszystko co zapisane tutaj będzie wykonywało się na serwerze, a nie w przeglądarce. Np. obsługa bazy danych. Dla tego m.in. wszystkie `console.log` będą wyświetlać się w oknie terminala zamiast w przeglądarce.

## Publications
Wszystkie dane z bazy danych w meteor przesyłane są na zasadzie subscription-publication. Server publikuje pewne dane, które są dostępne dla FrontEnd (React). React subskrybuje publikacje, dostępne na back-endzie.

Domyślnie, meteor zwraca nam wszystkie dane, gdy robimy zapytanie do bazy danych. Żeby tego uniknąć i tylko pobierać małe ilości danych z bazy danych, w folderze z naszym projektem możemy uruchomić komendę `meteor remove autopublish`.

*Publications* definiujemy na serverze (w folderze server). Przykładowa, najprostsza definicja publication dla dowolnej kolekcji MongoDB (limit 20 rekordów):
``` javascript
Meteor.publish('nazwaKolecji', function() {
    return nazwaKolecji.find({}, { limit: 20 }); // nie zwracamy od razu 20 rekordów, tylko ustwiamy w tym miejscu tzw. 'kursor', który wie, że ma zwrócić 20 rekordów. Wykonanie tylko tego kodu nie zwróci nam nic z bazy danych. Musimy do niego zrobić subskrypcję po stronie React.
  });
```

## Subscribtions
Subscribtions są dostępne po stronie clienta (React, folder *client*). Subscription mają dostęp do Publications. 
Żeby łatwiej było pracować z tym podejściem w React, instalujemy dwa moduły:
* `react-addons-pure-render-mixin`- poprzez npm install
* `react-meteor-data` - wykonując polecenie w terminalu `meteor add react-meteor-data`.

`react-meteor-data` tworzy dla nas *container*, który pozwala nam na przekazanie nowych danych (update danych) do komponentu react'a, gdy zmieni się subscrition. Innymi słowy, obserwujemy wybraną przez nas kolekcję MongoDB i gdy ta kolekcja się zmieni (coś w niej się zmieni), przekazujemy wszystkie pobrane rekordy do komponentu React i robimy re-render.

W komponencie tworzymy container. Przykład gdy nasza kolekcja nazywa się Employees:
``` javascript
import { createContainer } from 'meteor/react-meteor-data';
import { Employees } from '../../imports/collections/employees';

// createContainer eksportujemy domyślnie:
export default createContainer(() => {
  // set up subscription - first step
  Meteor.subscribe('employees');

  // return an object.  Whatever we return will be sent to EmployeeList as props - second step 
  return { employees: Employees.find({}).fetch() };  // samo .find({}) tworzy tylko 'cursor', dopiero .fetch() powoduje, że możemy pobrać dane.
}, EmployeeList);  // teraz w naszym komponencie pod props.employees mamy tablicę obiektów employee.