# Raport bezpieczeństwa systemu: "System Rezerwy Federalnej"

-----------------------------------------------------------------

Zespół: <b>Houston</b>
- Maciej Kijko - 178081
- Michał Konieczny - 160408
- Paweł Prokop - 165090

Link do aplikacji: https://fed-app.azurewebsites.net/


Użytkownicy testowi:

| Typ użytkownika | nazwa użytkownika / hasło |
|-----------------|---------------------------|
| Administrator   | admin / admin             |
| Klient banku 1  | client1 / client1         |
| Klient banku 2  | client2 / client2         |
| Pracownik banku | emp / emp                 |



------------------------------------------------------------------



Raport podzielony został na 5 rozdziałów:
1. [Faza zbierania wymagań i projektowania](#1-faza-zbierania-wymagań-i-projektowania)
2. [Faza budowy oprogramowania](#2-faza-budowy-oprogramowania)
3. [Faza wdrożenia](#3-faza-wdrożenia)
4. [Analiza bezpieczeństwa wybranej biblioteki wykorzystanej w systemie](#4-analiza-bezpieczeństwa-wybranej-biblioteki-wykorzystanej-w-systemie)
5. [Podsumowanie](#5-podsumowanie)


Rozdział 1 zawiera przegląd bezpieczeństwa fazy zbierania wymagań oraz projektowania systemu w którym z użyciem
metodologii "STRIDE" zidentyfikowaliśmy zagrożenia, które powinny zostać zniwelowane już na tak wczesnym etapie tworzenia projektu.

Rozdział 2 zawiera ogólny oraz szczegółowy przegląd kodu implementacji zarówno części serwerowej jak i klienckiej systemu.

Rozdział 3 punktuje braki oraz zagrożenia w sposobie oraz mechanizmach wdrożenia systemu do infrastruktury produkcyjnej.

Rozdział 4 zawiera analizę bezpieczeństwa wybranej biblioteki użytej w systemie. Wybraną biblioteką jest framework "Spring",
a dokładniej moduły "core" w wersji "6.1.2" oraz "security" w wersji "6.2.1".

Rozdział 5 to podsumowanie i ogólna ocena ryzyka wdrożenia aktualnej implementacji systemu

## 1. Faza zbierania wymagań i projektowania

Przegląd bezpieczeństwa fazy zbierania wymagań i projektowania systemu
których wynikiem są dokumenty [Wymagania](./Wymagania.md) oraz
[Projekt i architektura](./Projekt-i-architektura.md)

### 1.1. Wymagania bezpieczeństwa

Dokument [Wymagania](./Wymagania.md) prócz samych wymagań funkcjonalnych aplikacji,
w rozdziale 3 opisuje również wymagania bezpieczeństwa jakie system powinien spełniać.

### 1.2. Identyfikacja zagrożeń

Posługując się metodologią kategoryzacji zagrożeń systemów informatycznych
[STRIDE](https://en.wikipedia.org/wiki/STRIDE_(security)) 
 opracowanej
przez inżynierów Microsoft w 1990r. zidentyfikowane zagrożenia zostały pogrupowane na sześć grup: 
- Podszywanie się (ang. Spoofing)
- Modyfikacja danych (ang. Tampering)
- Zaprzeczenie (ang. Repudiation)
- Wyciek poufnych informacji (ang. Information disclosure)
- Odmowa usługi z uwagi na brak zasobów (ang. Denial of service)
- Podniesienie uprawnień (ang. Elevation of privilege)


<h4 style="font-size: 20px"> 1.2.1. Podszywanie się (ang. Spoofing) </h4>

<b>a) Kradzież tożsamości (ang. User Identity Spoofing)</b>

<b>Opis zagrożenia:</b> Atakujący wykorzystuje kradzone dane uwierzytelniające do podszycia się pod danego użytkownika.
Dane uwierzytelniające mogą zostać zdobyte w skutek udanego ataku typu "Phishing" bądź ataku brutalnej siły na mechanizm
uwierzytelniania aplikacji.

<b>Propozycje na ograniczenia ryzyka:</b>
1. Implementacja uwierzytelniania wieloskładnikowego
2. Wymuszenie silnych haseł użytkowników
3. Blokowanie kont użytkowników po kilku nieudanych próbach logowania

<b>Przyjęta strategia:</b> Ryzyko częściowo zredukowane - System wymusza silne hasła użytkowników, lecz nie jest zabezpieczony
przed atakami brutalnej siły oraz nie implementuje uwierzytelniania wieloskładnikowego.
Powodem braków jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.

<b>b) Kradzież sesji (ang. Session Hijacking)</b>

<b>Opis zagrożenia:</b> Atakujący kradnie bądź przewiduje/zgaduje żeton sesji użytkownika przejmując jego sesje 
aplikacji internetowej

<b>Propozycje na ograniczenie ryzyka:</b>
1. Szyfrowanie (odpowiednio silne) komunikacji pomiędzy komponentami systemu
2. Odpowiednia konfiguracja "Cookies" przeglądarki - m.in. flaga "HttpOnly"
3. Mechanizm uwierzytelniania oparty o żeton z ograniczonym czasem życia

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje implementacje wszystkich z wyżej wymienionych propozycji

<b>c) Ataki typu XSS (and. Cross-site Scripting)</b>

<b>Opis zagrożenia:</b> Atakujący wstrzykuje odpowiednio spreparowany kod do systemu, który później wykonywany
przez użytkowników wymusza konkretne aktywności jak i również może przesyłać dane
wrażliwe do zewnętrznego źródła.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Polityka ograniczenia zaufania do danych wejściowych wprowadzanych przez użytkowników systemu
2. Mechanizmy sprawdzania poprawności oraz czyszczenia (ang. sanitization) danych wejściowych
3. Konfiguracja nagłówka CSP (Content Security Policy)

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt systemu przewiduje implementacje wszystkich z wyżej wymienionych propozycji


<h4 style="font-size: 20px"> 1.2.2. Modyfikacja danych (ang. Tampering)</h4>

<b>a) Atak typu "Man-in-the-Middle"</b>

<b>Opis zagrożenia:</b> Atakujący przechwytuje i modyfikuje nieszyfrowaną 
komunikacje pomiędzy komponentami systemu.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Szyfrowanie całej komunikacji pomiędzy komponentami systemu

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje użycie TLS w obu przypadkach komunikacji tj.
Przeglądarka - serwer aplikacyjny oraz serwer aplikacyjny - baza danych

<b>b) Atak typu "SSL stripping"</b>

<b>Opis zagrożenia:</b> W ataku "SSL stripping" atakujący doprowadza przeglądarkę użytkownika do przejścia z protokołu 
szyfrowanego HTTPS na HTTP, co umożliwia mu później atak "Man-in-the-Middle".

<b>Propozycje na ograniczenie ryzyka:</b>
1. Konfiguracja HSTS (HTTP Strict Transport Security)

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje konfiguracje HSTS oraz przekierowanie
wszystkich zapytań HTTP na HTTPS w serwerze HTTP

<h4 style="font-size: 20px"> 1.2.3. Zaprzeczenie (ang. Repudiation)</h4>

<b>a) Nieautoryzowane dodanie, blokowanie czy nadanie praw użytkownikowi przez Administratora</b>

