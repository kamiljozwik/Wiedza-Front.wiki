`transform: translateX(200px)` // przesunie element 200px w prawo (ujemna liczba przesunie w lewo). `translateY` przesuwa w pionie.

`transform: translateX(-200px, 200px)` // przesunie 200px w lewo i 200px w dół. Shorthand

`transform: scaleX(3)` // rozciągnie element w poziomie. gdy liczba mniejsza niż 1, wtedy skurczy. `scaleY` rozciągnie/skurczy element w pionie.

`transform: scale(3)` // rozciąga/kurczy proporcjonalnie na obydwie osie. `scale(X, Y)` - shorthand

`transform: rotateX(60deg)` // oś obrotu w poziomie, tak jak świniak nad ogniskiem :D. Dla nas widoczne jak zmniejszanie się wysokości elementu, ponieważ nie widzimy 3D. Jeżeli `rotateX(90deg)`, wtedy nie widzimy elementu na stronie. 

`transform: rotateY(60deg)` // oś obrotu w pionie, jak kebab. Element wizualnie dla nas będzie zmniejszał szerokość. 

`transform: rotateZ(60deg)`// obraca się tak jak wskazówki zegara, gdy kąt obrotu większy od zera. Przeciwnie do ruchu wskazówek zegara, gdy kąt ujemny. Jeżeli obrócimy element, obracają się też jego osie XYZ, więc jeżeli obrócimy wzdłuż osi Z o 90stopni a następnie przesuniemy wzdłuż osi Y, to przesuniemy element w prawo.


## LINKS
* https://daneden.github.io/animate.css/ - przykładowe efekty 
* https://css-tricks.com/almanac/properties/t/transform/ - więcej info na temat transform