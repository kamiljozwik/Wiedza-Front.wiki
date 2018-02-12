### 1. Installation:
`npm install --save-dev eslint` a później poprzez komendy wybrać style AirBnB (opisane niżej), albo doinstalować ręcznie:

`npm install --save-dev eslint-config-airbnb eslint-plugin-import eslint-plugin-react eslint-plugin-jsx-a11y` [docs](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb)
### 2. AirBnB Rules:
[GitHub Page](https://github.com/airbnb/javascript)
W folderze _packages_ mamy wersję _base_, czyli dla czystego JS oraz wersję _nie-base_, czyli zawiera również Lint'y dla React'a. 

Type `eslint --init` -> Use a popular style guide -> AirBnB -> y -> JavaScript

W pliku `.eslintrc` podajemy `extends: "airbnb"`
### 3. Atom:
Packages required in Atom: `linter`, `linter-eslint`,`linter-ui-default`

### 4. VS Code:
Plugin: _ESLint_ by DirkBaeumer

### Info
Gdy podświetlimy błąd w IDE, zobaczymy w nawiasie okrągłym nazwę reguły, która powoduje ten błąd np. `(comma-dangle)` oraz w nawiasie kwadratowym info gdzie ta reguła się znajduje -> jeżeli będzie `[eslint]`, wtedy szukamy na [stronie z dokumentacją](https://eslint.org/docs/rules/) tej zasady (rule) i patrzymy jak możemy ją ustawić w pliku _.eslintrc_ definiując odpowiednio property _rules_. Możemy tam (zgodnie z dokumentacją danej zasady (rule)) podać tylko, czy dana reguła ma powodaować error, warning czy ma być wyłączona i nie być brana pod uwagę przez ESLint, ale może też byc bardziej dokładni i dla zasady ustawić _options_ (które znajdziemy w dokumentacji) i zamiast tylko decydować o error/warning/off, podać w tablicy dodatkowe opcje konfiguracyjne. Przykład dla `comma-dangle`:
``` javascript
{
// ....
"rules": {
   "comma-dangle": ["error", "never"] // nigdy nie możemy użyć przecinka po ostatnim property w obiekcie, jeżeli użyjemy, dostaniemy error
}
// ...
}
```
Jeżeli w nawiasie okrągłym będzie rule, który wygląda jak np: `(react/jsx-file-extension)`, wtedy jest to reguła z plugina (_eslint-plugin-react_ w tym przypadku), wtedy nie znajdziemy tej reguły na stronie z dokumentacją ESLint i musimy znaleźć dokumentację tego rula na jego stronie (najczęściej) na GitHubie. Przykładowo dla [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react), w sekcji _List of supported rules_ mamy reguły i tam jest wspomniana wcześniej reguła dla błędów z JSX (jsx-file-extension). W tym przypadku w dokumentacji zamiast stringów error, warning, off używane jest oznaczenie 0/1/2, gdzie:
* 0 = Off
* 1 = Warning
* 2 = Error

Wszystkie pluginy:
* [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react)
* [eslint-plugin-import](https://github.com/benmosher/eslint-plugin-import)
* [eslint-plugin-jsx-a11y](https://github.com/evcohen/eslint-plugin-jsx-a11y)


Przykład jak dostosować tą zasadę jest w pliku [Gist](https://gist.github.com/kamiljozwik/d360ca59a0a2ab98a69a8a024900af9e)

## Docs
* [ESLint Page](https://eslint.org/docs/user-guide/configuring)

## Mój plik .eslintrc:
* [Gist](https://gist.github.com/kamiljozwik/d360ca59a0a2ab98a69a8a024900af9e)