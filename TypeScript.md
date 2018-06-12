# 1. Install
* http://www.typescriptlang.org/index.html#download-links - możemy instalować przez Node.js używając npm: `npm install -g typescript`

## Use
Plik musi mieć rozszerzenie _.ts_ aby był rozpoznawany jako TypeScript. Ten plik będzie przetłumaczony przez kompilator na JavaScript. Aby skopilować plik TypeScript o nazwie _script.ts_ do JavaScript używamy komendy `tsc script.ts`. Bez problemu możemy mieszać ze sobą w jednym pliku JS i TS.

Jeżeli chcemy kompilować wszystkie pliki _.ts_ znajdujące się w katalogu, możemy użyć komendy `tsc --init`. Stworzy nam się plik _tsconfig.json_. Trochę więcej o tym pliku w rozdziale o kompilatorze. Teraz wystarczy wpisać `tsc` i wszystkie pliki zostaną _.ts_ zostaną skompilowane do JS.

# 2. Using Types 
## Podstawowe Typy:
* **string**: `let myName = 'Max'` - TS automatycznie rozpozna, że ta zmienna ma typ _string_ i nie będziemy mogli np. zrobić czegoś takiego: `myName = 28`. Dostaniemy błąd podczas kompilacji. 
* **number**: może być integer, float, itp. Wszytko brane jako jako _number_
* **boolen**: true/false. Nie można używać _0/1_, tylko _true/false_

Jeżeli zadeklarujemy jakąś zmienną `let myAge;` i nie podany jej wartości, TS nada jej typ _any_ i możemy wtedy przypisywać jej różne wartości i typy jak w normalnym JS. Możemy jednak przypisać typ zmiennej podczas jej tworzenia używając dwukropka: `let myAge: number`. Teraz możemy przypisywać tylko numery.

## Arrays
Jeżeli zadeklarujemy tablicę zawierającą tylko stringi `let hobbies = ["Cooking", "Sports"]` wtedy nie możemy nadpisać tej tablicy nową tablicą zawierającą liczby: `hobbies = [100]` wyrzuci nam błąd przy kompilacji. Przy tworzeniu tablicy możemy zadeklarować jakiego typu elementy będzie zawierała: `let hobbies: any[] = ["Cooking", "Sports"]` deklaruje tablicę, której elementy mogą być każdego typu, ale `hobbies` musi być tablicą.

### Tuples
Tuples = array with mix types and limited number of items. Możemy zadeklarować, jakiego typu są poszczególne elementy w tablicy: `let address: [string, number] = ['Sabały', 12]`.  Zmienna `address` musi być teraz zawsze tablicą, której pierwszy element musi być stringiem a drugi liczbą. 

## Enums
Tworzymy enum: `enum Color {Gray, Green, Blue}`. Teraz możemy stworzyć zmienną o type _Color_ : `let myColor: Color = Color.Green`. Co ciekawe teraz gdy zrobimy `console.log(myColor)` to zobaczymy `1`, ponieważ elementy enum'a _Color_ dostają kolejne (0,1,2, ..) wartości liczbowe. Możemy jednak te liczby zmienić w enum'ie: `enum Color {Gray, Green=100, Blue}`. Ten sam `console.log` pokaże teraz `100`. `Color.Blue` otrzyma teraz wartość `101` - kolejny element bez bezpośrednio przypisanej wartości liczbowej, zawsze jest o jeden większy od tego, który jest przed nim i ma przypisaną wartość. 

## Any
Zmienna zadeklarowana o typie _any_ zachowuje się jak standardowa zmienna JS - może przybierać dowolne wartości. 

## Functions
W przypadku funkcji możemy zadeklarować typ zwracanej wartości: 
``` javascript
function returnMyName(): string {
    return myName;
{
```
Gdy nasza funkcja nic nie zwraca (no `return` statement), używamy _void_ jako deklarowany typ. Gdy napiszemy `function nazwaFunkcji(): void {...}` a nasza funkcja mimo wszystko co zwróci, mamy error przy kompilacji.

**Argumenty** - możemy zadeklarować jakiego typu argumenty nasza funkcja akceptuje: `function nazwaFunkcji(value1: number, value2: number): number {...}` - funkcja oczekuje jako argumentów liczb oraz zwracana wartość również musi być liczbą.


