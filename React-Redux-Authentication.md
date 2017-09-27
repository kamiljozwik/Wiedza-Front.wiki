## Gdy Backend zwraca nam JWT (JSON Web Token)
Informację, czy jestesmy zalogowani możemy trzymać w Redux application state.

Logowanie wykonywane przez action creator (wywoływane w formularzu zbudowanym przy użyciu Redux-form). Jeżeli logowanie nieudane, pokaż error message. Jeżeli logowanie udane, wtedy dostajemy z backendu JWT i musimy wykonać następujące czynności (actions):
* przekierować użytkownika na odpowiednią stronę
* zaktualizować stan aplikacji
* zapisać JWT 

Wszystkie te czynności w pliku:
* https://github.com/kamiljozwik/AdvancedReduxCode/blob/master/auth/client/src/actions/index.js

**Programowe przekierowanie do określonej ścieżki:**
``` javascript 
import { browserHistory } from 'react-router';
...
browserHistory.push('/feature');  // przekierowanie do określonej ścieżki

```