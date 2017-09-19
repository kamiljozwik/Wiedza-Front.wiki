## Instalation
Instalacja modułu jako dev dependency:
`npm install webpack --save-dev`

## Bundling JS Files
Możemy wywołać uruchomienie webpacka z wiersza poleceń, tam wskazać mu plik `.js`, który w sobie posiada odwołania do innych plików, np. `var zmienna = require('./script-2)` oraz określić miejsce w którym ma powstać jeden plik `.js` zawierający cały kod JavaScript. Wywołanie polecenie z cmd (script-1.js zawiera w sobie odwołania do innych plików, bundle.js jest wynikowym plikiem):
`webpack script-1.js ./bundle.js`

## webpack.config
Zawiera całą konfigurację dla webpack. Wystarczy w przyszłości uruchomić z wiersza poleceń tylko `webpack` a webpack odczyta ustawienia z pliku config.
Kod znajduje się w gist pod nazwą - 'webpack.config.js'
* https://gist.github.com/kamiljozwik/0b951acf20f02c461dd00d119932c9ea#file-webpack-config-js

## Babel loaders
Transform ES2015 or JSX in vanilla JS

Wymagane kroki: 
* install babel-core and babel-loader via npm
* install any presets we will be using to perform transformation
* configure `webpack.config` to tell webpack to use babel to transform our code