<b>Opis zagrożenia:</b> Administrator ma pełną kontrolę nad tworzeniem/blokowaniem użytkowników w systemie,
co może prowadzić do nadużyć ze strony osób pełniących tę funkcję.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Implementacja mechanizmów rejestrujących aktywność użytkowników w systemie
2. Implementacja mechanizmu zezwoleń zintegrowanego z operacjami na użytkownikach, tak aby każda
operacja wymagała akceptacji przełożonego lub osoby trzeciej

<b>Przyjęta strategia:</b> Akceptacja ryzyka - z uwagi na edukacyjny charakter projektu powyższe
propozycje nie zostały uwzględnione w projekcie

<h4 style="font-size: 20px"> 1.2.4. Wyciek poufnych informacji (ang. Information disclosure)</h4>

<b>a) Wyciek danych wrażliwych</b>

<b>Opis zagrożenia:</b> System oprócz danych kont użytkowników przechowuje również dane wrażliwe 
o użytkownikach takie jak imię i nazwisko. Dane te są atrakcyjne dla atakujących i mogą zostać wykradzione na
skutek luki bezpieczeństwa w systemie lub nawet w sposób fizyczny np. kradzież dysku maszyny 
obsługującej bazę danych systemu.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Szyfrowanie danych podczas transmisji/komunikacji
2. Szyfrowanie danych w spoczynku - szyfrowanie dysków

