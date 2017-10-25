## Installing:
* https://www.meteor.com/

`meteor create nazwaProjektu` - Stworzenie projektu. Wewnątrz folderu projektu polecenie `meteor npm install` zainstaluje dependencies, natomiast polecenie `meteor` uruchomi nasz dev server.

Dependencies to install to run react: `react` and `react-dom`.

## Meteor
Wewnątrz każdego projektu Meteor, mamy folder *client*. To co tam się znajduje zostanie zawsze wykonane zaraz po otworzeniu strony na dev-serwerze. Od razu też wykonana się skrypt .js (główny plik nazywamy main.js, wewnątrz niego importujemy (albo tworzymy bezpośrednio w tym pliku) główny komponent Reactowy `App` i montujemy za pomocą *ReactDOM*), więc, aby go wykonać po załadowaniu całego HTML na stronie, możemy skorzystać z metody `Meteor.startup()`. Jako argument podajemy funkcję, którą chcemy wykonać po załadowaniu HTML, np. `ReactDOM.render()`.

Kolejny ważny folder to *import*. Ten folder jest "współdzielony" przez folder *client* oraz folder *server*. Zawartość tego folderu (skryptu .js) wykonają się przed wykonaniem skryptów w folderze *client* oraz *server*. Dobre miejsce to make aplication setups and declare initial values. W tym folderze również definiujemy kolekcje (Colections) dla MongoDB.

Folder *server* - wszystko co zapisane tutaj będzie wykonywało się na serwerze, a nie w przeglądarce. Np. obsługa bazy danych. Dla tego m.in. wszystkie `console.log` będą wyświetlać się w oknie terminala zamiast w przeglądarce.

## Publications
Wszystkie dane z bazy danych w meteor przesyłane są na zasadzie subscription-publication. Server publikuje pewne dane, które są dostępne dla FrontEnd (React). React subskrybuje publikacje, dostępne na back-endzie. **Publications and Subscribtions działa tylko do odczytywania danych (HTTP GET)**

Domyślnie, meteor zwraca nam wszystkie dane, gdy robimy zapytanie do bazy danych. Żeby tego uniknąć i tylko pobierać małe ilości danych z bazy danych, w folderze z naszym projektem możemy uruchomić komendę `meteor remove autopublish`.

*Publications* definiujemy na serverze (w folderze server). Przykładowa, najprostsza definicja publication dla dowolnej kolekcji MongoDB (limit 20 rekordów):
``` javascript
Meteor.publish('nazwaPublikacji', function() {
    return nazwaPublikacji.find({}, { limit: 20 }); // nie zwracamy od razu 20 rekordów, tylko ustwiamy w tym miejscu tzw. 'kursor', który wie, że ma zwrócić 20 rekordów. Wykonanie tylko tego kodu nie zwróci nam nic z bazy danych. Musimy do niego zrobić subskrypcję po stronie React.
  });
```

## Subscribtions
Subscribtions są dostępne po stronie clienta (React, folder *client*). Subscription mają dostęp do Publications. 
Żeby łatwiej było pracować z tym podejściem w React, instalujemy dwa moduły:
* `react-addons-pure-render-mixin`- poprzez npm install
* `react-meteor-data` - wykonując polecenie w terminalu `meteor add react-meteor-data`.

`react-meteor-data` tworzy dla nas *container*, który pozwala nam na przekazanie nowych danych (update danych) do komponentu react'a (it injects data from collections into React component), gdy zmieni się subscrition. Innymi słowy, obserwujemy wybraną przez nas kolekcję MongoDB i gdy ta kolekcja się zmieni (coś w niej się zmieni), przekazujemy wszystkie pobrane rekordy do komponentu React i robimy re-render.

