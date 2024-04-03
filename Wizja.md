# Platforma sprzętowo-programowa do rozgrywek piłki robotów mobilnych

## Wizja produktu

Celem projektu jest stworzenie platformy umożliwijającej przeprowadzanie rozgrywek piłki robotów mobilnych. W grze biorą udział dwie drużyny, gdzie warunkiem wygranej jest zdobycie większej liczby bramek niż drużyna przeciwna. Tutaj podobieństwa do piłki nożnej się kończą, ponieważ na boisku każdą drużynę, zamiast piłkarzy, reprezentuje jeden robot, który jest zbiorowo kontrolowany przez członków drużyny.

W każdym momencie zachowanie robota jest determinowane poprzez agregację decyzji wszystkich członków drużyny przy pomocy odpowiedniego algorytmu. Gracze za pomocą intuicyjnego graficznego interfejsu składającego się z dwóch suwaków odpowiadających za regulację skrętu i prędkości wyrażają itencje co do oczekiwanego zachowania robota. Na podstawie "głosów" członków drużyny determinowany jest następny ruch robota.

Głównym założeniem i celem zabawy jest wynagradzanie zgrania członków drużyny w dynamicznym środowisku, jakim jest mecz piłki robotów. Robot kontrolowany przez dobrze współpracującą drużynę będzie miał większe szasne na wymanewrowanie przeciwników i umieszczenie piłki w bramce.

## Motywacja

Jednym z celów projektu jest urozmaicenie i uatrakcyjnienie wydarzeń promujących Akademię Górniczo-Hutniczą w Krakowie takich jak dni otwarte czy noc naukowców poprzez umożliwienie uczestnikom wzięcia udziału w rozgrywkach piłki nożnej robotów. Platforma do rozgrywek może również służyć jako narzędzie wykorzystywane podczas zajęć dydaktycznych. Daje ona również szerokie pole do wykonywania różnych badań behawioralnych i socjologicznych na różnych demografiach.

## Analiza ryzyka

Potencjalnymi zagrożeniami dla efektywnego rozwoju projektu mogą być:
- Poważniejsze uszkodzenia mechaniczne robotów i boiska (małe ryzyko przy odpowiedniej konstrukcji boiska)
- Zbyt duże opóźnienie komunikacji między:
  - telefonami graczy i serwerem (średnie ryzyko)
  - serwerem i robotami (średnie ryzyko)
  - potencjalnym sposobem przeciwdziałania jest ograniczenie maksymalnej liczby graczy biorących udział w jednej rozgrywce.
- Niewystarczająca prędkość serwera w przetwarzaniu i przekazywaniu poleceń graczy (W szczególności przy liczniejszych drużynach) - ten problem w którejkolwiek części procesu skutkowałaby opóźnioną reakcją robota na polecenia, co obniżałoby jakość rozgrywki i kontroli nad robotem. (małe ryzyko, przemyślany algorytm powinien zapobiec temu zagrożeniu)
- Poczucie niskiej sprawczości przez graczy i niska satysfakcja z rozgrywki na skutek:
  - za mało intuicyjnego sterowania (małe ryzyko)
  - złego algorytmu agregującego (średnie ryzyko)
  - sposobem na przeciwdziałanie temu zagrożeniu jest przeprowadzanie prób z pomocą testerów, którzy wyrażaliby opinie na temat satysfakcji z rozgrywki w jej aktualnym kształcie.