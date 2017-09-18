## Kompilacja SASS
https://prepros.io/downloads - darmowy kompilator SASS

Tworzymy plik z rozszerzeniem `.scss`(np. w folderze `scss` w głównym katalogu). W prepros wskazujemy lokalizację naszego projektu (główny katalog) i wybieramy, gdzie ma się zapisać skompilowany plik `.css` (np. w folderze `css` głównego katalogu).

## Variables
`$variableName: #032f3e;`  // Przykładowa deklaracja zmiennej

Użycie zmiennej:
```
#main-nav {
  background: $variableName;
}
```
## Nesting styles
Możemy w jednej deklaracji stylu zawrzeć elementy zagnieżdżone w DOM:
``` css
#main-nav{
  background: $variable;
  ul {
    margin: 10px;
    }
  li {
    padding: 5px;
    }
}
```
W powyższym przypadku stylizujemy zarówno main-nav jak i ul zagnieżdżony w main-nav. Nie trzeba tworzyć oddzielnego wpisu `#main-nav ul {}`

## Mixins
Fragment kodu scss, który możemy użyć wielokrotnie tam, gdzie chcemy. Przykładowy mixin:
``` css
@mixin mixinName {
  width: 100px;
  margin: 20px;
  .nazwaKlasy{
    position: absolute;
    top: 50px;  
     }
  img{
    width: 100%;  
     }
}
```
Użycie mixina:
``` css
.cssSelector{
  @include mixinName;
}
```
Możemy przekazywać zmienne do mixina:
``` css
@mixin mixinName($var1, $var2){
  margin-right: $var1;
  margin-bottom: $var1;
  $:nth-child(#{$var2}n);  // użycie z nth-child. Musimy naszą zmienną otoczyć #{}
}
```
a następnie użyć w głównym pliku scss:
``` css
#cssSelector {
@include mixinName(15px, 5);
  }
````

## Importing external SASS files
Pozwala nam na trzymanie oddzielnych styli w oddzielnych plikach, zrobić jeden plik tylko dla zmiennych, itp. Modularyzacja kodu - kilka małych plików zamiast jednego dużego.
W programie prepros musimy odznaczyć `Auto Compile` dla dodatkowych plików i mieć to zaznaczone tylko dla głównego pliku - tego do którego importujemy inne pliki scss.
```
@import "reset";  // importowanie pliku reset.scss, ktry znajduje się w tm samym katalogu co główny plik
```
## Pseudo Classes
Dodawanie pseudo klas (takich jak :hover, :after, itp. do elementu)
``` css
#cssSelector {
li {width: 50px}
a {
  color: white;
  &:hover {
    background: #333; // stylizacja :hover 
    }
  }
}
```
## Math operators
W SASS możemy używać matematycznych operatorów `+ - * /`, np:

`width: (40px * 2)`, co da nam 80px

## Color Functions
Lista wszystkich dostępnych funkcji w SASS:
http://sass-lang.com/documentation/Sass/Script/Functions.html

Przykładowe użycie jednej z tych funkcji - `lighten($color, $amount)`, która to jest dobra przy użyciu z :hover ponieważ produkuje nam jaśniejszą wersję wybranego przez nas koloru.
``` css
a {
 $:hover {
  background: lighten($deepBlue, 5);  // odniesienie się do koloru, który jest zmienną. Cyfra określa jak bardzo chcemy rozjaśnić kolor
 }
}
```
Funkcja `complement($color)` zwróci nam kolor, który dobrze się prezentuje z podanym przez nas kolorem. Również dobrze używać z :hover.

## Content key-word
Używane wewnątrz mixin'a, do podstawienia jakiegoś kodu w miejsce tagu `@content`
Przykład użycia:
``` css
@mixin mQ($arg){                        // mQ = skrót od media-query
 @media screen and (max-width: $arg){
  @content                              // gdy wywołamy tego mixin, to kod który w niego wpiszemy, pojawi się w miejsce @content
 }
}
```
Dobre, do użycia z `media-query`, ponieważ możemy od razu stylizować element dla różnych rozmiarów viewport. Możemy to robić podczas normalnego stylizowania, a nie na końcu dokumentu podczas definiowania `media-queries`. Powyższy przykład, w głównym dokumencie możemy użyć następująco:
``` css
#cssSelector {
 ul {..}
 li {
  width: 50px;
  @include mQ(600px){
   // to co będzie tutaj, będzie podstawione za @content w mixin'ie, więc stylizujemy jak ma wyglądać ten li na ekranie z max-width: 600px
    width: 100%;
  }
 }
}
```

## if statement
Rozbudowujemy mixin z media-query z poprzedniego paragrafu. Chcemy żeby teraz wyglądało w CSS tak:
` @media screen and (max-width: $val1) and (min-width: $val2) {} `
Musimy akceptować teraz jeden albo dwa parametry przy wywołaniu mixin'a, więc zapisuje go tak:
``` css
@mixin mQ($arg...){    // ... oznacza, że nie ważne ile argumentów podamy, wewnątrz {} będzie to widoczne jako lista argumentów                        
 @media screen and (max-width: nth($arg, 1)){  //nth(lisat, pozycja) zwraca nam element z listy na danej pozycji
  @content
 }
}
```
Dodajemy `if` do naszego mixina, żeby sprawdzić ile argumentów zostało podanych:
``` css
@mixin mQ($arg...){    // ... oznacza, że nie ważne ile argumentów podamy, wewnątrz {} będzie to widoczne jako lista argumentów   
 @if length($arg) == 1 {
  @media screen and (max-width: nth($arg, 1)){
   @content
   }
  }                     
 @if length($arg) == 2 {
  @media screen and (max-width: nth($arg, 1)) and (min-width: nth($arg, 2)){
   @content
   }
}
}
```
Uycie tego mixina na elemencie w gwnym scss:
``` css
cssSelector {
 ...
 @include mQ(600px, 200px) {
  // style, które zostaną wykonane w podanym zakresie rozmiaru ekranów
  font-size: 32px; 
 }
}
```

## LINKS
* http://sass-lang.com/