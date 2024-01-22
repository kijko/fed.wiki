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

### 2.1. Analiza kodu

#### 2.1.1. Aplikacja cliencka
todo

#### 2.1.2. Aplikacja serwerowa
Aplikacja serwerowa została napisana w języku Java, przy użyciu bardziej dynamicznego języka Groovy.
Działa na środowisku uruchomieniowym Javy w wersji 17 i korzysta z frameworka Spring, a dokładniej z jego reaktywnego modułu Spring WebFlux. 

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

### 2.2. Przegląd kodu
todo

## 3. Faza wdrożenia
tbd
