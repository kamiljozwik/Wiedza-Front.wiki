## Generators
Generatory to funkcje, które uruchomić, wstrzymać, wznowić w dowolnym momencie - nie musimy wykonywać całej funkcji w wywołaniu od początku do końca. Generatory zapisujemy jako `function* nazwa(){}`.
Gdy wywołamy ten generator `nazwa()`, nie uruchamiamy kodu zapisanego w ciele funkcji, a jedynie "ustawiamy"generator w stan gotowości. Takie wywołanie zwraca nam interator, który możemy przechowywać w zmiennej np. `var myGen = nazwa()`. Od teraz nasza zmienna myGen posiada property `next`, dzięki której możemy iterować w naszym generatorze `myGen.next()`. Po wywołaniu tej komendy, wykona się kod w ciele naszej funkcji. 

Jeżeli chcemy gdzieś w ciele funkcji zatrzymać jej wykonywanie, możemy zastosować słowo `yield`. Teraz `myGen.next()` wykona kod tylko do pierwszego spotkanego słowa `yield` (note: kod jest wykonywane w wierszach od prawej do lewej). Żeby wykonać dalszą część kodu, trzeba znowu wywołać `myGen.next()`. 

`Yield` można nam również zwracać wartości z generatora w dowolnym momencie wykonywania generatora. Przykładowy generator:
``` javascript
function* gen(){
  yield "pear";
  yield "banana";
}

var myGen = gen();
console.log(myGen.next());  
```
Wywołanie tego snippetu spowoduje, że dostaniemy w konsoli obiekt o parametrach `value: "pear", done: false`. 
W ten sposób zwróciliśmy wartość z wykonywanej, ale jeszcze nie skończonej funkcji.

Możemy za pomocą `.next()` przekazywać wartości do generatora:
``` javascript
function* gen(){
  var x = yield "pear";
  var y = yield "banana";
  var z = yield "apple";
  return x + y + z;
}

var myGen = gen();
console.log(myGen.next());  // nie ma sensu tutaj podawać argumentu, bo kod wykonując się od prawej do lewej, w pierwszym wierszu nie trafi na żadną zmienną
console.log(myGen.next(10)); // przypisanie dla zmiennej x wartości 10
console.log(myGen.next(5));  // przypisanie dla zmiennej y wartości 5
console.log(myGen.next(3));  // przypisanie dla zmiennej z wartości 3. Po tym wywołaniu wykonamy całą naszą funkcję
```
Ostatni `console.log` wyświetli nam obiekt: `value: 18, done: true`. Trzy poprzednie wyświetlą jako value nazwę owoca oraz `done: false`.
