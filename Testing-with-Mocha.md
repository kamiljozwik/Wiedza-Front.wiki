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
Zalecane jest tworzenie pojedynczego pliku z testami dla jednego komponentu. 