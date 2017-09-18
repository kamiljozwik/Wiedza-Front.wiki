**Parent element (container)**

**`display: flex`**  // tworzy container. Wszystkie elementy wewnątrz są od teraz flex items. Możemy zagnieżdżać wewnątrz siebie kontenery dla większej swobody. Zagnieżdżone kontenery będzie można wtedy pozycjonować jako flex-items.

**`flex-wrap: wrap`** // gdy okno przeglądarki będzie się zmniejszało i element osiągnią swoją min szerokość, wtedy przeskoczy do drugiego (do kolejnego) wiersza i tam będzie zachowywał się zgodnie z innymi stylami flex (np. jeżeli będzie miał ustawiony `flex-grow: 1`, wtedy zajmie całą szerokość wiersza, bo będzie tam jako jedyny element.

**`flex-wrap: wrap-reverse`** // przy zmniejszaniu przeglądarki, element wskoczy do wiersza powyżej.

**`justify-content: #####`**  // pozycjonuje elementy według main-axis (pozioma w przypadku `flex-flow: row`
* `center` - umieszcza elementy w centrum kontenera
* `flex-end` - wyrównanie do prawej
* `flex-start` - default behavior, wyrównanie do lewej
* `space-around` - rozmieszcza elementy na całej szerokości wiersza i umieszcza równe odległości między nimi oraz dodaje odstęp pomiędzy brzegiem kontenera a pierwszy oraz ostatnim elementem.
* `space-between` - to samo co `space-around`, tylko usuwa te odstępy pomiędzy brzegiem a pierwszym oraz ostatnim elementem. Podobny efekt otrzymamy używając `flex-start` a następnie na wszystkich flex-item ustawić `flex-grow: 1`

**`flex-flow: ####`** // Flex Flow - A Shorthand for Flex-direction and Flex-wrap.
* `row` - default, elementy umieszczane jeden obok drugiego w wierszu. Main axis idzie w poziomie
* `column` - elemty umieszczane jeden na drugim - rozmieszczenie w kolumnie. Main axis idzie w pionie. Block level elemets zajmą wtedy całą szerokość wiersza. `flex=basis` wtedy określa początkową wysokość elementu. `justify-content` teraz rozmieszcza elementy w pionie, bo tak idzie main axis.
* `row-reverse` - umieszcza elementy od prawej strony. Pierwszy element w DOM jest przy prawym brzegu.
* `column-reverse` - analogicznie jak w przypadku row, ale z kolumną.

**`align-items: center`** // rozmieszcza elementy według cross-axis (cross-axis jest prostopadła do main-axis, więc jeżeli mamy `flex-flow: row` wtedy cross axis jest osią "góra-dół" a main-axis osią "lewo-prawo". `align-items: center` w tym przypadku wyśrodkuje elementy w pionie. 

**Child elements (flex items)**

**`flex-grow: 1`** // Elementy w wierszu zapełniają całą dostępną wolną przestrzeń w wierszu. Jeżeli w jednym wierszu jest kilka elementów (np div) i każdy z nich będzie miał ustawiony flex-grow jako 1 (albo jakąś inną tą samą wartość) to wszystkie te elementy będą równej szerokości i będą zajmowały całą dostępną szerokość. Jeżeli jeden z elementów będzie miał flex-grow dwukrotnie większą niż pozostałe, wtedy on będzie dwukrotnie szerszy. Można w pewnym sensie traktować to jako "columns in the grid". Proporcje zostają zachowane, gdy okno przeglądarki będzie się powiększać. Element z `flex-grow: 2` będzie powiększał się dwa razy szybciej niż element z `flex-grow: 1`.
Jeżeli będziemy mieli kilka elementów i tylko jeden z nich będzie miał przypisane flex-grow - tylko on zajmie całą dostępną wolną przestrzeń w wierszu a pozostałe elementy będą miały swoją szerokość taką, jak zdefiniowane w css przez np. `width` albo `min-width`

**`flex-shrink: 1`** // przeciwieństwo flex-grow. Definiuje, który element będzie zmniejszał się "bardziej", gdy okno przeglądarki będzie się zmniejszało. Gdy okno przeglądarki zmaksymalizowane, nie przynosi ten element żadnego wizualnego wpływu. 

**`flex-basis: 200px`** // początkowa szerokość elementu. Działa niemal identycznie jak `min-width: 200px`. Element nie zmniejszy się bardziej niż 200px i przeskoczy do kolejnego wiersza. Gdy w wierszu zostanie już po jednym elemencie, wtedy gdy będziemy jeszcze bardziej zmniejszać przeglądarkę, wtedy już elementy zaczną się kurczyć poniżej 200px. Gdybyśmy mieli ustawione to jako `min-width: 200px`, wtedy element nie kurczyłby się, tylko na dole przeglądarki pojawił by się pasek do przesuwania widoku okna w przeglądarce. 

**`order: 2`** // rozmieszczenie elementów na main-axis. Elementy z najmniejszą liczbą najbardziej po lewo. Gdy wszystkie elementy mają tą samą wartość, wtedy wyświetlane tak jak występują w DOM. 

## LINKS ##
* https://css-tricks.com/snippets/css/a-guide-to-flexbox/
* http://www.cssmine.com/ebook/flexbox-container