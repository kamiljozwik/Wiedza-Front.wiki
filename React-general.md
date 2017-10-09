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

## PropTypes
Od React'a w wersji 15.5 PropTypes przeniesiony do innej biblioteki:
* https://www.npmjs.com/package/prop-types

Import do komponentu:
``` javascript
import PropTypes from 'prop-types';
```
PropTypes sprawdza props'y w komponencie, czy są one odpowiedniego typu, np. string, number, itp. 

PropTypes exports a range of validators that can be used to make sure the data you receive is valid. When an invalid value is provided for a prop, a warning will be shown in the JavaScript console. For performance reasons, propTypes is only checked in development mode. Najprostsze użycie PropTypes:
``` javascript
import PropTypes from 'prop-types';

class Greeting extends React.Component {
  render() {
    return (
      <h1>Hello, {this.props.name}</h1>
    );
  }
}

Greeting.propTypes = {
  name: PropTypes.string
};
```
Lista wszystkich walidatorów znajduje się pod linkiem:
* https://reactjs.org/docs/typechecking-with-proptypes.html

You can define default values for your props by assigning to the special defaultProps property:
``` javascript
class Greeting extends React.Component {
  render() {
    return (
      <h1>Hello, {this.props.name}</h1>
    );
  }
}

// Specifies the default values for props:
Greeting.defaultProps = {
  name: 'Stranger'
};
```