## Functions as types
Tworząc zmienną, możemy określić jakiego typu funkcję możemy do niej przypisać jako wartość (funkcje, nie wartości zwracane z funkcji, więc nazwę funkcji podajemy bez cudzysłowowa): `let myFunction: (val1: number, val2: number) => number`. Do zmiennej _myFunction_ możemy przypisać funkcję, która przyjmuje dwa argumenty o typie liczbowym i zwraca liczbę.
``` javascript
function multiply(value1: number, value2: number): number {
    return value1 * value2;
  }

let myFunction: (val1: number, val2: number) => number;

myFunction = multiply;
myFunction();
```
Powyższy kod nie wyrzuci błędu przy kompilacji. Oczywiście można używać też typu _void_. Nazwy argumentów nie mają znaczenia, tylko ich typy.

## Objects
Jeżeli zadeklarujemy obiekt np: `let userData = {name: 'Max', age: 27}`, wtedy TS automatycznie przypisuje do zmiennej userData typ _Object_ a także `zapamiętuje sobie`, że ten obiekt posiada properties _name_ o typie _String_ oraz _age_ o typie _Number_. Jeżeli będziemy chcieli zmieniać wartość tej zmiennej, musi ona teraz dokładnie mieć taki sam schemat - muszą być te same nazwy properties (keys) oraz ich wartości (value) muszą mieć typy takie same jak przy początkowej deklaracji. Gdy deklarujemy zmienną bez początkowych wartości: `let userData: {name: string, age: number}` -> to samo co na początku rozdziału. Ta zmienna musi być obiektem o properties _name_ oraz _age_.

## Custom Types with Type Aliases
Dzięki aliasowi nie musimy zawsze kopiować/wklejać tej samej definicji typu. Gdy jest bardziej rozbudowana dobrze użyć aliasu: `type Complex = {data: number[], output: (all: boolean) => number[]};` -> definicja typu. Użyciu typu: `let complexVar: Complex;`

## Union types
Używamy gdy chcemy określić, aby typ zmiennej był np. albo cyfrą, albo liczbą ale nie boolean, object, itp. Użycie `let myRealAge: number | string` - teraz ta zmienna może przyjmować wartość _27_ albo _"27"_

## Never
Używany jako typ dla funkcji. Tego typu używamy, gdy nasza funkcja nigdy niczego nie zwraca, np. wyrzuca błąd `throw new Error('msg')`. Nie mylić z _void_ - _void_ używamy wtedy, gdy nasza funkcja skończy działać i nic nie zwróci. _Never_ używamy gdy nasza funkcja nigdy nie skończyć działać, np. wyrzuci błąd. Może używać w miejscach, gdzie wiemy, że nasza funkcja (nasz kod) nigdy nie powinna 'dotrzeć', bo aplikacja się zawiesi, itp. 

## Nullable
Możemy określić, czy nasza zmienna może kiedykolwiek przyjąć wartość _null_, czy też nie. Jeżeli użyjemy tego typu, musimy w pliku tsconfig.json dodać w obiekcie `compilerOptions` property `"strictNullChecks": true`. Teraz, gdy jakaś zmienna ma wartość typu _string_, nie można do niej przypisać w trakcie wykonywania kodu wartości `null`. Jeżeli jednak chcemy, żeby jakaś zmienna mogła przyjmować wartość `null` (np. do resetowania jakiejś zmiennej) oraz wartości liczbowe, musimy użyć _union_ : `let variable: number | null`.

## Check types 
Jeżli chcemy sprawdzić typ zmiennej możemy użyć `typeof`. Nazwę typu zawsze umieszczmy w cudzysłowie `if (typeof nazwaZmiennej == "string") {}`.  

# 3. Compiler
Domyślnie nawet jeżeli mamy błąd w kodzie TypeScript, (np przypisanie wartości 25 do zmiennej o typie string) to kompilator skompiluje nam ten kod i wyrzuci plik JS. Możemy zmienić domyślne zachowanie kompilatora edytując plik _tsconfig.json_ i dodając linię `"noEmitOnError": true` w `CompilerOptions`. Teraz gdy mamy błąd w TS, nie zostanie wygenerowany plik JS.

## Plik konfiguracyjny

**sourceMap** - jesżeli `true`, wtedy przy kompilowaniu stworzy nam się dodatkowo plik nazwaPliku.js.map, który jest dostępny w przeglądarce i zawiera kod TS. Możemy w tym pliku również ustawiać breakpointy i debugować nasz kod TS (zamiast robić to w pliku JS, który de facto jest odczytywany przez przeglądarkę).

**noImplicitAny** - domyślnie, gdy stworzymy nową zmienną i nie nadamy jej typu, dostaje ona domyślnie typ _any_. Jeżeli _noImplicitAny_ ustawimy na _true_, wtedy nie będziemy mogli stworzyć zmiennej bez zadeklarowania jej typu. Typ _any_ również będziemy musieli wpisywać ręcznie. 

