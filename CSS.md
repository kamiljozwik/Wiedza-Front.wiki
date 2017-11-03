## Positioning
`z-index: 1` // wysunięcie elementu przed inne elementy w DOM. Jeżeli mamy div z `position: fixed`, który mam robić nam za header strony i zawsze być na górze strony, nawet gdy przewijamy ją w dół, i tego div'a umieścimy na początku DOM, wtedy kolejne elementy będą przed tym headerem, zasłaniając go. Mozna więc wtedy, albo zadeklarować tego div'a na samym końcu DOM, albo ustawic mu współrzędną Z > 0, ponieważ domyślnie wszystkie inne elementy mają tą współrzędną ustawioną jako = 0.

## Gradient color
Gradient color with opacity:
* `background: linear-gradient(to right, rgba(80, 190, 190, 0.5) 0, rgba(65, 170, 170, 0.5) 50%, rgba(0, 153, 203, 0.5) 100%)`

## import font into CSS
``` css
@font-face {
	font-family: 'digital-7';
	src: url('/fonts/digital-7.ttf');
}

.selector {
  font-family: 'digital-7';
}
```

## LESS docs for LESS 3.0
* http://lesscss.org/3.x/
* http://lesscss.org/features

## CSS only popup (modal)

Aby wykonać popup bez JS można użyć pseudoklasy `:target`. Jeżeli w naszym HTML mamy gdzieś div'a, który ma w sobie kod popup'a, całego div'a domyślnie ukrywamy `display:none`. Tworzymy przycisk na stronie a-tag i jak href ustawiamy id div'a modala. Gdy klikniemy w przycisk, nasz modal jest targetem i można użyć pseudoklasy `:target` i wtedy pokazać modala.
``` css
#popup:target {
display:block;
}
```
Samego popupa (całego nadrzędnego div'a) stylizujemy tak, żeby miał position fixed - nie ruszał się ze scrollem, oraz żeby zajmował całą powierzchnię strony, żeby ustawić tło na szare (efekt wyszarzenia tego co jest za modalem). Natomiast zawartość modala stylizujemy jak potrzeba.
* URL Net Ninja: https://www.youtube.com/watch?v=6Xfkr9n3LSA&index=5&list=PL4cUxeGkcC9htzG9o-QzCTsGMbmfuF4kk

## CSS content 
Gdy używamy CSS możemy użyć `content`, który to umieści nam tekst w stylizowanym przez nas elemencie. Jeżeli chcemy, żeby ten tekst był pobierany z HTML, możemy użyć parametru `attr`. Teraz jeżeli stylizujemy element z klasą np. .tooltip i ten element posiada atrybut 'data-toolptip' (nazwa wymyślona przez nas), wtedy możemy odczytać wartość tego atrybutu i umieścić w stylizowanym elemencie:
``` css
.tooltip {
  content: attr(data-tooltip);
  ...
}
```
Często stosowany razem z pseudo-klasami `::before` oraz `::after`:
``` css
.tooltip::after {
  content: attr(data-tooltip);
  ...
}
```
Teraz stylizujemy element który jest bezpośrednio za elementem z klasą .tooltip (tzn. sztucznie umieszczamy tam nowy element pomiędzy klasą .tooltip a następnym elementem z DOM).

## Sibling selector
The general sibling combinator (~) separates two selectors and matches the second element only if it follows the first element (though not necessarily immediately), and both are children of the same parent element.
``` css
input:checked ~ label {
  // styling
}
```
Powyżej, jeżeli `input` jest "checked", wtedy każdy `label`, który jest na tym samym poziomie co ten input, zostanie wystylizowany. Na tym samym poziomie = ma tego samego rodzica (tag nadrzędny)

## LINKS
* https://code.tutsplus.com/pl/tutorials/the-30-css-selectors-you-must-memorize--net-16048
* https://www.w3schools.com/cssref/css_selectors.asp
* http://learn.shayhowe.com/advanced-html-css/complex-selectors/