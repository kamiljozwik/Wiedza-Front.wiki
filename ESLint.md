### 1. Installation:
`npm install --save-dev eslint` a później poprzez komendy wybrać style AirBnB (opisane niżej), albo doinstalować ręcznie:

`npm install --save-dev eslint-config-airbnb eslint-plugin-import eslint-plugin-react eslint-plugin-jsx-a11y` [docs](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb)
### 2. AirBnB Rules:
[GitHub Page](https://github.com/airbnb/javascript)
W folderze _packages_ mamy wersję _base_, czyli dla czystego JS oraz wersję _nie-base_, czyli zawiera również Lint'y dla React'a. 

Type `eslint --init` -> Use a popular style guide -> AirBnB -> y -> JavaScript
### 3. Atom:
Packages required in Atom: `linter`, `linter-eslint`,`linter-ui-default`

### 4. VS Code:
Plugin: _ESLint_ by DirkBaeumer

## Docs
* [ESLint Page](https://eslint.org/docs/user-guide/configuring)


## Mój plik .eslintrc:
* [Gist](https://gist.github.com/kamiljozwik/d360ca59a0a2ab98a69a8a024900af9e)