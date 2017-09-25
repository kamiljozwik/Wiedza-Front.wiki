## Mocha i Chai - przygotowanie pliku z helperami do testowania
**Mocha** - Load tests, run them one by one, clean up after each.

**Chai** - Helpers for asserting certain properties about the test subject

### Plik **test_helper.js**, który ułatwi nam testowanie:
* https://github.com/kamiljozwik/AdvancedReduxCode/blob/master/testing/test/test_helper.js

Wyjaśnienie pliku:
* `jsdom` - javascript implementation of DOM and HTML for use with node.js. Symulujemy DOM tak, żeby mieć do niego dostęp z wiersza poleceń zamiast z przeglądarki.
* `TestUtils` - pochodzi z Reacta. Opisane w dokumentacji React'a. Tworzy instancję komponentu z jej klasy i umieszcza w symulowanym DOM stworzonym przez jsdom. `renderIntoDocument()` jako argument przyjmuje komponent.

Za każdym razem, gdy wywołamy `renderComponent` i podany jako argument klasę komponentu, wyrenderujemy nasz element wewnątrz dokumentu (jako fragment dokumentu) następnie użyjemy ReactDOM, żeby otrzymać reference do HTML, który produkuje komponent i to wszystko 'otaczamy' jQuery `$`, żeby móc używać `jQuery-chai`.

* `$.fn.simulate = function() {}` - każdy element, który stworzymy (znajdziemy) za pomocą jQuery będzie miał dostęp do funkcji `simulate`. (np. `$('div').simulate` )

## Składnia
Podstawowy syntax testu wygląda następująco:
``` javascript 
describe('NazwaGrupyTestowej', () => {

  beforeEach(() => {
    // kod wykonywany przed każdym testem
  });

  it('opis pojedynczego testu', () => {
    expect(component).to.have.class('comment-box'); // uogólnione założenie
  });

  it('opis kolejnego testu', () => {
    expect(component).to.have.class('comment-box');
  });
});

```
Jeżeli używamy pliku test_helper.js, wtedy `component`, który pojawia się w powyższej składni, należy zdefiniować (zakładając, że nasz komponent nazywa się *CommentBox*: 
``` javascript
import CommentBox from '../../src/components/comment_box';
...
component = renderComponent(CommentBox);
```
`component` jest wtedy fragmentem HTML, elementem na którym możemy dodawać po kropce kolejne *zapytania* jQuery / jQuery-chai.

Zalecane jest tworzenie pojedynczego pliku z testami dla jednego komponentu. Jeżeli chcemy sprawdzić, czy wewnątrz nadrzędnego komponentu wygenerował się inny komponent, możemy np. sprawdzić w pliku testowym dla nadrzędnego komponentu, czy DOM (zagnieżdżone komponenty) przez niego wyrenderowany posiada klasę, która występuje w podrzędnym komponencie.

Możemy zagnieżdżać `describe` wewnątrz innych `describe`, żeby wynik testu był bardziej czytelny.`beforeEach` w głównym `describe` wykona się również przed każdym `it` zagnieżdżonym w `describe`. Natomiast zagnieżdżony `beforeEach` wykona się tylko przed zagnieżdżonymi `it`, nie przed tymi, które są w parencie. Zagnieżdżony `it` wykona się w kolejności: parent `beforeEach` -> zagnieżdżony `beforeEach` -> `it` statement. 

## Biblioteka chai-jquery 
Możemy korzystać z wielu assertions, które już są dostępne w tej bibliotece. Mocno ułatwia tworzenie założeń, czyli tego co jest wykonywane w `expect`. jQuery tylko do testów, nie do produkcyjnej wersji aplikacji.
Jako, że jest to jQuery, możemy łatwo robić assertion dla elementów z DOM, np. czy element ma daną klasę albo atrybut, np.
``` javascript
it('has the correct class', () => {
    expect(component).to.have.class('comment-box');
    // expect(component.find('textarea')).to.exist; // inny przykład
  });
```
## Testowanie action creatorów
W przypadku action creatorów testujemy to co jest zwracane z action creatora, czyli `type` oraz `payload`. Przykładowa składnia:
``` javascript
import { saveComment } from '../../src/actions'; // importujemy action creatory

describe('actions', () => {
  describe('saveComment', () => {
    it('has the correct type', () => {     // really we are testing the actions that are returning from action creators - type and payload
      const action = saveComment();        // wywołanie i uruchomienie funkcji w action creatorze. Dzięki temu action creator zwróci type oraz payload
      expect(action.type).to.equal(SAVE_COMMENT);
    });

    it('has the correct payload', () => {
      const action = saveComment('new comment');
      expect(action.payload).to.equal('new comment');
    });
  });
});

```

## Testowanie reducera
Testujemy, czy zwrócony stan z reducer'a jest taki, jaki oczekujemy w zależności od `action.type` zwróconego przez action creator'a. Sprawdzamy też, czy w przypadku, gdy `action.type` jest dla nas nieznaną wartością, albo gdy jest puste, zwracamy jako stan pustą tablicę, czyli domyślny stan początkowy. Przykładowa składnia:
``` javascript 
import { expect } from '../test_helper';                     // nasze zdefiniowane helpery
import commentReducer from '../../src/reducers/comments';    // reducer
import { SAVE_COMMENT } from '../../src/actions/types';      // akceptowane typy

describe('Comments Reducer', () => {
  it('handles action with unknown type', () => {
    expect(commentReducer(undefined, {})).to.eql([]);    // (".to.eql([])" pochodzi z chai.js) sprawdzamy, czy wywołanie reducera z nieznanym nam action.type albo z pusty, action.type zwróci nam pustą tablicę. 
  });

  it('handles action of type SAVE_COMMENT', () => {
    const action = { type: SAVE_COMMENT, payload: 'new comment' };  
    expect(commentReducer([], action)).to.eql(['new comment']);
  });
});

``` 
`expect(commentReducer(undefined, {})).to.eql([]);` -> `undefined` oznacza, że przekazujemy nieznany stan, `{}`, oznacza, że przkazujemy pusty obiekt oznaczający brak action. Robimy to, żeby wewnątrz reducera `action.type` nie wyrzucił błędu mówiące, że action is 'undefined'

## LINKS
* chaijs http://chaijs.com/api/bdd/
* chai-jquery https://github.com/chaijs/chai-jquery 