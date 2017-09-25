**Higher order component** (HOC) adds additional functionality or behaviour to regular (producing HTML) component. Można wykorzystać w przypadku, gdy mamy w naszej aplikacji wielokrotnie powtarzaną tą samą logikę, wtedy korzystając z *Higher order component* możemy nadać tą logikę wszystkim innym (albo większości) komponentom. 

W przypadku Redux, `Connect` jest to to HOC, który ma bezpośrednie połączenie z `Provider`, natomiast `Provider` posiada bezpośredni dostęp do `Redux Store`. Jeżeli coś się zmieni w `Redux Store`, wtedy informowany jest o tym `Provider` a on z kolei przekazują tą informację do wszystkich `Connect`. `Connect` jest już połączony z komponentem.

## Samodzielne tworzenie HOC
W przykładowym projekcie z udemy (Advanced React Redux), tworzony jest HOC, który sprawdza, czy użytkownik jest zalogowany, czy nie. Jeżeli jest zalogowany, wyświetlona zostanie treść tylko dla zalogowanych użytkowników. Wynikowy komponent jest rezultatem połączenia HOC, który sprawdza, czy użytkownik jest zalogowany oraz komponentu, który tylko renderuje HTML. 




