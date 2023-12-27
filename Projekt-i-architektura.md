## 1. Architektura

System został zaimplementowany jako aplikacja internetowa zorganizowana wokół jednego głównego, <b><i>bezstanowego</i></b> serwera aplikacyjnego,
obsługującego żądania klientów oraz relacyjnej bazy danych przetrzymującej cały stan systemu.

<p style="text-align: center;"><i>Schemat poglądowy</i></p>

![arch-overview-diagram](https://github.com/kijko/fed/blob/master/docs/arch-overview.jpg?raw=true)

- a) <b>Aplikacja przeglądarkowa</b> - Uruchamiana po stronie użytkownika w przeglądarce 
internetowej. Kod aplikacji pobierany jest z głównego serwera aplikacyjnego
- b) <b>Główny serwer aplikacyjny</b> - Dostępny w sieci publicznej serwer obsługujący żądania
HTTP wysyłane przez przeglądarki użytkowników. Poza serwowaniem kodu aplikacji przeglądarkowej,
zajmuje się on wszystkimi aspektami działania systemu tj. uwierzytelnianie i autoryzacja użytkowników,
dbanie o integralność stanu bazy danych m.in. poprzez sprawdzanie poprawności danych wejściowych
i wiele innych.
Serwer ten jest <i>bezstanowy</i> tzn. sam w sobie nie przetrzymuje żadnych danych 
poza danymi ulotnymi i tymczasowymi (np. cache).
Bezstanowość serwera daje możliwość skalowania (replikacji) serwera w celach ewentualnego zwiększenia
odporności na awarię, zwłaszcza podczas dużego obciążenia.
- c) <b>Serwer relacyjnej bazy danych</b> - Serwer bazy danych utrwalający cały stan systemu wraz z danymi użytkowników.
Jego jedynym klientem jest <b>Główny serwer aplikacyjny</b>. W przeciwieństwie do serwera aplikacyjnego, serwer bazy danych
nie jest dostępny w sieci publicznej

## 2. Główne klasy obiektów

<p style="text-align: center;"><i>Diagram klas</i></p>

![class-diagram](https://github.com/kijko/fed/blob/master/docs/class-diagram.jpg?raw=true)

## 3. Technologie i szczegóły implementacyjne

### 3.1. Aplikacja przeglądarkowa
- HTML/CSS
- JavaScript - biblioteka [React](https://react.dev/)
- npm - struktura projektu

### 3.2. Aplikacja serwerowa
- Java/Groovy - główny język
- Gradle - struktura projektu
- Spring (Spring Boot)
- JOOQ - biblioteka "light ORM" do komunikacji z bazą danych

### 3.3. Relacyjna baza danych i jej schemat

Silnik bazy danych: PostgreSQL

Schemat bazy danych nie podlega wersjonowaniu. Całość schematu
w formie plików ".sql" przetrzymywany jest wraz z kodem aplikacji
serwerowej i jest utrzymywany/aktualizowany w pełni manualnie
przez programistów

### 3.4. Komunikacja
Komunikacja pomiędzy aplikacją przeglądarkową, a serwerową
odbywa się przez protokół HTTPS.
Interfejs API aplikacji serwerowej zorganizowany jest w formie
[RESTful](https://restfulapi.net/) z formatem <b>JSON</b> w ciałach zapytań i odpowiedzi.
Jako, że tworzenie aplikacji przeglądarkowej oraz serwerowej odbywa się równolegle - 
konieczne jest ustanowienie kontraktu 
interfejsu API na jaknajwcześniejszym etapie budowy.
Kontrakt ten jest stworzony i utrzymywany w standardowym formacie [Open API](https://swagger.io/specification/)
i zawiera się w głównej dokumentacji projektu.

Komunikacja pomiędzy aplikacją serwerową, a bazą danych jest szyfrowana
za pomocą TLS.

### 3.5. Uwierzytelnianie, autoryzacja i sesja użytkownika
Sesja użytkownika reprezentowana jest przez żeton [JWT](https://jwt.io/), który jest wynikiem pomyślnego uwierzytelnienia
użytkownika. Czas życia żetonu (długość sesji) to 30 min. System nie wspiera żadnego mechanizmu automatycznego przedłużania sesji.
Żeton jest przechowywany w "Cookies" przeglądarki internetowej i jest dołączany automatycznie do nagłówków każdego żądania
HTTP wykonanego do API aplikacji serwerowej.
Aplikacja serwerowa weryfikuje poprawność żetonu dla każdego żądania i jeśli ten jest poprawny (inaczej: nie zfałszowany), pozyskuje z niego
dane użytkownika, którego dotyczy żądanie.
Rozwiązanie to wspiera bezstanowość serwera aplikacyjnego, ponieważ nie musi on przechowywać stanu sesji poszczególnych
użytkowników.

System implementuje tylko jeden sposób uwierzytelniania użytkowników tj. para login/hasło. Hasło użytkownika zawiera 
conajmniej 10 znaków, w tym jedną cyfrę i znak specjalny

## 4. Wdrożenie

Wdrożenie systemu generalnie sprowadza się do dwóch kroków:
1. Wdrożenie aplikacji serwerowej (serwującej również kod aplikacji przeglądarkowej)
2. Wdrożenie serwera bazy danych PostgreSQL

## 4.1. Wdrożenie aplikacji serwerowej

Aplikacja serwerowa jest wdrożona korzystając z propozycji platformy Azure - [Azure AppService](https://learn.microsoft.com/en-us/azure/app-service/overview)

Proces wdrożenia przeprowadzany jest przez programistów w pełni manualnie

## 4.2. Wdrożenie serwera bazy danych

Wdrażając serwer bazy danych, podobnie jak w przypadku wdrożenia aplikacji
serwerowej korzystamy z ofety PaaS (Platform as a Service) [ElephantSQL](https://www.elephantsql.com/)
oferującej darmowy serwis bazy danych
