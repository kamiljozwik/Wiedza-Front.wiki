**Higher order component** (HOC) adds additional functionality or behaviour to regular (producing HTML) component. Można wykorzystać w przypadku, gdy mamy w naszej aplikacji wielokrotnie powtarzaną tą samą logikę, wtedy korzystając z *Higher order component* możemy nadać tą logikę wszystkim innym (albo większości) komponentom. 

W przypadku Redux, `Connect` jest to to HOC, który ma bezpośrednie połączenie z `Provider`, natomiast `Provider` posiada bezpośredni dostęp do `Redux Store`. Jeżeli coś się zmieni w `Redux Store`, wtedy informowany jest o tym `Provider` a on z kolei przekazują tą informację do wszystkich `Connect`. `Connect` jest już połączony z komponentem.

## Samodzielne tworzenie HOC
W przykładowym projekcie z udemy (Advanced React Redux), tworzony jest HOC, który sprawdza, czy użytkownik jest zalogowany, czy nie. Jeżeli jest zalogowany, wyświetlona zostanie treść tylko dla zalogowanych użytkowników. Wynikowy komponent jest rezultatem połączenia HOC, który sprawdza, czy użytkownik jest zalogowany oraz komponentu, który tylko renderuje HTML. 

W pliku tworzącym HOC eksportujemy funkcję, która jako argument przyjmuje komponent, który chcemy 'otoczyć' naszym HOC. W naszym przykładzie chcemy otoczyć komponent renderujący HTML. Ten właśnie komponent podamy jako argument. przy wywołaniu HOC. Przykładowa 'podstawowa' składnia takiego HOC. Poniższy kod jedynie wyrenderuje komponent, który podany jako argument dla HOC: 
``` javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';

export default function(ComposedComponent) {
  class Authentication extends Component {
    render() {
      return <ComposedComponent {...this.props} />  // {...this.props} - dzięki temu propsy będą w tym 'owiniętym' przez HOC komponencie
    }
  }
  return Authentication;
}
```
Jeżeli chcemy gdzieś w naszej aplikacji użyć naszego w/w HOC z innym komponentem, robimy to tak: 
``` javascript
import Authentication // nasz HOC
import Resource  // komponent który chcemy 'otoczyć' naszym HOC

const ComposedComponent = Authentication(Resource);  // wynikowy komponent. ComposedComponent is an instance of Authentication Component
<ComposedComponent /> // renderowanie wynikowego komponentu (jeżeli użyjemy kodu powyżej, komponent 'Resource' zostanie wyrenderowany bez żadnych zmian, ponieważ HOC tylko zwraca to co mu podany jako argument
``` 

### Rozwinięcie podstawowego HOC o dodatkowe funkcjonalnoci
Kod z poprzedniego paragrafu jest 'szkieletem' każdego HOC. Teraz dodajemy funkcjonalności w zależności od potrzeby.

Możemy wewnątrz naszego HOC użyć innego HOC, np. `connect` z react-redux, żeby dostać się do stanu aplikacji. Jeżeli w naszym HOC chcemy mieć dostęp do react-router, żeby programowo przekierować użytkownika pod wskazany *path*, możemy przed funkcją `render` użyć dostępnego w React *context*:
``` javascript
static contextTypes = {    // 'static' tworzy property dla aktualnej klasy, nie dla instancji z tej klasy, ale dla samej klasy.
      router: React.PropTypes.object
    }
```
od teraz będziemy mieli dostępny `router` jako object dostępny pod `this.context`, czyli np. `this.context.router.push('/')` przeniesie nas do ścieżki (path) `localhost:3000/`

Pełna wersja działającego HOC, który przekierowuje nas do `/` gdy nie jesteśmy zalogowani i pokazuje treść 'owiniętego komponentu' gdy jesteśmy zalogowani podstępny pod adresem:
* https://github.com/kamiljozwik/AdvancedReduxCode/blob/master/hoc/src/components/require_authentication.js

Z naszym HOC resources, moglibyśmy również użyć go tak jak używamy `connect` wewnątrz komponentu Resources eksportować komponent Resources jako `export default Authentication(Resources)`. Wcześniej trzeba zaimportować Authentication. 
W przykładzie 'owinięcie' jest robione w react-router, jako komponent, który ma się wyświetlić gdy jesteśmy w określonej ścieżce.