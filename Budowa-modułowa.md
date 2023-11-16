Poprzez **moduły** rozumiemy zewnętrzne układy (podprogramy), których wykonują szczególne zadania.

Schodząc do poziomu **urządzenia**, moduł będzie komunikował się używając stanów logicznych procesora.

 
```mermaid
graph 
  device["Urządzenie - procesor"]
  style device fill:#bb0
  detect[Moduł detekcji pociągu]
  semaphore[Semafor]
  station[Moduł wejściowy]
  detect --> device
  station --> device
  device --> semaphore
  
```

#### Przykładowa implementacja

Na wykresie przedstawiono przykładową chronioną linię


```mermaid
flowchart LR
  sta1[Moduł stacyjny]
  d1["Urządzenie"]
  d2["Urządzenie"]
  d3["Urządzenie"]
  d4["Urządzenie"]
  det2[Moduł detekcji pociągu ]
  det3[Moduł detekcji pociągu ]
  det4[Moduł detekcji pociągu ]
  sem4[Semafor]
  sem3[Semafor]
  
  subgraph s1[segment 1]
    direction TB
    det4-->d4
    d4-->sem4
  end
 
  subgraph s2[segment 2..3..4]
    direction TB
    det3-->d3
    d3-->sem3
  end
   
  
  subgraph s3[segment zwalniający]
    direction TB
    det2-->d2
    
  end
  subgraph s4[stacja]
    direction TB
    sta1-->d1
  end
   
 
  s1 ---|segmenty zwykłe| s2
  s2 ---|segmenty zwykłe| s3
  s2 ---|segmenty zwykłe| s4



```


|**Segment 1** |**Segmenty 2..3..4**|**Segment zwalniający**|**Stacja**|
|-|-|---|--|
|odpowiada za pracę semafora podłączonego do swojego **urządzenia**|działa jak segment 1, ale również przesyła informację o swoim stanie do poprzedzającego go odcinka.|segment nie posiada semafora a jego rolę jest wykrycie opuszczenia chronionego odcinka. przesyła ingformację "droga wolna". (wykorzystanie tej konfiguracji nie występuje w rzeczywistości, ale może ułatwić sterowanie ruchem)|odpowiada za komunikację i odpowiednie wyświetlenie sygnałów na poprzedzających odcinkach. [Zobacz](#moduł-wejściowy-stacji)|