W komponencie tworzymy container. Przykład gdy nasza kolekcja nazywa się Employees:
``` javascript
import { createContainer } from 'meteor/react-meteor-data';
import { Employees } from '../../imports/collections/employees';

// createContainer eksportujemy domyślnie:
export default createContainer(() => {
  // first step - set up subscription
  Meteor.subscribe('employees');
  // Meteor.subscribe('otherEmployees');   // możemy podać kilka subskrypcji

  // second step - return an object.  Whatever we return will be sent to EmployeeList as props 
  return { employees: Employees.find({}).fetch() };  // samo .find({}) tworzy tylko 'cursor', dopiero .fetch() powoduje, że możemy pobrać dane.
}, EmployeeList);  // teraz w naszym komponencie pod props.employees mamy tablicę obiektów employee.
```
`createContainer(() => {}, EmployeeList` - do fat arrow function można przekazać jako parametr `props`, wtedy będziemy mieli dostęp do props'ów komponentu wewnątrz funkcji `createContainer`:
`createContainer((props) => {}, EmployeeList`

Nie musimy podawać pierwszego kroku - czyli subskrypcji. Możemy od razu podać `return` i od razu "obserwować" Kolekcję MongoDB i wynik przechowywać w propsach komponentu. `createContainer` jest Higher Order Componentem okalajcym nasz Reactowy komponent, w którym chcemy mieć dane z Kolekcji MongoDB.

## Collections
Kolekcje tworzymy w folderze `imports`. Collection is an array of objects. Są to kolekcje MongoDB.

## Bootstrap i CSS
Aby dodać bootstrap do projektu Meteor, musimy wykonać komendę w terminalu `meteor add twbs:bootstrap@3.3.6` - tutaj pokazane jak podać dokładną wersję bootsrapa, której chcemy użyć. To wszystko co musimy zrobić, żeby mieć bootstrapa w naszym projekcie. Nie dodajemy nic w HTML.

Jeżeli chcemy dodać własny CSS, wystarczy, że stworzymy folder o nazwie *style* wewnątrz folderu *client* i każdy CSS który tam się znajdzie, będzie dodany do projektu.

## Updating Subscription
Gdy w naszym komponencie mamy ustawioną subskrypcję na wybraną przez nas publication z front-end, możemy podać dodatkowe argumenty do metody `subscribe`:
``` javascript
export default createContainer(() => {
  // first step - set up subscription
  Meteor.subscribe('employees', argument);

  // second step .....
```
Te argumenty zostaną przekazane do publication na back-endzie:
``` javascript
Meteor.publish('employees', function(argument) {
    return Employees.find({}, { limit: argument });
  });
```

Możemy naszą subskrypcję przypiąc do click-eventu, wtedy będziemy pobierać dane po kliknięciu w przycisk. 
``` javascript 
<button onClick={() => Meteor.subscribe('employees', argument) }>Update<button>
``` 

Po kliknięciu nie pobieramy od nowa wszystkich danych, tylko aktualizujemy subskrypcję. Lepiej jednak obsługiwać to w clik handlerze. Nie chcemy re-renderować komponentu, gdy zmieni się stan komponentu, re-renderujemy, gdy pobierzemy dodatkowe dane, więc nie musimy trzymać stanu (np. ilości do tej pory pobranych danych w component state), tylko np. inkrementować jakąś zmienną w funkcji `componentWillMount()`

## How Meteor Saves Data 
**By Default (nie najlepsza opcja):**

Domyślnie, za każdym razem gdy chcemy dodać nowy rekord do bazy danych (do Collection), Meteor uruchamia dwa zadania:
* Zapisanie danych w lokalnej wersji Colection - `collection.insert` (container obserwuje tą kolekcję i re-renderuje komponenty, gdy to się zmieni)
* Równocześnie w tym samym momencie dane wysyłane są do Front-end i tam rekord zapisywany jest w bazie danych, bez żadnej weryfikacji poprawności danych, bez autoryzacji, itp. Najszybsza i najłatwiejsza metoda. 

**Lepsze podejście (z zabezpieczeniami)**

W pierwszej kolejności usuwamy *package* `insecure` który jest domyślnie dostarczony z Meteor i pozwala każdemu na zapisywanie i usuwanie danych z bazy danych poprzez terminal: `meteor remove insecure`. Teraz nikt nie może wykonywać operacji na kolekcjach w bazie danych.

