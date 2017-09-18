## Transform 
**`transform: translateX(200px)`** // przesunie element 200px w prawo (ujemna liczba przesunie w lewo). `translateY` przesuwa w pionie.

**`transform: translateX(-200px, 200px)`** // przesunie 200px w lewo i 200px w dół. Shorthand

**`transform: scaleX(3)`** // rozciągnie element w poziomie. gdy liczba mniejsza niż 1, wtedy skurczy. `scaleY` rozciągnie/skurczy element w pionie.

**`transform: scale(3)`** // rozciąga/kurczy proporcjonalnie na obydwie osie. `scale(X, Y)` - shorthand

**`transform: rotateX(60deg)`** // oś obrotu w poziomie, tak jak świniak nad ogniskiem :D. Dla nas widoczne jak zmniejszanie się wysokości elementu, ponieważ nie widzimy 3D. Jeżeli `rotateX(90deg)`, wtedy nie widzimy elementu na stronie. 

**`transform: rotateY(60deg)`** // oś obrotu w pionie, jak kebab. Element wizualnie dla nas będzie zmniejszał szerokość. 

**`transform: rotateZ(60deg)`**// obraca się tak jak wskazówki zegara, gdy kąt obrotu większy od zera. Przeciwnie do ruchu wskazówek zegara, gdy kąt ujemny. Jeżeli obrócimy element, obracają się też jego osie XYZ, więc jeżeli obrócimy wzdłuż osi Z o 90stopni a następnie przesuniemy wzdłuż osi Y, to przesuniemy element w prawo.

## Transition
**`transition: 1s`** // jeżeli cokolwiek zmieni się w wyglądzie tego elementu, ta zmiana ma trwać 1s. Przykładowo jeżeli mamy stylizację `element:hover {background: red}` wtedy kolor tła zmieni się z obecnego na czerwony w ciągu 1s a nie natychmiastowo. 

**`transition: background 1s`** // teraz animowana (tzn. trwająca 1s) zmiana dotyczy tylko zmiany tła. Wszystkie inne zmiany (np. transform) wykonają się natychmiastowo. 

**`transition: property time delay timing`**:
* property - zmiana tego elemtu będzie miała ustawiony czas wykonania tej zmiany (np. background, color, transform)
* time - czas trwania animacji
* delay - opóźnienie animacji
* timing :
  1. linear - never speeds up and never slows down
  2. ease-in - zaczyna wolno i przyśpiesza 
  3. ease-out - zwalnia 
  4. ....

**`transition: background 1s, transform 0.3s 2s linear`** // inny czas trwania animacji dla różnych zmian. Dodatkowo `transform` ma ustawione 2s opóźnienia i timing function jako linear.

## Keyframes
```
@keyframes name {
  from {stanPoczątkowy}
  to {stanKońcowy}
}
```
Przykładowa prosta animacja - przemieszczenie elementu wzdłuż osi X
```
@keyframes drive {
  from {transform: translateX(0)}
  to {transform: translateX(500px)}
}
```
Notacja procentowa - możemy definiować więcej stanów niż tylko początek i koniec:
```
 @keyframes drive {
  0% {transform: translateX(0)}
  50% {transform: translateY(500px)}
  100% {transform: translateX(600px)}
}
```
Na selektorze obiektu w CSS ustawiamy:
```
animation-name: drive;
animation-duration: 3s;
```
Dodatkowe właściwości jakich możemy uzyć:

**`animation-fill-mode: forwards`** // dzięki temu animacja zostanie tam gdzie się skończy. Jeżeli tego nie dodamy, to domyślnie po wykonaniu animacji, element wróci do swojego początkowego położenia. Inne możliwe opcje to 
  * `backwards` - element zostaje ustawiony i wystylizowany tak jak wskazuje na to początek animacji (a nie stylizacja w CSS), zostaje wykonana animacja i element wraca znowu do początkowego wystylizowania. 
  * `both` - połączenie `forwards` oraz `backwards`. Element jest stylizowany i ustawiany tak jak wskazuje na to początek animacji i po wykonaniu animacji zostaje tak jak wskzauje na to koniec animacji. Nie wraca do początkowych ustawień.

**`animation-delay: 2s`** // opóźnienie startu animacji. 

**`animation-iteration-count: 3`** // trzykrotne powtórzenie animacji. Jeżeli zamiast liczby wstawimy `infinite` - powtarzanie w nieskończoność.

**`animation-direction: normal`** // kierunek animacji. Domyślnie `normal`. Animacja wykonuje się w kolejności `from` -> `to` Inne opcje:

* `reverse` - animacja wykonywana w kolejności `to`->`from`
* `alternate` - animacja wykonywana w kolejności `from` -> `to`, następnie `to` -> `from`, następnie `from` -> `to` ...
* `alternate-reverse` - animacja wykonywana w kolejności `to`->`from`, następnie `from`->`to`, następnie `to`->`from` ...

**`animation-timing-function: ease`** // zachowanie się animacji. `easy` jest wartością domyślną. Inne przykładowe wartości:

* `linear` - animacja cały czas z tą samą szybkością
* `ease-in` - zaczyna wolno i przyspiesza
* `ease-out` - zaczyna z normalną szybkością i zwalnia pod koniec
* `ease-in-out` - zaczyna wolno, przyspiesza i pod koniec zwalnia. Prawie to samo co `ease`
* `cubic-bezier(.42, 0, .58, 1)` - samemu definiujemy kiedy przyspiesza, kiedy zwalnia. Możemy wygenerować parametry na stronie www.cubic-bezier.com

**`transform-origin: 10px 10px`** // przenosimy oś, wokół której wykonujemy obrót wokół osiZ. Domyślnie punkt obrotu jest w środku elementu. Współrzędne `10px 10px` przeniosą środek obrotu w stronę lewego górnego rogu.

## Animation shorthand:
`animation: name time delay timing-function looping direction`, przykładowo:

`animation: wind 80s 2s linear infinite reverse`

## Chaining animations:
Łączenie ze sobą kilku animacji to dodawanie ich po przecinku:

`animation: drive 80s 2s linear infinite reverse, jump 50s ease` - `drive` działa w nieskończoność a `jump` wykonuje się tylko raz.


## LINKS
* https://daneden.github.io/animate.css/ - przykładowe efekty 
* https://css-tricks.com/almanac/properties/t/transform/ - więcej info na temat transform