<b>Przyjęta strategia:</b> Ryzyko częściowo zredukowane / cześciowo przeniesione na serwis bazy danych
ElephantSQL - Dane w transmisji będą silnie szyfrowane, natomiast w spoczynku (w bazie danych) 
część odpowiedzialności przeniesiona została na dostawcę usługi bazy danych, który zapewnia szyfrowanie.

Dodatkowym czynnikiem zwiększającym ryzyko wycieku jest to, że korzystamy z darmowego planu ElephantSQL.
Serwer bazy danych systemu jest współdzielony z innymi darmowymi użytkownikami platformy.
Z uwagi na edukacyjny charakter projektu jest to ryzyko, które akceptujemy.

<b>b) Wyciek szczegółów implementacyjnych systemu w komunikatach błędów</b>

<b>Opis zagrożenia:</b> Zbyt szczegółowe komunikaty o błędach ujawniające szczegóły
implementacyjne systemu (np. użyte technologie) 
ułatwiają atakującym wyszukiwanie luk bezpieczeństwa

<b>Propozycje na ograniczenie ryzyka:</b>
1. System zwraca absolutne minimum lub brak informacji o błędzie dla użytkownika.
Szczegóły błędów logowane są w specjalnym logu dostępnym jedynie dla administratorów
infrastruktury systemu.

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Wymagania bezpieczeństwa systemu przewidują
implementację wyżej wymienionej propozycji

<h4 style="font-size: 20px"> 1.2.5. Odmowa usługi z uwagi na brak zasobów (ang. Denial of service)</h4>

<b>a) Atak typu "Distributed Denial of Service - DDoS"</b>

<b>Opis zagrożenia:</b> Atak "DDoS" ma na celu przeciążenie systemu poprzez generowanie dużej
ilości sztucznego ruchu sieciowego z wielu miejsc, imitując użytkowników korzystających z systemu.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Implementacja mechanizmów wykrywających i chroniących przed atakami DDoS 
tj. np. limity na liczbę żądań w danym czasie dla danego adresu IP
2. Zapewnienie nadmiarowej infrastruktury zdolnej obsłużyć skokowy wzrost ruchu użytkowników

<b>Przyjęta strategia:</b> Akceptacja ryzyka / Ryzyko częściowo zredukowane - System nie przewiduje mechanizmów wykrywających/chroniących
przed tego typu atakami, jednakże architektura systemu jest skalowalna więc daje to możliwość
łatwego zapewnienia nadmiarowej infrastruktury bez znacznych modyfikacji w systemie.

<h4 style="font-size: 20px"> 1.2.6. Podniesienie uprawnień (ang. Elevation of privilege)</h4>

<b>a) Podniesienie uprawnień poprzez atak wstrzykiwania kodu SQL (ang. SQL Injection)</b>

<b>Opis zagrożenia:</b> System korzystający z relacyjnej bazy danych oraz korzystający z 
danych wejściowych użytkowników w zapytaniach do takiej bazy - 
jest narażony na ataki typu
"SQL Injection". Atakujący, który znalazł taką lukę zyskuje pełną dowolność w manipulacji 
bazą danych

<b>Propozycje na ograniczenie ryzyka:</b>
1. Użycie funkcjonalności bazy danych "Prepared Statements" w zapytaniach SQL
2. Ograniczenie do minimum praw użytkownika bazy danych wykorzystywanego w aplikacji serwerowej

<b>Przyjęta strategia:</b> Ryzyko zredukowane - wymagania bezpieczeństwa uwzględniają wyżej wymienione propozycje

## 2. Faza budowy oprogramowania

### 2.1. Ogólny przegląd kodu

#### 2.1.1. Aplikacja serwerowa
Aplikacja serwerowa została napisana w języku Java, przy użyciu bardziej dynamicznego języka Groovy.
Działa na środowisku uruchomieniowym Javy w wersji 17 i korzysta z frameworka "Spring", a dokładniej z jego reaktywnego modułu Spring WebFlux. 

Ze względu na reaktywny charakter systemu, kod aplikacji może być trudniejszy do zrozumienia.

