# Platforma sprzętowo-programowa do rozgrywek piłki robotów mobilnych

## Wizja produktu

Celem projektu jest stworzenie platformy umożliwiającej przeprowadzanie rozgrywek piłki robotów mobilnych. W grze biorą udział dwie drużyny, gdzie warunkiem wygranej jest zdobycie większej liczby bramek niż drużyna przeciwna. Tutaj podobieństwa do piłki nożnej się kończą, ponieważ na boisku każdą drużynę, zamiast piłkarzy, reprezentuje jeden robot, który jest zbiorowo kontrolowany przez członków drużyny.

W każdym momencie zachowanie robota jest determinowane poprzez agregację decyzji wszystkich członków drużyny przy pomocy odpowiedniego algorytmu. Gracze za pomocą intuicyjnego graficznego interfejsu, składającego się z dwóch suwaków odpowiadających za regulację skrętu i prędkości wyrażają intencje co do oczekiwanego zachowania robota. Na podstawie "głosów" członków drużyny determinowany jest następny ruch robota. 

Ponadto roboty mają również możliwość gry autonomicznej. W tym trybie robot nie jest sterowany przez żadnego gracza, lecz samodzielnie na podstawie informacji zebranych z posiadanych sensorów podejmuje decyzje o swoich działaniach w meczu. Daje to możliwość do przeprowadzenia rozgrywki w której drużyna graczy steruje jednym robotem, a drugi działa autonomicznie. Kto by pomyślał, że rozgrywka na miarę pojedynku Deep Blue z Garrym Kasparovem odbędzie się na boisku piłki nożnej robotów mobilnych.

Do gry wykorzystywane są dwa roboty JetRacer ROS AI Kit, posiadające liczne użyteczne systemy i układy. Znajdujące się na nim płytki o dużej mocy obliczeniowej, pozwalają na szybką komunikację sieciową jak i również dają możliwość dobrego działania algorytmów odpowiedzialnych za autonomiczną grę robota. Części takie jak kamera i lidar, pozwalają na sczytywanie licznych informacji z otoczenia robotów, które następnie mogą być przetworze i użyte przez wcześniej wspomniane algorytmy. 

Głównym założeniem i celem zabawy jest wynagradzanie zgrania członków drużyny w dynamicznym środowisku, jakim jest mecz piłki robotów. Robot kontrolowany przez dobrze współpracującą drużynę będzie miał większe szanse na wymanewrowanie przeciwników i umieszczenie piłki w bramce.

## Motywacja

Jednym z celów projektu jest urozmaicenie i uatrakcyjnienie wydarzeń promujących Akademię Górniczo-Hutniczą w Krakowie takich jak dni otwarte czy noc naukowców poprzez umożliwienie uczestnikom wzięcia udziału w rozgrywkach piłki nożnej robotów. Platforma do rozgrywek może również służyć jako narzędzie wykorzystywane podczas zajęć dydaktycznych. Daje ona również szerokie pole do wykonywania różnych badań behawioralnych i socjologicznych na różnych demografiach. Przykładowe badania mogłoby dotyczyć:
* Istotności komunikacji werbalnej w środowiskach gier zespołowych
* Skuteczności różnych strategii i podejść do podziału ról w zespole, np. Jeden kapitan wydający polecenia reszcie; Wszyscy działają intuicyjnie, brak specjalnej struktury; Podział na sterujących kierunkiem i prędkością

## Analiza ryzyka


Potencjalnymi zagrożeniami dla efektywnego rozwoju projektu mogą być:

1. Ryzyka związane z opóźnieniem:
    - Zagrożenie - Opóźnienie w komunikacji sieciowej między elementami platformy (małe ryzyko)
    - Rozwiązanie - Dobór odpowiedniej technologii z małym narzutem na szybkość komunikacji (sockety, websockety, longpolling)
    - Zagrożenie -  Niewystarczająca prędkość serwera w przetwarzaniu i przekazywaniu poleceń graczy - ten problem w którejkolwiek części procesu skutkowałaby opóźnioną reakcją robota na polecenia, co obniżałoby jakość rozgrywki i kontroli nad robotem. (małe ryzyko) 
    - Rozwiązanie - Odpowiednio zaprojektowana i zaprogramowana architektura serwera powinna zapobiec temu zagrożeniu
2. Ryzyka, dotyczące doświadczeń użytkownika (UX):
    - Zagrożenia:
      - Za mało intuicyjne sterowanie (małe ryzyko)
      - Zły algorytm agregujący (małe ryzyko)
    - Rozwiązanie - Przeprowadzanie prób z pomocą testerów, którzy wyrażaliby opinie na temat satysfakcji z rozgrywki w jej aktualnym kształcie
3. Ryzyka, dotyczące autonomicznego trybu działania robotów:
    - Zagrożenie - Problemy z interpretacją odczytów z kamery (średnie/duże ryzyko) i lidara (małe ryzyko)
    - Rozwiązanie - Zastosowanie odpowiednich bibliotek do przetwarzania obrazu i odczytów lidara
    - Zagrożenie - Model/Heurystyka odpowiedzialna za grę będzie nieskuteczna (ryzyko duże)
    - Rozwiązanie - Zbadanie istniejących rozwiązań, umożliwiających podobne działanie i stworzenie na ich podstawie naszego rozwiązania
4. Ryzyka związane z uszkodzeniami mechanicznymi:
    - Zagrożenie - Poważniejsze uszkodzenia mechaniczne robotów i boiska (małe ryzyko)
    - Rozwiązanie - Solidna konstrukcja boiska