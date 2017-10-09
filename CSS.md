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

## LINKS
* https://code.tutsplus.com/pl/tutorials/the-30-css-selectors-you-must-memorize--net-16048
* https://www.w3schools.com/cssref/css_selectors.asp
* http://learn.shayhowe.com/advanced-html-css/complex-selectors/