W celu bezpiecznego korzystania z bazy danych korzystamy z tzw. _**Metor methods**_ - czyli funkcji, która uruchamia fragment kodu w bezpieczny sposób (aby np. zaktualizaować rekordy w naszej collection). Protected functions that are executed on both the client and server. Korzystając z Meteor methods, gdy użytkownik chce zapisać dane, znowu uruchamiane są jednocześnie dwa wątki:
* Meteor method uruchamiany jest po stronie klienta i dodaje rekord do lokalnej wersji collection (po stronie klienta) i zostaje on renderowany w komponencie React.
* w tym samy czasie Meteor method uruchamiany jest na serwerze, tam następuje weryfikacja rekordu, jeżeli jest w porządku, jest zapisywany do bazy danych i wysyłane jest potwierdzenie do clienta, że wszystko jest w porządku. Jeżeli rekord został odrzucony, wysyłane jest powiadomienie, że rekord jest 'zły' i ten rekord wtedy zostaje usunięty również z collection po stronie klienta, nastąpi re-render i rekord już nie będzie widoczny.

Szkielet meteor metod (napisany wewnątrz `./imports/collections/links.js` - zakładamy, że nasza kolekcja nazywa się `links`):
``` javascript
Meteor.methods({
  'links.insert': function(arg) { // nie używać arrow function
  // business logic przyjmująca argument 'arg'
  }
});
```
Przykład użycia *meteor method* w kolekcji. Ta *meteor method* tworzy nowy obiekt w kolekcji, czyli będziemy to mieli praktycznie zawsze w naszej aplikacji (kolekcji): https://gist.github.com/kamiljozwik/d9d89d1cc178e93ba00d8d5a9168c94e

Stworzyliśmy metodę o nazwie `links.insert` i używając tej nazwy możemy ją wywołać w dowolnym miejscu w naszej aplikacji. Wcześniej, plik który zawiera ten kod (oraz definicję kolekcji) należy zaimportować w *main.js* po stronie klienta oraz serwera, bo inaczej nigdy się nie wykona. Wywołanie tej metody w dowolnym komponencie:
``` javascript
 Meteor.call('links.insert', [arg], [(error, rVal) => {}]);  // możemy podać kilka argumentów
```
`Meteor.call` może opcjonalnie przyjmować argumenty (podajemy je po przecinku), natomiast ostatnim argumentem jest opcjonalna callback function, która wykonuje się, gdy wykonana się *Meteor method* i jako argumenty przyjmuje error (jeżeli takowy się pojawi) i wartość zwróconą z *Meteor method*.
Tak jak napisane wcześniej - wywołanie tej metody spowoduje akcje zarówno po stronie klienta jak i serwera.
### Walidacja danych
Aby wykonać walidację przed zapisem do bazy danych, używamy 'check' oraz 'Match', pochodzących z Meteor'a:

`import { check, Match } from 'meteor/check'`

Wykonujemy to wewnątrz funkcji zdefiniowanej w *metheor method*. Jeżeli walidacja ok - wtedy `check` nic nie zwraca, jeżeli nie jest ok - zwraca Error. `Check` posiada już kilka wbudowanych metod do walidacji, `Match` jest jedną z nich. Użycie `check`:
``` javascript
check(toCoSprawdzamy, Match.Where(toCoSprawdzamy => {/* nasza logika walidacji */})) 
```
używamy `Where`, gdy sami tworzymy funkcję walidacyjną - jeżeli ta funkcja zwróci 'true', wtedy `check` przyjmuje, że wszystko jest ok, jeżeli nasza funkcja zwróci 'false', wtedy `check` zwróci błąd. 

**Error handling**

Obsługę błędów w Meteor (błędów wyrzucanych przez `check`) możemy obsługiwać poprzez callback function, podaną jako trzeci argument w `Meteor.call()`. Przykładowe użycie w komponencie React:
``` javascript
    Meteor.call('links.insert', this.refs.link.value, (error) => {
      if (error) {
        this.setState({ error: 'Enter a valid URL' });
      } else {
        this.setState({ error: '' });
        this.refs.link.value = '';  // nasze pole input z poprzedniego przykładu (wskazane przez ref) zostanie wyczyszczone
      }
    });
```
Używamy `setState` żeby wykonać re-render komponentu.