Struktura klas aplikacji została uporządkowana w następujące pakiety:
1. **pl.edu.prz.baw.houston.fed**: Klasy odpowiedzialne za globalną konfigurację aplikacji
2. **pl.edu.prz.baw.houston.fed.auth**: Klasy konfiguracyjne uwierzytelniania i autoryzacji, głównie w oparciu o Spring Security
3. **pl.edu.prz.baw.houston.fed.money**: Klasy związane z logiką finansową, taką jak konta klientów i przelewy
4. **pl.edu.prz.baw.houston.fed.usermgmt**: Klasy zawiązane z logiką zarządzania użytkownikami przez administratorów
5. **pl.edu.prz.baw.houston.fed.db**: Pomocnicze klasy do komunikacji z relacyjną bazą danych, wygenerowane automatycznie przez wtyczkę Gradle dla biblioteki Jooq i
dodane ręcznie do repozytorium

Konfiguracja aplikacji w formacie `.properties` znajduje się w katalogu `src/main/resources`.
Dodatkowo, w pliku `src/main/resources/db/schema.sql` znajduje się zbiór zapytań SQL do inicjalizacji schematu bazy danych.
Aplikacja nie wykorzystuje żadnego z dostępnych narzędzi wersjonowania bazy danych

Komunikacja z relacyjną bazą danych odbywa z użyciem framework'a Jooq zintegrowanego z framework'iem Spring.
Projekt jest kompilowany/budowany przy użyciu narzędzia Gradle do pojedynczego pliku `.jar` (tzw. "fat jar"), 
zawierającego zarówno pliki klas stworzone na potrzeby systemu, jak i wszystkie zależności aplikacji. 
Dzięki takiemu rozwiązaniu uruchomienie aplikacji jest bardzo proste i sprowadza się do wykonania polecenia `java -jar aplikacja.jar`

W folderze `docs` znajduje się dokumentacja OpenAPI 3, opisująca interfejs HTTP aplikacji zorganizowany w myśl
wzorca REST API

#### 2.1.2. Aplikacja kliencka
Aplikacja kliencka jest prostą aplikacją napisaną w języku JavaScript z użyciem frameworka "React". Uruchamianie projektu lokalnie
oraz budowa artefaktów produkcyjnych odbywa się poprzez NPM (Menadżer pakietów Node) oraz środowisko uruchomieniowe Node w wersji 20.

Widoki zaimplementowane zostały jako `komponenty funkcyjne` stylowane kaskadowym arkuszem styli CSS.
Komunikacja z aplikacją serwerową odbywa się za pośrednictwem popularnej biblioteki `Axios`, która to z kolei wykorzystuje
`Fetch API` przeglądarki internetowej.

Zasoby końcowe (artefakty) tj. główny plik `index.html` oraz zbiór zminifikowanych plików `.js` umieszczane są w 
wewnątrz pliku `.jar` aplikacji serwerowej i serwowane są przez serwer HTTP w nią wbudowany

### 2.2. Szczegółowy przegląd kodu

### 2.2.1. Znalezione podatności aplikacji serwerowej

