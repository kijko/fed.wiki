## 1. Faza zbierania wymagań i projektowania

Przegląd bezpieczeństwa fazy zbierania wymagań i projektowania systemu
których wynikiem są dokumenty [Wymagania](./Wymagania.md) oraz
[Projekt i architektura](./Projekt-i-architektura.md)

### 1.1. Wymagania bezpieczeństwa

Dokument [Wymagania](./Wymagania.md), obok samych wymagań funkcjonalnych aplikacji,
opisuje również wymagania bezpieczeństwa jakie system powinien spełniać.
Wiele z nich nie zostało uwzględnionych w [Projekt i architektura](./Projekt-i-architektura.md)
przez co w sekcji "1.2. Identyfikacja zagrożeń" wypunktowaliśmy konkretne zagrożenia wraz
z ich strategią ograniczenia ryzyka.

### 1.2. Identyfikacja zagrożeń

Posługując się metodologią identyfikacji zagrożeń systemów informatycznych
[STRIDE](https://en.wikipedia.org/wiki/STRIDE_(security)) opracowanej
przez inżynierów Microsoftu w 1990r. wyszczególniamy następujące zagrożenia

#### 1.2.1. Podszywanie się (ang. Spoofing)

a) <b>Brak uwierzytelniania dwuskładnikowego</b> - 
Projekt systemu przewiduje tylko jeden rodzaj uwierzytelniania użytkowników (login/hasło) co 
zdecydowanie ułatwia atakującym podszycie się pod innych użytkowników

<b>Strategia ograniczenia ryzyka:</b> Akceptacja ryzyka

<b>Wyjaśnienie:</b> Powodem braku jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.


b) <b>Brak zewnętrznego źródła uwierzytelniania</b> -
Mechanizm uwierzytelniania przewidziany został jako własna implementacja w
ramach aplikacji serwerowej. Każda podatność serwera aplikacyjnego, może skutkować
podszyciem się atakującego pod dowolnego użytkownika

<b>Strategia ograniczenia ryzyka:</b> Akceptacja ryzyka

<b>Wyjaśnienie:</b> Powodem braku jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.

#### 1.2.2. Modyfikacja danych (ang. Tampering)

a) <b>Brak izolacji sieciowej serwera bazy danych</b> -
Wg projektu serwer bazy danych jest nadmiarowo dostępny w sieci publicznej

<b>Strategia ograniczenia ryzyka:</b> Akceptacja ryzyka

<b>Wyjaśnienie:</b> Powodem braku jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.


b) <b>Brak dedykowanego serwera bazy danych</b> -
Serwer bazy danych użyty w systemie jest darmowym rozwiązaniem firmy zewnętrznej.
Rozwiązanie to nie gwarantuje odpowiedniej separacji instancji bazy danych od 
innych klientów tej firmy, co może skutkować zagrożeniem modyfikacji kluczowych
danych systemu.

<b>Strategia ograniczenia ryzyka:</b> Akceptacja ryzyka

<b>Wyjaśnienie:</b> Powodem braku jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.

#### 1.2.3. Zaprzeczenie (ang. Repudiation)

a) <b>System nie gromadzi informacji o kluczowych akcjach wykonywanych przez użytkowników</b> -
Jedynie akcje związane z przelewami środków są utrwalane w bazie danych systemu.
Akcje administracyjne oraz ważne zdarzenia systemowe nie są utrwalane

<b>Strategia ograniczenia ryzyka:</b> Akceptacja ryzyka

<b>Wyjaśnienie:</b> Powodem braku jest chęć zachowania prostoty systemu z uwagi na edukacyjny
charakter projektu.

b) odpowiednia infras logowania nie jest przewidziana
tbd ...


## 2. Faza budowy oprogramowania
tbd
## 3. Faza wdrożenia
tbd
