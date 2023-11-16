W rzeczywistych implementacjach sygnały wyświetlane na semaforach zależą od sygnałów wyświetlanych 
na semaforze wjazdowym na stacji.

Żeby dobrze zamodelować rzeczywistość przewidujemy moduł do użycia na stacji.


Moduł taki można zintegrować ze stacją (wewnątrz pulpitu - wymaga ingerencji w stację),
albo wykonać zewnętrzną implementację, na której obsługa stacji powtarzałaby sygnał semafora wjazdowego.

Możliwe implementacje:
- poprzez informowanie **urządzenia** o sygnale (odpowiednie wejścia dla S1, S2...)
- poprzez "podpięcie się" pod semafor w celu odczytania sygnału (np. przelotka pomiędzy podstawką semafora)

 
**Urządzenie** po podłączeniu modułu wejściowego nie musi wykrywać pociągu, 
Jego stan polegałby na ustawieniu sygnału przez obsługę stacji.

*Temat wymaga dyskusji.*
