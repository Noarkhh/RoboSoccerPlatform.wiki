## Wymagania funkcjonalne

1. Podstawowe:
    - możliwość zahostowania rozgrywki jako jednorazowej poczekalni, gdzie gracze wybierają swoje nazwy i dołączają do wybranych drużyn
    - możliwość wyświetlania widoku poczekalni i składów drużyn na dużym ekranie widocznym dla wszystkich graczy
    - możliwość dostępu do panelu przez organizatora, pozwalającego na kontrolowanie rozgrywki (start, pauza, stop, naliczanie goli)
    - demokratyczna determinacja ruchów robotów na podstawie decyzji podejmowanych przez członków odpowiadających im drużyn
    - możliwość wyświetlenia na dużym ekranie różnych wskaźników i statystyk aktualizowanych w czasie rzeczywistym, dotyczących aktualnej rozgrywki
    - skomunikowanie klientów (przeglądarek) z serwerem poprzez WebSockety
    - skomunikowanie serwera z robotami przez Sockety <br><br>
    - możliwość złożenia, rozłożenia i przeniesienia boiska, żeby przygotowanie rozgrywki było proste, szybkie i wygodne.
    - możliwość przytwierdzenia rozłożonego boiska do ziemi, aby uniknąć konieczności pauzowania gry w celu poprawienia boiska.
    - boisko miało kształt wydłużonego oktagonu, żeby nie miało miejsc trudno dostępnych dla robotów (np. narożników)

2. Dodatkowe:
    - zbieranie z pomocą odczytów z sensorów (kamerka i lidar) informacji o położeniu robota i aktualnym stanie rozgrywki 
    - stworzenie modelu lub heurystyki pozwalającą na autonomiczną grę przez roboty

## Wymagania niefunkcjonalne

- sterowanie robotami realizowane za pomocą interfejsu dostępnego poprzez stronę internetową przystosowaną na urządzenia mobilne
- minimalne opóźnienie w reakcji robotów na polecenia graczy i organizatora przekazywane poprzez interfejs graficzny (mniej niż 200ms od zarejestrowania akcji do fizycznej reakcji robota)
- niezawodność połączenia sieciowego między komponentami systemu
- odpowiednie dobranie algorytmu agregującego akcje graczy mającego na celu maksymalizację satysfakcji z rozgrywki, mierzoną przez ankietowanie uczestników i testerów rozgrywek
- przystosowanie serwera do dynamicznego nawiązywania połączeń
- intuicyjność interfejsu graczy służącego do sterowania robotem <br><br>
- odporność boiska i robotów na zderzenia i inne uszkodzenia mechaniczne. 
- łatwość składania i rozkładania boiska.
- odpowiednie wielkość i proporcje murawy (około 2m x 1m).