| #       | Nazwa                                                                                      | Poziom ryzyka | Wyjaśnienie                                                                                                                                                                                                                                                                                                           | Wystąpienie                                                                                                 | Propozycja naprawy                                                                                                                                                                           |
|---------|--------------------------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2.2.1.1 | Brak weryfikacji polityki silnego hasła                                                    | WYSOKI        | Logika rejestracji nie weryfikuje siły hasła określonego dla użytkownika przy jego dodawaniu przez Administratora                                                                                                                                                                                                     | Klasa: "pl.edu.prz.baw.houston.fed.usermgmt.UserManagementHandler", Metoda: "post"                          | Implementacja logiki weryfikującej minimalną siłę hasła tj. długość minimalna 10 znaków, zawiera jedną cyfrę oraz znak specjalny                                                             |
| 2.2.1.2 | Brak funkcjonalności zmiany hasła oraz mechanizmów wymuszających regularną jego zmianę     | WYSOKI        | Brak możliwości zmiany hasła użytkownika może powodować poważne zagrożenie w przypadku np. wycieku hasła. Wielu użytkowników stosuje jedno hasło do wszystkich serwisów z których korzysta. Prawdopodobieństwo wycieku zawsze jest wysokie. Użytkownik powinien mieć łatwą i szybką możliwość zmiany hasła do systemu | -                                                                                                           | Implementacja funkcjonalności                                                                                                                                                                |
| 2.2.1.3 | Interfejs REST API obsługujący logowanie podatny na atak brutalnej siły (ang. brute force) | WYSOKI        | Atakujący ma nieograniczoną możliwość wywoływania interfejsu logowania z błędnym hasłem co może prowadzić do jego odgadnięcia bądź też obciążenia serwera (atak "DoS - Denial of Service")                                                                                                                            | Klasa: "pl.edu.prz.baw.houston.fed.auth.JwtAuthFilter" oraz "pl.edu.prz.baw.houston.fed.auth.SignInHandler" | System powinien zliczać liczbę nieudanych prób uwierzytelniania i blokować konto (oraz możliwość wywołania mechanizmu uwierzytelniania) w przypadku 5-ciu nieudanych prób w ciągu 60 sekund. |
| 2.2.1.4 | Brak uwierzytelniania dwuskładnikowego                                                     | ŚREDNI        | Jednoskładnikowe uwierzytelnianie nie jest wystarczające w systemie przetwarzającym dane wrażliwe                                                                                                                                                                                                                     | -                                                                                                           | Implementacja dodatkowej metody uwierzytelniania użytkowników np. kod SMS                                                                                                                    |
| 2.2.1.5 | Brak weryfikacji danych wejściowych                                                        | ŚREDNI        | W implementacji znaleziono wiele braków w mechanizmach kontroli danych wejściowych jak i samej bazie danych, co może prowadzić do niepoprawności w działaniu systemu                                                                                                                                                  | Klasa: "pl.edu.prz.baw.houston.fed.money.TransfersHandler", Metoda: "post"                                  | Implementacja odpowiednich mechanizmów kontroli danych wejściowych                                                                                                                           |
| 2.2.1.6 | Braki w logowaniu istotnych akcji w systemie                                               | NISKI         | W implementacji systemu brak odpowiedniego logowania akcji użytkowników. Informacje te nie są gromadzone w bazie danych ani głównym logu aplikacji                                                                                                                                                                    | Cały kod                                                                                                    | Implementacja odpowiedniego logowania do głównego logu aplikacji jak i gromadzenia logów audytowych w bazie danych                                                                           |
 
### 2.2.2. Odporność aplikacji serwerowej
| #       | Nazwa                                      | Wyjaśnienie                                                                                                                                                                                                                                                                                                                                                                 | Wystąpienie                                                                        |
|---------|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| 2.2.2.1 | Odporność na CSRF                          | Poprawna konfiguracja nagłówków CORS (Cross-Origin Resource Sharing) zabezpiecza aplikację przed niektórymi wariantami ataków CSRF                                                                                                                                                                                                                                          | Klasa: "pl.edu.prz.baw.houston.fed.SecurityConfig", Metoda: "apiFilterChain"       |
| 2.2.2.2 | Autoryzacja                                | Interfejs REST API został poprawnie zaprojektowany oraz zaimplementowany. Autoryzacja zaimplementowano z użyciem sprawdzonego i popularnego rozwiązania Spring Security                                                                                                                                                                                                     | Klasa: "pl.edu.prz.baw.houston.fed.SecurityConfig", Metoda: "apiFilterChain"       |
| 2.2.2.3 | Sesja użytkownika                          | Sesja użytkownika została poprawnie zaimplementowana z użyciem sprawdzonego wzorca żetonów dostępu "JWT". Czas życia żetonu (długość sesji użytkownika) wynosi godzinę, co zwiększa bezpieczeństwo w przypadku kradzieży żetonu. Żeton podpisywany jest z użyciem bezpiecznego algorytmu haszującego "SHA-512", który zapewnia wystarczające bezpieczeństwo jego sygnatury. | Klasa: "pl.edu.prz.baw.houston.fed.auth.JWT"                                       |
| 2.2.2.4 | Haszowanie danych wrażliwych               | Para nazwa użytkownika i hasło służące do uwierzytelniania użytkownika przechowywane są w bazie danych w formie zahaszowanej. Haszowanie przeprowadzane jest z użyciem bezpiecznego algorytmu SHA-256                                                                                                                                                                       | Klasa: "pl.edu.prz.baw.houston.fed.usermgmt.UserManagementHandler", Metoda: "post" |
| 2.2.2.5 | Odporność na ataki typu "SQL Injection"    | Aplikacja korzysta z biblioteki JOOQ przy komunikacji z bazą danych. Biblioteka ta z kolei korzysta z funkcjonalności bazy danych "Prepared Statements" co czyni system niewrażliwym na tego typu ataki                                                                                                                                                                     | Cały kod                                                                           |
| 2.2.2.6 | Poprawna obsługa błędów                    | Domyślna konfiguracja framework'a Spring zapewnia ukrycie szczegółów błędów jeśli takowe wystąpią. Poza błędnym statusem odpowiedzi HTTP 500 i krótką wiadomością o błędzie żaden ze szczegółów implementacyjnych nie jest ujawniany                                                                                                                                        | Cały kod                                                                           |
| 2.2.2.7 | Funkcjonalność blokowania dostępu do konta | Zaimplementowano możliwość blokowania konta dowolnego użytkownika przez Administratora, co zwiększa bezpieczeństwo w przypadkach kradzieży dostępu to konta                                                                                                                                                                                                                 | Klasa: "pl.edu.prz.baw.houston.fed.auth.JwtAuthFilter"                             |

