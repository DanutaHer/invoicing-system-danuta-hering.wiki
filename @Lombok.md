Generowanie konstruktorów: 

    @NoArgsConstructor 
> Odpowiedzialny za wygenerowanie konstruktora bezargumentowego. Warto zwrócić uwagę, że jeśli mamy choć jedno pole final bez domyślnej wartości to użycie @NoArgsConstructor nie będzie możliwe (wynika to stricte z języka Java). Jeśli w takim przypadku koniecznie potrzebujesz konstruktora bezargumentowego to musisz go stworzyć sam.


    @AllArgsConstructor
>  Tworzy konstruktor z wszystkimi polami klasy.

    @RequiredArgsConstructor
> Generując konstruktor bierze pod uwagę jedynie pola finalne klasy, oczywiście pomijając te, które zostały już zainicjalizowane (tak jak w poprzednim przykładzie).

    @Builder
> Wygenerowanie dla nas buildera, czyli implementacji wzorca projektowego builder. Builder jest przydatnym wzorcem projektowym, gdy konstruktor posiada więcej niż 3 parametry. Konieczność przekazania dużej ilości argumentów, powoduje, że korzystanie z klasy jest trudniejsze (czasami konieczność zajrzenia do klasy), a może nawet spowodować pomyłkę! (wyobraź sobie 4 parametry typu String stojące obok siebie – może się coś nie udać).

> Budowniczny jest idealnym lekiem na wyżej opisany problem, a dodatkowo bardzo ułatwia korzystanie np. z zewnętrznego API, gdy dostawca biblioteki praktycznie prowadzi “za rękę” programistę. Warto zajrzeć na [jedno z zadań konkursu “Najlepszy Java Developer”](https://1024kb.pl/najlepszy-java-developer/budowniczy/) i repozytorium z rozwiązaniem – jest tam podany przykład, jak można zbudować API przyjemne w użyciu za pomocą wzorca budowniczego.

> Wracając do tematu, użycie adnotacji @Builder jest również proste jak użycie wszystkich poprzednich adnotacji. Jedyne co potrzebujemy to klasy oraz dodania nad nią adnotacji @Builder.


***
[Więcej informacji o adnotacjach Lombok](https://1024kb.pl/nauka-java/lombok-czyli-generowanie-kodu-java/){:target="_blank"}

[Jeszcze więcej informacji o adnotacjach Lombok](https://nullpointerexception.pl/lombok-dobre-i-slabe-strony/)
***
