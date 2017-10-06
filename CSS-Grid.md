## Intro
CSS Grid traktuje naszą stronę internetową jako siatkę np. 8x12 i na tej siatce pozycjonuje elementy (na tej siatce układa elementy). Kolejność wystąpienia elementów w HTML nie ma znaczenia. Nie musimy używać *div-ów* agregujących elementy, żeby wypozycjonować je jako grupe. W HTML uzywamy tagów <header>, <main>, <footer>, etc. i te elementy pozycjonujemy. Wcześniej te elementy jednak musimy umieścić w jednym grupującym tagu (wrapper), np. *div*. W CSS na tym grupującym tagu ustawiamy
``` CSS
#content {
display: grid;
}
```

## Grid - columns
Sami definiujemy liczbę kolumn w naszym dokumencie oraz szerokość każdej z kolumn. Kolumny mogą mieć inną szerokość.
``` CSS
#content {
display: grid;
grid-template-columns: 33.3% 33.3% 33.3%; // ustalamy 3 kolumny, każda zajmuje 33.3% szerokości strony. Można dawać inne wartości
}
```
W przykładzie powyżej, jeżeli będziemy mieli 9 div-ów wewnątrz grupującego div'a `content`, wtedy stworzą nam się trzy kolumny i trzy wiersze - trzy kolumny, bo tak jest w CSS powyżej, trzy wiersze, bo mamy dziewięć elementów (div) i w jednym wierszu mogą być tylko 3 kolumny (3 x 33.3% = 99.9% szerokości strony). Wiersze tworzą się automatycznie.
```
|div1||div2||div3|
|div4||div5||div6|
|div7||div8||div9|
```
W przypadku Grid używamy najczęściej innych jednostek niż % - tzw. fraction:
``` CSS
#content {
display: grid;
// grid-template-columns: 1fr 1fr 1fr // Trzy kolumny - każda kolumna ma taką samą szerokość
// grid-template-columns: 1fr 2fr 1fr // Trzy kolumny - środkowa kolumna dwa razy szersza od pozostałych
grid-template-columns: repeat(3, 1fr); // łatwiejszy zapis - trzy kolumny, każda ma tą samą szerokość
}
```
## Grid - rows
Domyślnie wysokość całego wiersza jest taka, jaka wysokość treści w divie, który ma element z najwyższym divie. Jeżeli w naszych 9 divach, wszystkie mają tekst 'divx' a jeden ma dużo *Lorem Ipsum*, to wysokość wiersza w którym jest Lorem Ipsum będzie taka, jaka wymuszona przez tą dużą ilość tekstu
```
|div1||Lore||div3|
|    ||m Ip||    |
|    ||sum ||    |
|div4||div5||div6|
|div7||div8||div9|
```
Możemy jednak nadpisać to defaultowe zachowanie dzięki `grid-auto-rows`:
``` css
#content {
display: grid;
grid-template-columns: repeat(3, 1fr);
// grid-auto-rows: 200px; // każdy wiersz będzie miał 200px wysokości. Jeżeli coś w div jest wyższe, będzie zasłonięte przez element poniżej.
grid-auto-rows: minmax(150px, auto); minimalnie 150px, maksymalnie tyle, ile dyktuje najwyższy element w wierszu
}
```
Podobnie jak w przypadku kolumn, możemy określić liczbę wierszy:
``` css
#content {
display: grid;
grid-template-columns: repeat(3, 1fr);
grid-template-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.  
}
```
Raczej rzadko używamy `grid-template-rows`, bo `grid-template-columns` tworzy wiersze automatycznie.

Jeżeli chcemy mieć odstępy pomiędzy wierszami i kolumnami, to zamiast używać `margin`, możemy użyć `grid-column-gap` i `grid-row-gap`, jeżeli chcemy tylko odstęp pomiędzy kolumnami (lub tylko wierszami) lub `grid-gap` jeżeli chcemy pomiędzy kolumnami i wierszami:
``` css
#content {
display: grid;
grid-gap: 10px;
grid-template-columns: repeat(3, 1fr);
grid-template-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.  
}
```
## Column and row lines
