Podstawowy syntax testu wygląda następująco:
``` javascript 
describe('NazwaGrupy', () => {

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

