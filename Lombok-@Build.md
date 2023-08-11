Generowanie konstruktorów: 

    @NoArgsConstructor 
> Jest ona po prostu odpowiedzialna za wygenerowanie konstruktora bezargumentowego. Warto zwrócić uwagę, że jeśli mamy choć jedno pole final bez domyślnej wartości to użycie @NoArgsConstructor nie będzie możliwe (wynika to stricte z języka Java). Jeśli w takim przypadku koniecznie potrzebujesz konstruktora bezargumentowego to musisz go stworzyć sam.

    @AllArgsConstructor,
    @RequiredArgsConstructor
