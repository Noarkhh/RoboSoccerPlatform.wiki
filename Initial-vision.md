# Platforma sprzętowo-programowa do rozgrywek piłki robotów mobilnych

## Wizja produktu

Celem projektu jest stworzenie platformy umożliwijającej przeprowadzanie rozgrywek piłki robotów mobilnych. W grze biorą udział dwie drużyny, gdzie warunkiem wygranej jest zdobycie większej liczby bramek niż drużyna przeciwna. Tutaj podobieństwa do piłki nożnej się kończą, ponieważ na boisku każdą drużynę, zamiast piłkarzy, reprezentuje jeden robot, który jest zbiorowo kontrolowany przez członków drużyny.

W każdym momencie zachowanie robota jest determinowane poprzez agregację decyzji wszystkich członków drużyny przy pomocy odpowiedniego algorytmu. Gracze za pomocą intuicyjnego graficznego interfejsu składającego się z dwóch suwaków odpowiadających za regulację skrętu i prędkości przesyłają do serwera sterującego itencje co do oczekiwanego zachowania robota.

Serwer przyjmuje te informacje i w sposób większościowy, podliczając "głosy" członków drużyny, determinuje następny ruch robota, który jest do niego przesyłany.

Głównym założeniem i celem zabawy jest wynagradzanie zgrania członków drużyny w dynamicznym środowisku, jakim jest mecz piłki robotów. Robot kontrolowany przez dobrze współpracującą drużynę będzie miał większe szasne na wymanewrowanie przeciwników i umieszczenie piłki w bramce.

## Motywacja

Celem projektu jest urozmaicenie i uatrakcyjnienie wydarzeń promujących Akademię Górniczo-Hutniczą w Krakowie takich jak dni otwarte czy noc naukowców poprzez umożliwienie uczestnikom wzięcia udziału w rozgrywkach piłki nożnej robotów.

## Analiza ryzyka

Potencjalnymi zagrożeniami dla efektywnego rozwoju projektu mogą być:
- Poważniejsze uszkodzenia mechaniczne robotów i boiska
- Niewystarczająca prędkość przesyłu informacji między:
  - telefonami graczy i serwerem 
  - serwerem i robotami
- Niewystarczająca prędkość serwera w przetwarzaniu i przekazywaniu poleceń graczy (W szczególności przy liczniejszych drużynach) - ten problem w którejkolwiek części procesu skutkowałaby opóźnioną reakcją robota na polecenia, co obniżałoby jakość rozgrywki i kontroli nad robotem.
- Poczucie niskiej sprawczości przez graczy i niska satysfakcja z rozgrywki na skutek:
  - Za mało intuicyjnego sterowania
  - Złego algorytmu agregującego
  - Braku zgrania i umiejętności 