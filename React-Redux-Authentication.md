# Gdy Backend zwraca nam JWT (JSON Web Token)
## Sign in (Logowanie)
Informację, czy jestesmy zalogowani możemy trzymać w Redux application state.

Logowanie wykonywane przez action creator (wywoływane w formularzu zbudowanym przy użyciu Redux-form). Jeżeli logowanie nieudane, pokaż error message. Jeżeli logowanie udane, wtedy dostajemy z backendu JWT i musimy wykonać następujące czynności (actions):
* przekierować użytkownika na odpowiednią stronę
* zaktualizować stan aplikacji
* zapisać JWT 

Wszystkie te czynności w pliku (funkcja *signinUser*):
* https://github.com/kamiljozwik/AdvancedReduxCode/blob/master/auth/client/src/actions/index.js

**Programowe przekierowanie do określonej ścieżki:**
``` javascript 
import { browserHistory } from 'react-router';
...
browserHistory.push('/feature');  // przekierowanie do określonej ścieżki
```
**Zaktualizowanie stanu aplikacji:**

`dispatch({ type: AUTH_USER });`

Gdy dostaniemy odpowiedź z backendu, że jesteśmy poprawnie zalogowani (czyli np. otrzymamy JWT) zwracamy *action* z odpowiednio ustawionym polem `type` a następnie w reducerze, gdy zobaczymy type `AUTH_USER`, dokonujemy zmiany (aktualizacji) naszego stanu. Dokładnie rzecz biorąc, ustawiamy property `authenticated` na `true` i przepisujemy wszystko inne z aktualnego stanu `...state`:
``` javascript
case AUTH_USER:
      return { ...state, error: '', authenticated: true };
```
**Zapisanie JWT:**

Możemy zapisać JWT w *local storage* naszej przeglądarki. Dzięki temu, gdy robimy kolejne zapytanie do API, możemy zawrzeć w nim zawsze JWT, a także JWT nie zostaje usunięty z *local storage* przy odświeżeniu strony, więc nie trzeba się logować ponownie gdy wrócimy do naszej przeglądarki po jakimś czasie.

*Local storage* is not shared between domains. It is unique to a domain. Facebook.com nie będzie miał dostępu do JWT trzymanych w *local storage* dla google.com.

`localStorage.setItem('token', response.data.token);` - 'token' to wybrana przez nas nazwa tego co chcemy zapisać, następnie dane, które chcemy zapisać. `localStorage.setItem` to metoda dostępna w przeglądarce, nie trzeba nic importować.

`localStorage.getItem('token')` pobierze nam tokena.

**Błędne logowanie - nieprawidłowy login bądź hasło**

Możemy w naszym stanie aplikacji mieć oprócz property *authenticated* także property *error*, którą będziemy zmieniać, gdy użytkownik poda złe dane do logowania. Action creator wtedy wysyła action z typem `AUTH_ERROR` a w naszym reducerze mamy kolejny `case`:
``` javascript
case AUTH_ERROR:
      return { ...state, error: action.payload };
```
W wybranym komponencie który ma dostęp do stanu aplikacji możemy wtedy renderować property *error*. W przykładzie z Udemy, to renderowanie jest wykonywane w komponencie *signin.js*