### 2.2.3. Znalezione podatności aplikacji klienckiej

| #        | Nazwa                                              | Poziom ryzyka | Wyjaśnienie                                                                                                                                                                                                    | Wystąpienie | Propozycja naprawy                                                                                  |
|----------|----------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-----------------------------------------------------------------------------------------------------|
| 2.2.3.1. | Zwiększone ryzyko kradzieży żetonu sesji           | WYSOKI        | Żeton sesji w aplikacji klienckiej składowany jest w pamięci "Local Storage" przeglądarki, co nie jest najlepszym miejscem na tego typu dane z uwagi na łatwy dostęp w przypadku pomyślnego ataku np. typu XSS | plik "auth.js", linia 5        | Ciastka (cookies) są bezpieczniejszym miejscem na żetony sesji                                      |
| 2.2.3.2. | Brak sprawdzania poprawności danych w formularzach | NISKIE        | Żaden z formularzy nie sprawdza poprawności danych przed wysłaniem ich do serwera                                                                                                                              | Każdy z formularzy        | Implementacja mechanizmów kontroli danych w przeglądarce - jeszcze zanim zostaną wysłane do serwera |

## 3. Faza wdrożenia

Aplikację wdrożono w chmurze publicznej Azure z użyciem ofety "AppService". Jak opisano w podrozdziale "2.1. Ogólny przegląd
kodu" ostatecznym artefaktem aplikacji jest pojedyńczy plik `.jar` zawierający wszystko, co potrzebne aby uruchomić aplikację.

Podczas przeglądu konfiguracji wdrożenia wykazano kilka braków mogących powodować mniejsze lub większe zagrożenie bezpieczeństwa
systemu:

