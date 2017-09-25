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
