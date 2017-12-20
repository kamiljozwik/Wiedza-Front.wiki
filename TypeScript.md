# Install
* http://www.typescriptlang.org/index.html#download-links - możemy instalować przez Node.js używając npm: `npm install -g typescript`

## Use
Plik musi mieć rozszerzenie _.ts_ aby był rozpoznawany jako TypeScript. Ten plik będzie przetłumaczony przez kompilator na JavaScript. Aby skopilować plik TypeScript o nazwie _script.ts_ do JavaScript używamy komendy `tsc script.ts`. Bez problemu możemy mieszać ze sobą w jednym pliku JS i TS.

Jeżeli chcemy kompilować wszystkie pliki _.ts_ znajdujące się w katalogu, możemy użyć komendy `tsc --init`. Stworzy nam się plik _tsconfig.json_. Trochę więcej o tym pliku w rozdziale o kompilatorze. Teraz wystarczy wpisać `tsc` i wszystkie pliki zostaną _.ts_ zostaną skompilowane do JS.

# Using Types 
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