Na stronie [z dokumentacją](http://www.typescriptlang.org/docs/handbook/tsconfig-json.html) znajdują się inne opcje, które możemy ustawiać w pliku _tsconfig.json_.

# 4. TypeScript and ES6
[Na tej stronie](http://kangax.github.io/compat-table/es6/) można sprawdzić, które nowości z ES6 działają prawidłowo z TS. W TS możemy pisać używając składni ES6 a następnie jeżeli w pliku konfiguracyjnym mamy napisane, że chcemy jako wyjściowy plik mieć JS w wersji ES5, TS odpowiednio skompiluje kod ES6 do ES5. 

## Classess
Klasy w TS nieco różnią się od tych w ES6. W TS gdy tworzymy properties klasy nie musimy używać słowa _this_, nie musimy używać konstruktora (ale możemy, wtedy trzeba użyć słowa _this_), oraz możemy deklarować properties jako _public_ (domyślnie, dostęp do tego property z każdego miejsca), jako _private_ (dostępne tylko w klasie, nie może być odziedziczony) lub jako _protected_ (dostępne w klasie w której został zadeklarowany i w klasach które zostały stworzone przez inheritance `class XXX extends YYY`). W ES6 każda property jest _public_.
``` javascript
class Person {
    public name: string;  // nie musimy podawać słowa public, domyślnie jest public, ale można
    private type: string;
    protected age: number;

    constructor (name: string) {
      this.name = name  // it refers to name declared at the beginning of the class
}
  }
```
Mamy shorthand, który pozwala w klasie stworzyć property, nadać jej typ i ustawić jako parametr dla funkcji _contructor_:
``` javascript
class Person {
    constructor (public username: string) {
      // nie musimy podać this.username
  }
}
```
Dzięki słowu _public_, najpierw zostanie stworzona property username (tak jak jest ręcznie ustawiona property name w poprzednim przykładzie), następnie zostanie nadany jej typ string i jest użyta jako parametr konstruktora. Można te dwa podejścia (deklaracja ręczna i shorthand mieszać ze sobą):
``` javascript
class Person {
    public name: string;  // nie musimy podawać słowa public, domyślnie jest public, ale można
    private type: string;
    protected age: number;

    constructor (name: string, public username: string) {
      this.name = name
}
  }

const person = new Person("Maximilian", "Max");
```
Powyżej nowa instancja _person_ będzie miała dostęp do `person.name` oraz `person.username` (np. będziemy mogli zrobić console.log tych wartości), ale nie do `person.type` albo `person.age`, bo są _private_ lub _protected_. Tych możemy używać tylko wewnątrz definicji klasy (np. w metodach klasy, które będą _public_). Metody klasy też mogą być _private_ albo _protected_. 

**Inheritance** działa tak jak w ES6.

## Getters and Setters
Przykład getter and setter w TS:
``` javascript
class Plant {
    private _species: string = "Default";

    get species() {
      return this._species;
    }

    set species(value: string) {
      if (value.length > 3) {  // przypisz wartość, tylko jeżeli długość większa niż 3
         this._species = value;
      } else {
          this._species = "Default";
      }
    }
}

let plant = new Plant();
console.log(plant.species); // "Default"
plant.species = "AB";
console.log(plant.species); // "Default", bo długość < 3
plant.species = "Green Plant";
console.log(plant.species);  // "Green Plant"
```

## Static Properties and Methods in CLass
Jeżeli chcemy mieć dostęp do property klasy bez tworzenia jej instancji, możemy użyć słowa _static_. 
``` javascript
class Helpers {
    static PI: number = 3.14;
    static calcCircumference(diameter: number): number {
       return this.PI * diameter;
    }
}

console.log(2 * Helpers.PI); // będzie ok, gdyby nie było słowa static, wtedy nie możemy dostać się do property klasy, musimy stworzyć instancję i odczytywać z instancji. 
```

## Abstract Classes
Z tych klas nie można tworzyć instancji. Zawsze trzeba z niej tworzyć nową klasę przez dziedziczenie (`class XXX extends YYY`) i dopiero z tej nowej klasy możemy tworzyć instancje. Metody również mogą być abstrakcyjne
``` javascript 
abstract class Project {
    projectName: string = "Default";
    budget: number;

    abstract changeName(name: string): void;  // teraz nie podajemy ciała funkcji, tylko zwracany typ. 

    calcBudget() {
      return this.budget * 2;
    }
}

class ITProject extends Project {
    changeName(name:string): void {
      this.projectName = name;
    }
}
```
_abstract_ na klasie oznacza, że trzeba ją dziedziczyć, natomiast _abstract_ na metodzie oznacz, że trzeba w nowej, stworzonej przez dziedziczenie klasie, zaimplementować tą metodę (stworzyć dla niej logikę), ale trzeba użyć już podanych parametrów (w klasie abstrakcyjnej) oraz metoda musi zwracać już wcześniej określony typ. 

## Private constructors and singletons
Stosowane, gdy chcemy mieć tylko jedną instancję danej klasy. Wtedy przed _constructor_ stawiamy słowo _private_. Teraz nie można też tworzyć kolejnych klas przez użycie słowa `class XXX extends YYY`. Wszystko dlatego, że dzięki słowu _private_ przed konstruktorem, konstruktor jest dostępny tylko wewnątrz deklaracji klasy. 
Żeby stworzyć instancję używamy tego szablonu:
``` javascript 
class OnlyOne {
    private static instance: OnlyOne;

    private constructor(public name: string) {}

    static getInstance() {
       if (!OnlyOne.instane) {
          OnlyOne.instance = new OnlyOne('The Only One');
       }
       return OnlyOne.instance;
    }
}

let wrong = new OnlyOne('The only One'); // Kompilator wyrzuci błąd
let right = OnlyOne.getInstance(); // Zadziała OK
```

## Readonly
Jeżeli jakaś property jest _public_, wtedy możemy ją również nadpisać (np. _name_ z poprzedniego przykładu, możemy wywołać komendę `right.name = 'Something else'` i zmienimy tą property). Aby mieć pewność, że ta property będzie możliwa do zmiany (nadpisania) tylko w konstruktorze oraz, że będzie publiczna dostępna do odczytu, możemy użyć np. getter. Łatwiejszą metodą jest użycie _readonly_: 
``` javascript 
// ...
private constructor(public readonly name: string) {}
// ...
```
# 5. Namespaces and Modules
**Namespaces** - możliwość grupowania podobnych do siebie (logicznie, funkcjonalnie, itd.) funkcji oraz zmiennych. Używamy słowa kluczowego _namespace_
``` typescript
namespace MyMathOperations {
    const PI = 3.14; //dostępne tylko wewnątrz namespace, nie globalnie
    export function calculateCośTam(promien: number) {  // ważne - trzeba użyć 'export' 
      return PI * promien;
    }

    export function calculateCośInnego(promien: number, stalaC: number) {
      return promien * stalaC;
    }
}

console.log(MyMathOperations.calculateCośTam(10)); // zadziała OK
console.log(MyMathOperations.calculateCośInnego(10, 24));
```
_Namespace_ możemy mieć w kilku plikach, tzn. w różnych plikach _.ts_ mamy różne funkcje, ale w dalszym ciągu są one ze sobą powiązane na tyle, że mogą należeć do jednego _namespace_ (np. w jednym pliku operacje matematyczne dla okręgów a w drugim dla kwadratów, ale w dalszym ciągu są to operacje matematyczne, więc mogą należeć do tego samego _namespace_). Wtedy w każdym pliku używamy `namespace MyMathOperations {...}`, żeby te funkcje zgrupować, mimo, iż są w różnych plikach. 

Jeżeli chcemy te pliki zaimportować później do jednego pliku, robimy to następująco (/// to nie jest komentarz):
``` typescript 
/// <reference path="circleMath.ts" />
/// <reference path="rectangleMath.ts" />

console.log(MyMathOperations.calculateCośTam(10)); // zadziała OK. W importowanych plikach mamy zadeklarowany 'namespace'
console.log(MyMathOperations.calculateCośInnego(10, 24));
```
Następnie plik który zawiera importy kompilujemy komendą `tsc app.ts --outFile app.js`. _app.ts_ zawiera importy, _app.js_ to wynikowy plik JS, który będzie zawierał kod ze wszystkich plików _.ts_.

Możemy zagnieżdżać _namespace_. Zagnieżdżony _namespace_ musimy exportować 
``` typescript
namespace MyMath {
    export namespace abcDef {
       export function XYZ {...}
    }
  }
```
Do zagnieżdżonych _namespace_ dostajemy się "po kropce". 

**Modules** - działa jak w ES6. Przed każdą zmienną lub funkcją w różnych plikach możemy użyć słowa `export ...` a następnie zaimportować to w innym pliku `import {zmienna, funkcja} from "./path/file"`. Ale żeby taki sposób importowania zadziałał, musimy edytować plik `tsconfig.json`. Wewnątrz plik mamy `compilerOption.module = 'commonjs'`, czyli mówimy TS, żeby traktował moduły tak jak vanilla JS - czyli nie możemy importować nic z pliku do pliku. 

Lepszym sposobem jest zainstalowanie _module loadera_, który będzie potrafił importować moduły w trybie _commonjs_. Przykładem takiego loader'a jest [systemjs](https://github.com/systemjs/systemjs) - `npm install systemjs --save`. Postępujemy zgodnie z dokumentacją i w pliku HTML dodajemy odpowiednie tagi _<script>_ 

# 6. Interfaces
Nowe zagadnienie. Nie ma tego w czystym JavaScript - jest tylko w TypeScript. _Interface_ jest typem zmiennej, który mówi, że ta dana zmienna na pewno będzie go posiadała (np. ściśle określone property w obiekcie). Przykładowo:
``` javascript
function greet(person: {name: string}) { // użycie interfejsu - stwierdzamy, że argumentem tej funkcji będzie obiekt, który będzie posiadał property "name" o typie string. Może mieć też jakieś inne dodatkowe property, ale jedną z nich będzie "name" 
    console.log("Hello, " + person.name);
}

const person = {
    name: "Max",
    age: 27
};

greet(person);  //"Hello, Max"
```
Aby nie deklarować tego samego interfejsu w różnych funkcjach, możemy zadeklarować interfejs wcześniej, nazwać go i używać w wielu miejscach:
``` javascript
interface NamedPerson {
    name: string;
}
function greet(person: NamedPerson) { ... } // to samo co w przykładzie powyżej
function changeName(person: NamedPerson) { ... }
```
Uwaga - jeżeli podamy do funkcji z interfejsem obiekt bezpośrednio (bez wcześniejszego deklarowania go jako `const` lub `let`), dostaniemy błąd - bazując na przykładzie z góry: `greet({name: "Max", age: 27})` -> wyrzuci błąd mówiący, że _age_ nie jest zadeklarowana w interfejsie. Bezpośrednio podany _Object literal_ jest bardziej rygorystycznie sprawdzany, niż podanie zmiennej, która jest przypisane do obiektu `const person = {...}`.  Jeżeli jednak chcemy podawać obiekt bezpośrednio, możemy w deklaracji interfejsu podać opcjonalne property: 
``` javascript
interface NamedPerson {
    firstName: string;
    age?: number;  // 'age' jest teraz opcjonalnym property
}
```
Jeżeli wcześniej nie wiem jakie property będą nam potrzebne, możemy użyć specjalnej notacji: 
``` javascript
interface NamedPerson {
    firstName: string;
    age?: number;  // 'age' jest teraz opcjonalnym property
    [propName: string]: any; // [] nie jest tu tablicą, taka jest notacja TS - oznacza, że będą jakieś property jeszcze i nie wiemy jakie będą miały typy
}
```
**Metody:** w interfejsie możemy też deklarować metody:
``` javascript
interface NamedPerson {
    firstName: string;
    greet(lastName: string): void;
}
const person: NamedPerson = {
    firstName: "Max",
    age: 27,
    greet(lastName: string){
    console.log("Hi, I am " + this.firstName + ' ' + lastName); 
    }
};
person.greet("Nowak") // "Hi, I am Max Nowak" 
```
**Interfaces with classes**: Możemy stworzyć klasę bazującą na interfejsie. Wtedy w klasie implementujemy wszystkie property oraz metody, które są zadeklarowane w interfejsie (nie można w klasie oczywiście deklarować opcjonalnych rzeczy):
``` javascript
interface NamedPerson {
    firstName: string;
    greet(lastName: string): void;
}
class Person implements NamedPerson {
    firstName: string;
    greet(lastName: string) {
      console.log("Hi, I am " + this.firstName + ' ' + lastName); 
    };
}
const myPerson = new Person();
```
Możemy dodawać kolejne property do klasy, nie tylko te w interfejsie - w interfejsie tylko mówimy tylko, jakie są wymagane property.

**Function Types**: w interfejsie możemy również zadeklarować typ funckcji - czyli jakie argumenty są przyjmowane przez funkcję i co jest zwracane przez funkcję. 
``` javascript 
interface NowaFunkcja {
    (arg1: number, arg2: number): number;
}

let mojaNowaFunkcja: NowaFunkcja;
mojaNowaFunkcja = function(value1: number, value2: number) {
    return (value1 + value2) * 2
}

console.log(mojaNowaFunkcja(10, 20));  // = 60
```
**Interface inheritance:** podobnie jak w klasach, możemy _extends_ interfejsy: 
``` javascript
interface AgedPerson extends NamedPerson` {
    age: 27
}
```
Mamy to wszystko co w interfejsie _AgedPerson_ + nowo dopisane property lub metody.

# 7. Generic
Generic type - dzięki temu możemy dynamicznie definiować typy w TS. Możemy tworzyć ogólne (generic) funkcje, definiując argumenty funkcji jako `:any`, ale wtedy nigdy nie wiemy jakiego typu argument trafi do funkcji, np. 
``` javascript 
function echo(data: any) {
    return data;
}

console.log(echo("Max").length); // dostaniemy "3" 
console.log(echo(27).length); // "undefined", ponieważ liczby nie posiadają property "length"
```
Zamiast tego, możemy użyć _Generic_. Ta sama funkcja co wyżej stworzona przy użyciu _generic_:
``` javascript 
function betterEcho<T>(data: T) { // "T" jako skrót od "type", można użyć dowolnej nazwy, ale musi być wewnątrz "<>"
    return data;
}

console.log(betterEcho("Max").length); // dostaniemy "3" 
console.log(betterEcho<number>("Max")); // kompilator wyrzuci błąd, bo spodziewa się liczby (<number>) jako argumentu
console.log(betterEcho(27).length); // kompilator TS wyrzuci nam błąd, bo wie, że jako argument podana jest liczba, a ona nie ma property "length"
```
`<xxx>` - wewnątrz znaków mniejszości większości wstawiamy najczęściej _T_ jako skrót od _Type_, ale może tam być cokolwiek. W ten sposób tworzymy Generic Type, dzięki temu kompilator wie jaki argument jest podany dla funkcji oraz możemy dynamicznie przed każdym wywołaniem funkcji określać jakiego typu argumenty chcemy przyjąć w funkcji. 
**Build-in Generic:**  Array is generic type by default. Gdy chcemy mieć array złożoną tylko z samych wartości liczbowych, możemy to uzyskać stosując:
``` javascript
const testResults: Array<number> = [3, 3, 5];
testResults.push(1); // będzie OK
testResults.push("1"); // błąd kompilatora, bo tabliuca ma być tylko wypełniona liczbami
console.log(testResults); // [3,3,5,1]
```
Przykład kolejny _genric type_ i _array_:
``` javascript
function printAll<T>(args: T[]) { // Array of Generics. Wiemy, że chcemy tablicę, ale nie ważne (nie wiemy jeszcze) jakiego typu będą elementy tablicy 
    args.forEach((element) => console.log(element)); // możemy użyć .forEach, bo wiadomo, że będzie tablica
}

printAll<string>(["Apple", "Banana"]); // wskazujemy już jakiego typu muszą być elementy tablicy
```
**Generic Types:** Generic może być typem również dla zmiennych/stałych, nie tylko dla funkcji:
``` javascript
const echo2: <T>(data: T) => T = betterEcho; // stała echo2 może być funkcją, która przyjmuje jeden argument Generic i zwraca go. Z poprzedniego przykładu taką funkcją jest betterEcho, więc ta funkcja została przypisana do echo2.

console.log(echo2<string>("Something")); // "Something"
```
**Generic Class:** Generic możemy używać również z klasami. 
``` javascript 
class SimpleMath<T> {
    baseValue: T;
    multiplyValue: T;
    calculate(): number {
      return +this.baseValue * +this.multiplyValue; // ponieważ mamy Generic jako typ dla properties, TS wie, że mogą tam być np. stringi, więc nie będzie mógł wykonać mnożenia. Dlatego wstawienia znaków "+" da znać TS, że to będzie typ na którym można wykonać działania matematyczne (trochę takie oszukanie TS'a). Jeżeli nie wstawimy znaków "+", kompilator wyrzuci Error.
    }
}

const simpleMath = new SimpleMath();
simpleMath.baseValue = 10;
simpleMath.multiplyValue = 20;
console.log(simpleMath.calculate()); // 200
```
Mimo wszystko, gdy teraz po wartość `simpleMath.baseValue` wstawimy wartość tekstową, nie dostaniemy błędu kompilatora, tylko "NaN" w console.log'u. Możemy użyć `extends`, aby tego się pozbyć.
``` javascript 
class SimpleMath<T extends number | string> {  // teraz Generic może być liczbą bądź stringem. Jeżeli wpiszemy "20", będzie to rozpoznane jako liczba 20.
    baseValue: T;
    multiplyValue: T;
    calculate(): number {
      return +this.baseValue * +this.multiplyValue;
    }
}

const simpleMath = new SimpleMath<number>();  // możemy stworzyć klasę z <number> albo <string> tylko.
simpleMath.baseValue = 10;
simpleMath.multiplyValue = 20;
console.log(simpleMath.calculate()); // 200

const simpleMath = new SimpleMath<string>();
simpleMath.baseValue = "10";
simpleMath.multiplyValue = "20"; // ale jeżeli wpiszemy coś innego, np. "bla bla", to nie może zostać przetłumaczone na number, więc dostaniemy NaN
console.log(simpleMath.calculate()); // 200
```
**Multiple Generic Types:** Możemy użyć więcej niż jeden Generic w deklaracji klasy. Idąc dalej z poprzednim przykładem:
``` javascript 
class SimpleMath<T extends number | string, U extends number | string> {
    baseValue: T;
    multiplyValue: U;
    calculate(): number {
      return +this.baseValue * +this.multiplyValue;
    }
}

const simpleMath = new SimpleMath<string, number>();  // T jest stringem, U jest liczbą
simpleMath.baseValue = "10";  // musi być stringem
simpleMath.multiplyValue = 20;  // musi być liczbą
console.log(simpleMath.calculate()); // 200
```

# 7. Decorators
Experimental feature. Może się zmienić w przyszłych release'ach. Celowo pominięty.

# 8. Using JavaScript Libraries (like jQuery) with TypeScript
_Przykład z jQuery_: 
* instalujemy paczkę z npm tak jak przy zwykłym JS `npm --save install jquery`
* w pliku .ts importujemy jquery `import 'jQuery'`. TS będzie teraz szukał pliku jQuery.js w katalogu głównym. W celu poprawnego załadowania tej bibilioteki musimy posłużyć się _module loaderem_ SystemJS (wspominane było o nim wcześniej). W pliku html, w script-tagu dodajemy do konfiguracji property _map_
``` javascript
SystemJS.config ({
   map: {
      "jQuery": "node_modules/jquery/dist/jquery.min.js"
   },
   baseURL: '/',
   defaultJSExtensions: true
 });
 SystemJS.import('app.js')
```
Mimo wszystko dalej będziemy mieli błąd wyrzucany przez kompilator mówiący, że nie zna znaku `$`, gdy użyjemy jQuery. Musimy stworzyć _definition file_ który łączy ze sobą czysty JS i TS. Taki plik kończy się się rozszerzeniem `.d.ts`. Więcej można poczytać w dokumentacji TS szukając sekcji "Writing Declaration Files". Takie pliki są dość skomplikowane i dla dużych bibliotek jest to sporo pisania - jest to informacja jak by taki plik JS wyglądał, gdyby był napisany przy użyciu TS. Można jednak poszukać już gotowych rozwiązań. Najwięcej jest na GitHubie w repozytorium [DefinitelyTyped](http://www.github.com/DefinitelyTyped/DefinitelyTyped). 
Taki plik kopiujemy do katalogu gdzie jest nasza aplikacja (głównego katalogu) nazywamy go w przypadku jQuery _jquery.d.ts_ i TS już sam sobie go znajdzie. Nigdzie nie trzeba go importować. Teraz znak jQuery _$_ będzie rozpoznawany przez kompilator. 

**Inna opcja do tworzenia plików definicji - lepsza!**
Instalujemy globalnie package, który zamienia biblioteki JS na TS `npm install -g typings`. Teraz, gdy chcemy mieć plik definicji dla jQuery (taki sam jak wyżej ściągnięty z GitHub'a) uruchamiamy komendę `typings install dt~jquery --global --save`. _dt_ oznacza tutaj repozytorium DefinitelyTyped (to wspominane wcześniej z GitHub'a). _--global_, aby każdy plik w w naszym projekcie miał do niego dostęp, _--save_, aby stworzyć plik JSON z reference do tej paczki. Taki _package.json_ tylko dla plików definicji. Gdy przeniesiemy kod na inną maszynę uruchamiamy `typings install`, aby zainstalować wszystkie pliki tłumaczeń z wygenerowanego pliku _typings.json_.

### Update!
Wraz z TypeScript 2.0 pojawiła się nowa opcja - _build-in typing manager_. Cały czas korzystamy z tego samego repozytorium _DefinitelyTyped_, ale teraz gdy potrzebujemy pliku definicji (czyli bibliotekę JS przepisaną do TS), pobieramy go komendą `npm install --save-dev @types/jquery` (w przypadku jQuery). Teraz wszystko zapisywane w package.json, nawet pliki definicji. Nie ma dodatkowych JSON'ów, pliki _.d.ts_ zapisują się w folderze _node_modules_. Dużo czyściej i wygodniej niż przy użyciu _typings_.

# 9. TypeScript Workflows
### "tsc" and tsconfig.json file
`tsc -w` = watch mode. Obserwuje zmiany i rekompiluje pliki .ts. W pliku tsconfig.json mamy property _exclude_, która mówi nam jakich folderów mamy nie uwzględniać w kompilacji (najczęściej "node_modules"), ale możemy też zamiast "exclude" użyć property _files_, która z kolei mówi jakie pliki mamy wziąć pod uwagę podczas kompilacji. Pamiętać, aby umieścić folder `./typings/index.d.ts`, bo inaczej 3rd party libraries nie będą nam się tłumaczyły (jak np. jQuery). Jeżeli wskażemy w property _files_ tylko pliki _.ts_, wtedy również nie będzie brany pod uwagę plik tsconfig.json(!), więc wszelka konfiguracja tam zawarta również nie będzie brana pod uwagę. Wtedy wpisując komendę `tsc` musimy wstawiać flagi (np `tsc --sourceMap`). 

Jeżeli przeniesiemy plik tsconfig.JSON do innego folderu niż główny folder projektu (np. do folderu _configs_), wtedy musimy wpisać `tsc -p configs/tsconfig.json`.

### TypeScript with Webpack
Potrzebujemy loader'a _ts-loader_ `npm install --save-dev webpack ts-loader`. Gdy już mamy webpack i ts-loader, nie musimy używać SystemsJS do ładowania modułów - webpack zrobi to dla nas. W pliku HTML uruchamiamy _bundle.js_ który wypluje dla nas webpack `<script src="bundle.js"></script>`. W pliku _tsconfig.json_ nie potrzebujemy również property _exclude_ albo _files_ - wszystko to ustawiamy w Webpacku. Z property _compilerOptions_ możemy również usunąć klucze _module_ oraz _sourceMap_. Cały czas korzystamy z _typings_.

Dodajemy teraz plik _webpack.config.js_: [Gist - najprostsza wersja](https://gist.github.com/kamiljozwik/d8abc86752b908005853a43b66f0b8cf). W pliku _package.json_ możemy dodać dodatkowe skrypty dla webpacka:
``` javascript
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "lite-server",
    "build": "webpack -d --watch",
    "build:prod": "webpack -p"
  },
```
Pamiętać, żeby zainstalować typescript jako dev-dependency `npm install --save-dev typescript`, aby _ts-loader_ działał poprawnie. 

Teraz również, gdy importujemy np. jQuery, w pliku nie wpisujemy `import "jQuery"`, bo nie zadziała - nie mamy już większości konfiguracji z pliku _tsconfig.json_ oraz SystemJS (tam było mapowanie dla "jQuery"), ale możemy importować używając np. ES5 `import $ = require("jquery")`.

# 10. TypeScript with ReactJS
React jest biblioteką JS, więc potrzebujemy wersji dla TS, tak jak potrzebowaliśmy dla jQuery: `npm install --save-dev @types/react @types/react-dom` (nowe podejście z TS 2.0)

**webpack**
Potrzebujemy webpacka i ts-loader'a ` npm install webpack ts-loader --save-dev`. Konfiguracja webpack.config.js :
``` javascript
module.exports = {
    entry: "./src/index.tsx",
    output: {
        filename: "./dist/bundle.js"
    },

    // Enable sourcemaps for debugging webpack's output.
    devtool: "source-map",

    resolve: {
        // Add '.ts' and '.tsx' as resolvable extensions. Wszystkie rozszerzenia plików, które będą brane pod uwagę przez webpack
        extensions: ["", ".ts", ".tsx", ".js"] 
    },

    module: {
        loaders: [
            // All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.
            { test: /\.tsx?$/, loader: "ts-loader" }
        ]
    }
};
```
Główny plik nasze aplikacji React'owej powinien mieć rozszerzenie _.tsx_, aby bez problemu używać go z JSX -> _index.tsx_. Podobnie z komponentami - rozszerzenie _.tsx_.  Przykładowy komponent React'a napisany w TS (Home.tsx): 
``` javascript
import * as React from "react";

interface HomeProps {  // interface dla naszych spodziewanych propsów. 
    name: string;
    age: number;
}

export class Home extends React.Component<HomeProps, {}> {  // React Component is Generic Type. HomeProps - oczekuje na propsy wg. definicji w interfejsie, {} - drugi argument, stan, który również mógłby być zdefiniowany interfejsem. 
    render() {
        return (
            <div>
                Hello there, {this.props.name}, you are {this.props.age}, right?
            </div>
        );
    }
}
```
Plik _index.tsx_, który korzysta z powyższego komponentu:
``` javascript
import * as React from "react";
import * as ReactDOM from "react-dom";

import { Home } from "./components/Home";

ReactDOM.render(<Home name="Max" age={27}/>, document.getElementById("app"));
```
W pliku _package.json_ do skryptów dodajemy `"build": "webpack"`, aby uruchomić webpack'a. 
Trzeba też pamiętać o tym, aby Typescript była zainstalowany jako dev-dependency i mieć stworzony plik _tsconfig.json_
``` javascript
{
    "compilerOptions": {
        "module": "commonjs",
        "target": "es5",
        "noImplicitAny": false,
        "sourceMap": false,
        "jsx": "react"
    },
    "exclude": [
        "node_modules"
    ]
}
```
