
Poprzez ten moduł rozumiemy układ elektroniczny (lub podprogram), który podczas swojej pracy 
potrafi wykryć przejazd pociągu na odcinku, który obsługuje.

Możliwe implementacje:
- [poprzez sprawdzenie poboru prądu na segmencie](#sprawdzanie-poboru-prądu)
  - czujnik poboru prądu efekt Halla [np. tutaj](https://elektronikab2b.pl/technika/27823-czujniki-do-pomiaru-pradu-z-efektem-halla)
  - czujnik przekładnik prądowy [artykuł](http://thenscaler.com/?p=1080), [moduł](https://www.gotronik.pl/detektor-czujnik-pradu-ac-do-5a-ac-p-6330.html)
- poprzez sprawdzenie przejazdu nad torem na segmencie
  - czujnik światła (fotorezystory)
  - aktywny czujnik podczerwieni (PIR)
  - czujnik zbliżeniowy 

Moduł detekcji pociągu - powiadamia **urządzenie** o fakcie wykrycia pociągu poprzez podanie stanu. 
Utrzymuje stan cały czas gdy pociąg jest wykrywany. 
Wszelkie niedoskonałości wykrywania można filtrować filtrami dolnoprzepustowymi.


```mermaid
stateDiagram-v2 
direction LR
   low: Brak pociągu
   hi: Wykrycie pociągu
  low --> hi : wykryto pociąg
  note left of low: wysyła stan niski do urządzenia
  hi --> low : koniec wykrycia
  note right of hi
    wysyła stan wysoki do urządzenia
  end note
```

#### Sprawdzanie poboru prądu 
Polega na sprawdzeniu czy na izolowanym fragmencie torowiska pobierany jest prąd.

Sprawdzanie poboru prądu nie jest najlepszym sposobem wykrywania pociągu.

Na testowanym fragmencie wykrywane są tylko elementy taboru pobierające prąd.

>Przykład 1: Przejazd pociągu towarowego:
>
>Pociąg może się zatrzymać i częścią składu stać na odcinku testowanym, a mimo to nie jest wykrywany.

>Przykład 2: Przejazd pociągu osobowego z oświetlonym ostatnim wagonem:
>
>Po przejeździe lokomotywy następuje chwila gdy przejeżdżają wagony nieoświetlone. 
Wjazd oświetlonego wagonu powoduje nowe wykrycie. 
Nie ma możliwości wykrycia czy to nowy pociąg, czy część przejeżdzającego składu.