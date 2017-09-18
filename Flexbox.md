**Parent element (container)**

`display: flex`

**Child elements (flex items)**

`flex-grow: 1` // Jeżeli w jednym wierszu jest kilka elementów (np div) i każdy z nich będzie miał ustawiony flex-grow jako 1 (albo jakąś inną tą samą wartość) to wszystkie te elementy będą równej szerokości i będą zajmowały całą dostępną szerokość. Jeżeli jeden z elementów będzie miał flex-grow dwukrotnie większą niż pozostałe, wtedy on będzie dwukrotnie szerszy. Można w pewnym sensie traktować to jako "columns in the grid". Proporcje zostają zachowane, gdy okno przeglądarki będzie się powiększać. Element z `flex-grow: 2` będzie powiększał się dwa razy szybciej niż element z `flex-grow: 1`.
Jeżeli będziemy mieli kilka elementów i tylko jeden z nich będzie miał przypisane flex-grow - tylko on zajmie całą dostępną wolną przestrzeń w wierszu a pozostałe elementy będą miały swoją szerokość taką, jak zdefiniowane w css przez np. `width` albo `min-width`

`flex-shrink: 1` // przeciwieństwo flex-grow. Definiuje, który element będzie zmniejszał się "bardziej", gdy okno przeglądarki będzie się zmniejszało. Gdy okno przeglądarki zmaksymalizowane, nie przynosi ten element żadnego wizualnego wpływu. 


