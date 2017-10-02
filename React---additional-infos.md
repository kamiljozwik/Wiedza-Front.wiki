## Refs
Dzięki atrybutowi `ref` na elemencie wyprodukowanym przez React, możemy odwołać się bezpośredniego do niego bez potrzeby użycia jQurey, querySelectora albo event.target... Dostęp do tego elementu w naszym komponencie mamy poprzez `this.refs.refName`.
* Przykładowe użycie - dostęp do wpisanego tekstu w pole input formularza w metodzie obsługującej *submit*:
``` javascript
 handleSubmit(event) {
    event.preventDefault();
    console.log(this.refs.link.value);
  }
// ......
<form onSubmit={this.handleSubmit.bind(this)}>
        <div className="form-group">
          <input ref="link" className="form-control" />
        </div>
        <button className="btn btn-primary">Shorten!</button>
      </form>
```