## Middlewares with Meteor
Middleware są to funkcje, które są wykonywane na przychodzącym request do servera.
Żeby dodać middleware do Meteor po stronie backendu, musimy zaimportować w głównym pliku `main.js` servera WebApp:
``` javascript
import { WebApp } from 'meteor/webapp';
```
Podstawowa składnia middleware:
``` javascript
WebApp.connectHandlers.use(req => {  // req = przychodzący request
 // bussines logic for middleware
});
```
Możemy wcześniej napisać nasz middleware i podać referencję do tej funkcji jako argument dla use: `WebApp.connectHandlers.use(nazwaFunkcji)`

Jeżeli chcemy odczytać URL z którego przyszedł request, możemy użyć modułu `connect-route` z npm. Działa on bardzo podobnie do router w `Express`. Możemy odczytać to co jest po *slash* w URL (http://localhost:3000/JakisAdres) i na podstawie tego wykonać różne funkcje. Przykładowy middleware z `connect-route`:
``` javascript
import ConnectRoute from 'connect-route';

Meteor.publish(...);

const middleware = ConnectRoute(function(router) {
  router.get('/:token', (req, res, next) => {  // jeżeli będziemy mieli URL typu http://domena/cokolwiek, wtedy wykonamy callback z req, res, next jako parametrami. Jeżeli URL będzie  http://domena/cokolwiek/cosInnego, wtedy nie zadziała. Tylko jeden 'slash' musi być
    // business logic
  }); 
});
```
W callback będziemy mieli `req` z property `params: { token: 'cokolwiek'}`. "cokolwiek" oznacza tutaj adres po 'slashu'. 

Jeżeli chcemy zrobić inkrementacje jakiegoś elementu w bazie danych (np. mamy Collection z linkami i każdy link object posiada property 'clicks', która ma zliczać liczbę kliknięć), możemy to zrobić w następujący sposób:
``` javascript
const link = Links.findOne({ key: value });
Links.update(link, { $inc: { clicks: 1 }}); // Links=collection, link=znaleziony pojedynczy rekord, $inc = mongo modifier
```
Docs for mongo modifiers in Meteor:
* https://docs.meteor.com/api/collections.html#modifiers 

## Authentication with Meteor
Meteor posiada wbudowany system autentykacji - jedyne co musimy zrobić to napisać komponenty z polami do logowania. 
Żeby z tego skorzystać musimy dodać do Meteor dwa moduły: `meteor add accounts-ui accounts-password`.

Meteor posiada 'UI-rendering library' o nazwie *Blaze*, która w Meteorze posiada już zaimplementowaną logikę potrzebną do renderowania oraz poradzenia sobie z formularzem logowania. Musimy więc użyć tego razem z Reactem - który też de facto jest rendering library. Do tego celu możemy użyć react lifecycle methods: 
``` javascript
componentDidMount(){
  // Render the Blaze accounts form then find the div we just rendered in the 'render' method and place 
  // the Blaze accounts form in that div
}
``` 
oraz 
``` javascript
componentWillUnmount(){
// Go find the forms we created and destroy them we need to clean up those forms ourselves
}
```
Taki komponent powinien znaleźć się w oddzielnym pliku. Jak wygląda renderowanie formularza w komponencie pokazane w pliku:
* https://github.com/kamiljozwik/exampleProj_MeteorCasts/blob/091-authentication-ui-continued/markbin/client/components/accounts.js

Następnie importujemy to do nadrzędnego komponentu i umieszczamy w metodzie `render()` jak każdy inny komponent React.

Obecnie zalogowany użytkownik we wszystkich naszych *meteor methods* jest dostępny pod `this.userId`. Zakładając, że mamy Collection, którego rekordy mają property *ownerId* w którym zapisany jest id usera, który go stworzył, możemy stworzyć publication, która zwraca nam tylko rekordy obecnie zalogowanego użytkownika:
``` javascript
Meteor.publish('nazwaPublikacji', function() {
    return nazwaPublikacji.find({ownerId: this.userId}); 
  });
```
W komponentach React`a mamy informację o aktualnie zalogowanym użytkowniku używając:
``` javascript
Meteor.userId(),           // _id of logged in user
Meteor.user().username,  // username of logged in user
```