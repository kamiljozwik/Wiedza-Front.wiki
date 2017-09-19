## Instalation
Instalacja modułu jako dev dependency:
`npm install webpack --save-dev`

## Bundling JS Files
Możemy wywołać uruchomienie webpacka z wiersza poleceń, tam wskazać mu plik `.js`, który w sobie posiada odwołania do innych plików, np. `var zmienna = require('./script-2)` oraz określić miejsce w którym ma powstać jeden plik `.js` zawierający cały kod JavaScript. Wywołanie polecenie z cmd (script-1.js zawiera w sobie odwołania do innych plików, bundle.js jest wynikowym plikiem):
`webpack script-1.js ./bundle.js`

## webpack.config
Zawiera całą konfigurację dla webpack. Wystarczy w przyszłości uruchomić z wiersza poleceń tylko `webpack`.
Kod znajduje się w gist pod nazwą - 'webpack.config.js'

