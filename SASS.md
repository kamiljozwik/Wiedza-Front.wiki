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
## Importing external SASS files
Pozwala nam na trzymanie oddzielnych styli w oddzielnych plikach, zrobić jeden plik tylko dla zmiennych, itp. Modularyzacja kodu - kilka małych plików zamiast jednego dużego.
W programie prepros musimy odznaczyć `Auto Compile` dla dodatkowych plików i mieć to zaznaczone tylko dla głównego pliku - tego do którego importujemy inne pliki scss.
```
@import "reset";  // importowanie pliku reset.scss, ktry znajduje się w tm samym katalogu co główny plik
```