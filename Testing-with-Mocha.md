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

## LINKS
chai-jquery https://github.com/chaijs/chai-jquery 