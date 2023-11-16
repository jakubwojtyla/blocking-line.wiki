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
- [budowa modułowa](#budowa-modułowa)
  - [zewnętrzny moduł detekcji pociągu](#zewnętrzny-moduł-detekcji-pociągu)
  - [sterowanie zewnętrznym semaforem](#sterowanie-semaforem)
  - [moduł wejściowy do podłączenia na stacji](#moduł-wejściowy-stacji)
- [konfigurowalna możliwość pracy](#konfiguracje)
  - jako posterunek odstępowy
  - jako SBL (2-3-4 stawna)
- [Elementy do przemyślenia](#elementy-do-przemyślenia)

 

