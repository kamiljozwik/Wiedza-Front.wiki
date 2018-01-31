## Intro
CSS Grid traktuje naszą stronę internetową jako siatkę np. 8x12 i na tej siatce pozycjonuje elementy (na tej siatce układa elementy). Kolejność wystąpienia elementów w HTML nie ma znaczenia. Nie musimy używać *div-ów* agregujących elementy, żeby wypozycjonować je jako grupe. W HTML możemy używać tagów np. <header>, <main>, <footer>, etc. i te elementy pozycjonujemy. Wcześniej te elementy jednak musimy umieścić w jednym grupującym tagu (wrapper), np. *div*. W CSS na tym grupującym tagu ustawiamy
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
grid-auto-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.  
}
```
Raczej rzadko używamy `grid-auto-rows`, bo `grid-template-columns` tworzy wiersze automatycznie. Używamy tego, gdy definiujemy siatkę naszej strony i na tej siatce możemy później umieszczać elementy.

Jeżeli chcemy mieć odstępy pomiędzy wierszami i kolumnami, to zamiast używać `margin`, możemy użyć `grid-column-gap` i `grid-row-gap`, jeżeli chcemy tylko odstęp pomiędzy kolumnami (lub tylko wierszami) lub `grid-gap` jeżeli chcemy pomiędzy kolumnami i wierszami:
``` css
#content {
display: grid;
grid-gap: 10px;
grid-template-columns: repeat(3, 1fr);
grid-auto-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.  
}
```
## Column and row lines
Pozwala nam umieścić element w dowolnym miejscu na siatce zamiast domyślnego układania elementów w kolejności wystąpienia w DOM.
Jeżeli mamy 3 kolumny, to mamy 4 column lines - dodatkowa jedna linia graniczna. 
```
   1st  2nd  3rd  4th
1st-|----|----|----|- 
    |div1|div2|div3|
2nd-|----|----|----|- 
```
To samo dotyczy wierszy.

Elementy na siatce pozycjonujemy na liniach - np. w przykładzie powyżej możemy powiedzieć, że chcemy mieć element położony od drugiej kolumny w pierwszym wierszu dalej "w prawo"- czyli ustawiamy go na linii *2nd* w kolumnie i linii *1st* w wierszu. Miejsce przecięcia tych linii.
Pozycjonowanie diva, który jest zagnieżdżony wewnątrz diva z `display: grid`:
``` css
div.one {
  // grid-column-start: 1; początek - pierwsza linia w kolumnie
  // grid-column-end: 3; koniec - trzecia linia w kolumnie
  grid-column: 1 / 4;  // shorthand
  grid-row: 2 / 4;    // pozycjonowanie dla wiersza
}
```
Zamiast `grid-column: 1 / 4`, który rozciągnie nam element na 3 kolumny, możemy użyć `grid-column: span 3`. Ten zapis również rozciągnie nam element na trzy kolumny. Pozycja początkowa jest domyślna, w zależności gdzie w DOM znajduje się element.

## Nested Grids
Na elemencie, który ma nad sobą rodzica z `display: grid` ustawiamy również `display: grid`, ustalamy rozmiar siatki poprzez `grid-template...` i elementy zagnieżdżone będziemy mogli układać na tej siatce.

## Justifying and aligning items
Ustawiamy na elemencie z `display: grid` - rodzicu zagnieżdżonych elementów, które umieszczamy na siatce. Wtedy  pozycjonowanie działa dla wszystkich zagnieżdżonych elementach.
* Up and down: align-items:
``` css
#content {
display: grid;
grid-template-columns: repeat(3, 1fr);
grid-auto-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.
align-items: start;  // start - na samej górze; end - align to the end (na samym dole)
}
```
W powyższym przypadku zawartość pojedynczego diva pójdzie na samą górę. Wiersz będzie dalej miał min 150px wysokości. Domyślna wartość, jeżeli niczego nie podamy to `align-items: stretch` - rozciągnięcie zawartości div'a na całą szerokość i wysokość elementu na siatce.
* Left and right: justify-items:
``` css
#content {
display: grid;
grid-template-columns: repeat(3, 1fr);
grid-auto-rows: repeat(3, minmax(150px, auto)); // trzy wiersze, minamx patrz wyżej.
justify-items: start;  // start - po lewej; end - align to the rigth (po prawej), center - w środku.
}
```
Możemy też pozycjonować każdy element osobno. Wtedy ustawiamy justify-self i align-self na zagnieżdżonym elemencie:
``` css
div.one{
 align-self: end;      // umieść element na samym dole wiersza
 justify-self: end;  // umieść element na końcu kolumny
} // finalnie element będzie w prawym dolnym rogu
```
## Grid areas
Zamiast na każdym zagnieżdżonym elemencie ustawiać `grid-column: 1 / 4;`, czyli w ten sposób umieszczać element na siatce, możemy użyć `grid-area`. Każdemu zagnieżdżonemu elementowi możemy nadać property w CSS 
``` css
header{  // CSS selector zagnieżdżonego elementu
grid-area: dowolnaNazwa;
}
```
Następnie na parencie (elemencie z `display: grid`) ustawiamy:
``` css
#content {
  display: grid;
  grid-template-columns: repeat(4, 1fr);    // mamy cztery kolumny
  grid-auto-rows: minmax(100px, auto);
  grid-template-areas: 
   "dowolnaNazwa dowolnaNazwa dowolnaNazwa dowolnaNazwa"    // w pierwszym wierszu w każdej kolumnie mamy 'dowolnaNazwa' (bo 4 razy powtórzone i są 4 kolumny), więc 'dowolnaNazwa' (czyli header) zajmuje cały wiersz
   "dowolnaNazwa dowolnaNazwa dowolnaNazwa2 dowolnaNazwa2";  // podzielenie drugiego wiersza - połowa dla 'dowolnaNazwa' i połowa dla 'dowolnaNazwa2'. Czyli 'dowolnaNazwa' zajmuje pierwszy i część drugiego wiersza 
}
```
Teraz `grid-template-areas` definują nasz layout. Piszemy wiersz po wierszu (i umieszczamy tyle elementów ile mamy kolumn) jak ma wyglądać nasza strona, umieszczając tam nazwy z `grid-area` zdefiniowanych na każdym zagnieżdżonym elemencie. Jeżeli chcemy, żeby w jakimś wierszu dana kolumna była pusta, umieszczamy tam kropkę: `"dowolnaNazwa dowolnaNazwa . dowolnaNazwa2"`

## Responsvie design
W różnych *media queries* trzymamy różne konfiguracje nadrzędnego elementu (tego z `display: grid`). Zmieniamy wtedy tylko np. liczbę kolumn, `grid-template-areas`, itp. 

## Links
* https://css-tricks.com/snippets/css/complete-guide-grid/
* https://rachelandrew.co.uk/archives/2016/11/26/should-i-try-to-use-the-ie-implementation-of-css-grid-layout/ (IE)