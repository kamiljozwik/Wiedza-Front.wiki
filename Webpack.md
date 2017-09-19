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

**Wymagane kroki:** 
* install babel-core and babel-loader via npm: `npm install babel-core babel-loader --save-dev`
* install any presets we will be using to perform transformation: `npm install babel-preset-es2015 --save-dev`
* configure `webpack.config` to tell webpack to use babel to transform our code - sprawdź gist

## CSS loaders
Korzystamy z dwóch loaderów `css-loader`, który ładuje css do plików JavaScript, natomiast `style-loader` dodaje ten css do DOM. Instalujemy za pomocą `npm` jako dev dependency.

Możemy teraz mieć kilka plików css, każdy stylizujący inny komponent. W pliku `.js` każdego z tych komponentów importujemy  plik `.css`, który stylizuje treść generowaną przez ten plik `require(./css/header.css)` a następnie webpack umieści to wszystko w jednym pliku `bundle.js`.

## SASS loaders
Webpack potrafi przetłumaczyć SASS na CSS. 
Musimy zainstalować przez npm moduły `node-sass` oraz `sass-loader` jako dev-dependencies.

Teraz tworzymy style w SASS (rozszerzenie scss). W pliku `.js` importujemy poprzez `require` plik .scss. Webpack zamieni scss na css oraz wystylizuje elementy w DOM. 

## Webpack with React
Oprócz modułów wymienionych w "Babel loaders" instalujemy dodatkowo preset `babel-preset-react` z npm.
Dodatkowo oprócz modułu webpack, instalujemy również `webpack-dev-server`.
Stworzony gist, który zawiera kod dla pliku webpack.config.js, który działa z React. Plik od netninja.
* https://gist.github.com/iamshaunjp/a1c8fb653ddd5d27c3e38ab55e3c0a44

W pliku package.json, możemy dodać skrypt, który uruchomi nam webpack'a oraz webpack dev server, który będzie sam przeładowywał stronę, gdy zmiany zostaną zapisane. W obiekcie `script` dodajemy linię:
`"build": "webpack -d && webpack-dev-server --content-base src/ --inline --hot --port 1234"`
Teraz po wpisaniu `npm run build` w cmd, uruchomimy webpack z dev serverem.
W pliku HTML odnosimy się w `<script>` do pliku `bundle.js`