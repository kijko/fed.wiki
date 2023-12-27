## 1. Faza zbierania wymagań i projektowania

Przegląd bezpieczeństwa fazy zbierania wymagań i projektowania systemu
których wynikiem są dokumenty [Wymagania](./Wymagania.md) oraz
[Projekt i architektura](./Projekt-i-architektura.md)

### 1.1. Wymagania bezpieczeństwa

Dokument [Wymagania](./Wymagania.md), obok samych wymagań funkcjonalnych aplikacji,
opisuje również wymagania bezpieczeństwa jakie system powinien spełniać.

### 1.2. Identyfikacja zagrożeń

Posługując się metodologią kategoryzacji zagrożeń systemów informatycznych
[STRIDE](https://en.wikipedia.org/wiki/STRIDE_(security)) 
(ang. Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) opracowanej
przez inżynierów Microsoft w 1990r. wyszczególniamy następujące kategorie zagrożeń:




#### 1.2.1. Podszywanie się (ang. Spoofing)

a) <b>Kradzież tożsamości (ang. User Identity Spoofing)</b>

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

b) <b>Kradzież sesji (ang. Session Hijacking)</b>

<b>Opis zagrożenia:</b> Atakujący kradnie bądź przewiduje/zgaduje żeton sesji użytkownika przejmując jego sesje 
aplikacji internetowej

<b>Propozycje na ograniczenie ryzyka:</b>
1. Szyfrowanie (odpowiednio silne) komunikacji pomiędzy komponentami systemu
2. Odpowiednia konfiguracja "Cookies" przeglądarki - m.in. flaga "HttpOnly"
3. Mechanizm uwierzytelniania oparty o żeton z ograniczonym czasem życia

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje implementacje wszystkich z wyżej wymienionych propozycji

c) <b>Ataki typu XSS (and. Cross-site Scripting)</b>

<b>Opis zagrożenia:</b> Atakujący wstrzykuje odpowiednio spreparowany kod do systemu, który później wykonywany
przez użytkowników wymusza konkretne aktywności jak i również może przesyłać dane
wrażliwe do zewnętrznego źródła.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Polityka ograniczenia zaufania do danych wejściowych wprowadzanych przez użytkowników systemu
2. Mechanizmy sprawdzania poprawności oraz czyszczenia (ang. sanitization) danych wejściowych
3. Konfiguracja nagłówka CSP (Content Security Policy)

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt systemu przewiduje implementacje wszystkich z wyżej wymienionych propozycji


#### 1.2.2. Modyfikacja danych (ang. Tampering)

a) <b>Atak typu "Man-in-the-Middle"</b>

<b>Opis zagrożenia:</b> Atakujący przechwytuje i modyfikuje nieszyfrowaną 
komunikacje pomiędzy komponentami systemu.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Szyfrowanie całej komunikacji pomiędzy komponentami systemu

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje użycie TLS w obu przypadkach komunikacji tj.
Przeglądarka - serwer aplikacyjny oraz serwer aplikacyjny - baza danych

b) <b>Atak typu "SSL stripping"</b>

<b>Opis zagrożenia:</b> W ataku "SSL stripping" atakujący doprowadza przeglądarkę użytkownika do przejścia z protokołu 
szyfrowanego HTTPS na HTTP, co umożliwia mu później atak "Man-in-the-Middle".

<b>Propozycje na ograniczenie ryzyka:</b>
1. Konfiguracja HSTS (HTTP Strict Transport Security)

<b>Przyjęta strategia:</b> Ryzyko zredukowane - Projekt przewiduje konfiguracje HSTS oraz przekierowanie
wszystkich zapytań HTTP na HTTPS w serwerze HTTP

#### 1.2.3. Zaprzeczenie (ang. Repudiation)

a) <b>Nieautoryzowane dodanie, blokowanie czy nadanie praw użytkownikowi przez Administratora</b>

<b>Opis zagrożenia:</b> Administrator ma pełną kontrolę nad tworzeniem/blokowaniem użytkowników w systemie,
co może prowadzić do nadużyć ze strony osób pełniących tę funkcję.

<b>Propozycje na ograniczenie ryzyka:</b>
1. Implementacja mechanizmów rejestrujących aktywność użytkowników w systemie
2. Implementacja mechanizmu zezwoleń zintegrowanego z operacjami na użytkownikach, tak aby każda
operacja wymagała akceptacji przełożonego lub osoby trzeciej

<b>Przyjęta strategia:</b> Akceptacja ryzyka - z uwagi na edukacyjny charakter projektu powyższe
propozycje nie zostały uwzględnione w projekcie

#### 1.2.4. Wyciek poufnych informacji (ang. Information disclosure)

#### 1.2.5. Odmowa usługi z uwagi na brak zasobów (ang. Denial of service)

#### 1.2.6. Podniesienie uprawnień (ang. Elevation of privilege)




## 2. Faza budowy oprogramowania
tbd
## 3. Faza wdrożenia
tbd
