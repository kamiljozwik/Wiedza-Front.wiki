## Installing:
* https://www.meteor.com/

`meteor create nazwaProjektu` - Stworzenie projektu. Wewnątrz folderu projektu polecenie `meteor npm install` zainstaluje dependencies, natomiast polecenie `meteor` uruchomi nasz dev server.

Dependencies to install to run react: `react` and `react-dom`.

## Meteor
Wewnątrz każdego projektu Meteor, mamy folder *client*. To co tam się znajduje zostanie zawsze wykonane zaraz po otworzeniu strony na dev-serwerze. Od razu też wykonana się skrypt .js, więc, aby go wykonać po załadowaniu całego HTML na stronie, możemy skorzystać z metody `Meteor.startup()`. Jako argument podajemy funkcję, którą chcemy wykonać po załadowaniu HTML, np. `ReactDOM. render()`.

Kolejny ważny folder to *import*. Ten folder jest "współdzielony" przez folder *client* oraz folder *server*. Zawartość tego folderu (skryptu .js) wykonają się przed wykonaniem skryptów w folderze *client* oraz *server*. Dobre miejsce to make aplication setups and declare initial values.

Folder *server* - wszystko co zapisane tutaj będzie wykonywało się na serwerze, a nie w przeglądarce. Np. obsługa bazy danych. Dla tego m.in. wszystkie `console.log` będą wyświetlać się w oknie terminala zamiast w przeglądarce.

