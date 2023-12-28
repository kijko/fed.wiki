## 1. Cel projektu
Celem projektu jest stworzenie prostego systemu bankowości internetowej obsługującego klientów banku, dając im możliwość dokonywania przelewów środków pomiędzy sobą

## 2. Wymagania funkcjonalne

### 2.1. Rodzaje użytkowników 

Aplikacja rozróżnia dwa typy użytkowników:
1. **Klient** - zlecający operację na koncie
2. **Bankier** - akceptujący/odrzucający daną operację
3. **Administrator** - dodający użytkowników oraz nadający im uprawnienia (role)

### 2.2. Kluczowe funkcjonalności klienta
- Widok danych użytkownika tj. imię, nazwisko, numer konta, stan konta
- Formularz zlecenia przelewu
- Widok historii przelewów ze szczegółami każdego z nich tj. data przelewu, status (zaksiegowany/odrzucony), kwota

### 2.3. Kluczowe funkcjonalności bankiera
- Widok przelewów wszystkich użytkowników, które oczekują zaksięgowania. Użytkownik ma opcje zaksięgowania bądź odrzucenia (bez podania przyczyny) każdego z nich
- Historia decyzji ze szczegółami każdego z przelewów

### 2.4. Kluczowe funkcjonalności Administratora
- Dodawanie nowych użytkowników z daną rolą w systemie (Klient lub Bankier)
- Blokowanie użytkowników

### 2.4. Diagram przypadków użycia

![use-case-diagram](https://github.com/kijko/fed/blob/master/docs/use-case-diagram.jpg?raw=true)

## 3. Wymagania bezpieczeństwa

### 3.1. Uwierzytelnianie oraz sesja
- W przypadku logowania z hasłem - hasło powinno zawierać conajmniej 10 znaków, w tym conajmniej jedną cyfrę oraz znak specjalny
- Użytkownik powinien mieć obowiązek regularnej zmiany hasła
- Implementacja mechanizmu blokowania konta użytkownika po 5ciu nieudanych próbach logowania w ciągu 60 sekund
- Implementacja uwierzytelniania dwuskładnikowego
- Implementacja wszelakich środków bezpieczeństwa związanych z zapytaniami HTTP wspieranych przez 
przeglądarki internetowe. Np. nagłówki CSP (Content Security Policy), HSTS, CORS czy flaga "HttpOnly" dla "Cookies"

### 3.2. Upoważniony dostęp
- Każdy z użytkowników nie ma prawa dostępu do informacji/akcji innych użytkowników z wyjątkiem Administratorów
- Każdy przelew wykonany w aplikacji musi zostać zaksięgowany bądź odrzucony przez pracownika banku
- Implementacja mechanizmu ograniczającego długość sesji użytkownika w celu zapobiegania nieupoważnionemu dostępowi
- Użytkownik techniczny bazy danych, wykorzystywany w aplikacji serwerowej do manipulacji bazą danych
powinien mieć ograniczone prawa do minimum potrzebnych do działania aplikacji.

### 3.3. Ochrona danych
- Wszystkie dane przesyłane przez sieć muszą być zabezpieczone przez podsłuchem oraz zmianą przez osoby trzecie
- Wszystkie dane wrażliwe składowane przez system przechowywane są w formie "zahaszowanej" badź zaszyfrowanej tak, aby uniemożliwić dostęp do danych w przypadku nieautoryzowanego dostępu
- Minimalizm - system przyjmuję oraz przechowuje minimalna ilość danych użytkownika potrzebnych do zapewnienia usługi 
- Minimalne wymagania dotyczące algorytmów szyfrowania/protokołów komunikacji 
a) W przypadku użycia protokołu HTTP powinien być użyty HTTPS z TLS w wersji min. 1.3
b) W razie potrzeby szyfrowania symetrycznego powinien być użyty algorytm "AES256"
c) W razie potrzeby szyfrowania z kluczem publicznym powinien zostać użyty RSA z kluczem długości 2048bit
d) W razie potrzeby "haszowania" powinien zostać użyty algorytm "SHA-256"

### 3.4. "Walidacja" danych wejściowych
- Wszystkie dane wejściowe wprowadzane przez użytkowników są sprawdzane przynajmniej po stronie serwera
- W zapytaniach do bazy danych, gdzie możliwe, używać funkcjonalności "Prepared Statements"

### 3.5. Obsługa błędów
- Błędy zgłaszane przez aplikację kliencką jak i serwerową nie zawierają żadnych szczegółów implementacyjnych oprócz krótkiej wiadomości o błędzie

### 3.6. Monitorowanie systemu
- System gromadzi szczegółowe dane o kluczowych akcjach wykonywanych przez użytkowników
- System gromadzi dane o błędach wewnętrznych systemu. Dane te nie powinny zawierać danych wrażliwych użytkowników

### 3.7. Konfiguracja, wdrożenia i infrastruktura
- Sekretne wartości konfiguracji tj. hasła do bazy danych nie powinny znajdować się w plikach konfiguracyjnych w niezaszyfrowanej formie
- Pliki konfiguracyjne środowisk aplikacji powinny być zabezpieczone przed nieupoważnionym dostępem
- Wdrożenie/aktualizacja aplikacji powinna być łatwa oraz automatyczna w celu uniknięcia błędów ludzkich skutkujących lukami bezpieczeństwa
- Automatyczne wdrożenia powinny być zintegrowane z automatycznymi narzędziami statycznej oraz dynamicznej analizy kodu w celu wykrycia potencjalnych luk bezpieczeństwa
- Oprócz środowiska końcowego (produkcyjnego) w procesie powinno istnieć przynajmniej jedno dodatkowe środowisko imitujące środowisko końcowe służące testowaniu. Środowisko to nie powinno zawierać żadnych danych prawdziwych użytkowników
- Zapewnienie nadmiarowej infrastruktury w celu zapewnienia wysokiej dostępności systemu 
- Konfiguracja firewall tak, aby zezwolić jedynie na komunikacje protokołami i portami wymaganymi przez system
- System posiada procedury: 
a) na wypadek naruszenia bezpieczeństwa systemu 
b) regularnego tworzenia kopii zapasowych
c) przywracania systemu na wypadek krytycznych awarii

### 3.8. Testy logiki biznesowej
- Automatyczne testy jednostkowe oraz integracyjne testujące logikę biznesową

### 3.9. Testy aplikacji klienckiej
- Automatyczne testy sprawdzające interfejs użytkownika

### 3.10. Testy aplikacji serwerowej
- Automatyczne testy sprawdzające poprawność odpowiedzi serwera