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
W przykładzie powyżej, jeżeli będziemy mieli 9 div-ów wewnątrz grupującego div'a `content`, wtedy stworzą nam się trzy kolumny i trzy wiersze - trzy kolumny, bo tak jest w CSS powyżej, trzy wiersze, bo mamy dziewięć elementów (div) i w jednym wierszu mogą być tylko 3 kolumny (3 x 33.3% = 99.9% szerokości strony).
```
|div1||div2||div3|
|div4||div5||div6|
|div7||div8||div9|
```
