## Gdy Backend zwraca JWT (JSON Web Token)
Informację, czy jestesmy zalogowani możemy trzymać w Redux application state.

Logowanie wykonywane przez action creator (wywoływane w formularzu zbudowanym przy użyciu Redux-form). Jeżeli logowanie nieudane, pokaż error message. Jeżeli logowanie udane, wtedy dostajemy z backendu JWT i musimy wykonać następujące czynności:
* przekierować użytkownika na odpowiednią stronę
* zaktualizować stan aplikacji
* zapisać JWT 