| #      | Nazwa                                                                                                                                  | Poziom ryzyka | Wyjaśnienie                                                                                                                                                                                                                                                                                                                                                                                                                                              | Propozycja naprawy                                                                                                                                                                                                                                             |
|--------|----------------------------------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 3.2.1. | Brak wymuszenia SSL w komunikacji z bazą danych                                                                                        | WYSOKIE       | Konfiguracja połączenia z bazą danych zawiera domyślną wartość parametru odpowiadającego za szyfrowaną komunikację (SSL). Domyślna wartość dopuszcza komunikację nieszyfrowaną w przypadku problemu z konfiguracją certyfikatów co znacznie zwiększa ryzyko podsłuchu i fałszowania przez atakującego. Dodatkowo, ryzyko jest potęgowane faktem, że komunikacja pomiędzy aplikacją serwerową, a bazą danych odbywa się za pośrednictwem sieci publicznej | Należy skonfigurować połączenie z bazą danych tak, aby wymuszano szyfrowanie SSL. W przypadku problemu z certyfikatem, aplikacja powinna zakończyć działanie z błędem już podczas uruchamiania                                                                 |
| 3.2.2. | Zwiększone ryzyko strat w przypadku ataku typu SQL injection oraz w przypadku błędów programistycznych w zapytaniach do bazy danych    | WYSOKIE       | Użytkownik bazy danych używany przez system w czasie działania aplikacji (runtime) ma nieograniczone prawa dostępu do instancji bazy danych, co może prowadzić do strat w wyniku błędów lub skutecznych ataków na warstwę danych                                                                                                                                                                                                                         | Użytkownik bazy danych powinien posiadać minimalny zbiór uprawnień niezbędnych do poprawnego działania systemu. Przedewszystkim nie powinien mieć uprawnień edycji schematu bazy danych                                                                        |
| 3.2.3. | Sekretne wartości w plikach konfiguracyjnych                                                                                           | ŚREDNIE       | Artefakt aplikacji zawiera plik `.properties` zawierający sekretne wartości tj. hasło do bazy danych czy hasło używane do szyfrowania żetonów dostępu. Takie rozwiązanie generuje ryzyko wycieku haseł w przypadku przechwycenia artefaktu przez atakującego                                                                                                                                                                                             | Wszelkie sekretne wartości konfiguracyjne powinny być przechowywane w odpowiednim dla nich miejscu jak np. sejf zintegrowany ze środowiskiem aplikacji. Przykładem popularnej technologii bezpiecznego przechowywania sekretnych wartości jest HashiCorp Vault |
| 3.2.4. | Zwiększone ryzyko strat w przypadku podwyższenia uprawnień w wyniku podatności typu RCE (Remote Code Execution) w aplikacji serwerowej | ŚREDNIE       | Brak konfiguracji "Java Security Manager" (opcja -Djava.security.manager) zwiększa ryzyko strat w przypadku wystąpienia w aplikacji podatności RCE. "Java Security Manager" ogranicza możliwości procesu maszyny wirtualnej Javy na hoście, zabraniając dostępu do krytycznych/wrażliwych części systemu. Jest to dodatkowa warstwa zabezpieczeń ograniczająca straty w przypadku kompromitacji aplikacji serwerowej                                     | Należy skonfigurować "Java Security Manager"                                                                                                                                                                                                                   |

## 4. Analiza bezpieczeństwa wybranej biblioteki wykorzystanej w systemie

> **_Wybrana biblioteka:_** Spring Framework 

W wyniku analizy podatności w Spring, zidentyfikowano lukę w wersjach 6.0.15 i 6.1.2. Jeśli atakujący dostarczy specjalnie spreparowane żądanie HTTP, może doprowadzić do wyczerpania zasobów i przerwy w działaniu usługi (DoS*). 
Podatność dotyczy aplikacji, które korzystają z Spring MVC oraz klas Spring Security w wersji 6.1.6+ lub 6.2.1+.

W przypadku naszego systemu, wykorzystany został moduł Spring Core 6.1.2 oraz moduł Spring Security Core 6.2.1, przez co istnieje ryzyko wystąpienia ataku DoS. 

Aby zniwelować ryzyko, zalecane jest, aby zaktualizować moduły przynajmniej do wersji odpowiednio 6.1.3 oraz 6.2.2 

<i>Źródło: https://spring.io/security/cve-2024-22233</i>

* ***Atak DoS (Denial of Service)*** to metoda którą posługują się cyberprzestępcy w celu uniemożliwia użytkownikom dostępu do usługi. Najczęściej dzieje się to poprzez przeciążenie zasobów fizycznych serwera świadczącego usługę lub przeciążenie połączeń sieciowych.  Przeciążenie fizycznych zasobów usługi z powodu występowania wielu żądań w tak krótkim czasie, wypełnia całą dostępną pamięć, spowalnia przetwarzanie lub wyczerpuje przestrzeń dyskową. W skrajnych przypadkach może to doprowadzić nawet do uszkodzenia fizycznych elementów obsługujących te zasoby.


## 5. Podsumowanie

Wymagania, projekt systemu oraz przyjęte polityki bezpieczeństwa zostały zdefiniowane prawidłowo z uwzględnieniem najlepszych
praktyk bezpieczeństwa aplikacji internetowych. Sama implementacja oraz wdrożenie pozostawia wiele do życzenia w kontekście
bezpieczeństwa. Brak dbałości o dobre praktyki, jakość kodu oraz podatności w zależnościach wykluczają system z jakiegokolwiek
publicznego bądź nawet wewnątrz organizacyjnego wdrożenia.

