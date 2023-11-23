# blocking-line
**blocking-line** jest projektem który ma umożliwić stworzenie standardu komunikacji i w konsekwencji **urządzenia**.

**Urządzenie** to ma na celu obsługę przysytanków odstępowych lub samoczynnej blokady liniowej

**Urządzenie** co do zasady ma być niezależne od sposobu detekcji pociagu

# Słownik:
**Urządzenie** - to docelowa implementacja niniejszego projektu (będzie służyło do obsługi semaforów na segmentach makiety kolejowej)

**Segment** makiety - to nazwa najmniejszego elementu makiety modułowej. Segmenty mogą być jedno i dwu torowe

**Moduł** - to podelement - niezależny układ elektroniczny lub podprogram spełniający określone zadanie (nie moduł makietowy)

**Linia** - to wszystkie segmenty pomiędzy dwiema stacjami, zawiera 1 lub więcej odcinków

**Odcinek** - to część linii z kilkoma segmentami (pierwszy z urządzeniem, oraz kilka segmentami oddzelającymi)

# Index
- [budowa modułowa](https://github.com/jakubwojtyla/blocking-line/wiki/Budowa-modu%C5%82owa)
  - [moduł detekcji pociągu](https://github.com/jakubwojtyla/blocking-line/wiki/Modu%C5%82-detekcji-poci%C4%85gu)
  - [sterowanie zewnętrznym semaforem](https://github.com/jakubwojtyla/blocking-line/wiki/Modu%C5%82-sterowania-semaforem)
  - [moduł wejściowy do podłączenia na stacji](https://github.com/jakubwojtyla/blocking-line/wiki/Modu%C5%82-wej%C5%9Bciowy-stacji)
  - moduł tarczy ostrzegawczej 
  - moduł tarczy przejazdowej 
  - moduł obsługi rogatek 
- [konfigurowalna możliwość pracy](https://github.com/jakubwojtyla/blocking-line/wiki/Konfiguracja)
  - jako posterunek odstępowy
  - jako SBL (2-3-4 stawna)
- [elementy do przemyślenia / dyskusje](https://github.com/jakubwojtyla/blocking-line/wiki/Dyskusje)

 # Przykładowa implementacja

Na filmie przedstawiam działający przykład działania 4 urządzeń.\
Zamiast **modułu detekcji pociągu** zwieram palcem piny procesora, co symuluje przejazd pociągu.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/Y7iBG2tcPHY/0.jpg)](https://www.youtube.com/watch?v=Y7iBG2tcPHY)

