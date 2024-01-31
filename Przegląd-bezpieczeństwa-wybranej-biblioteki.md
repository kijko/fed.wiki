## Bezpieczeństwo Spring

***Atak DoS (Denial of Service)*** to metoda którą posługują się cyberprzestępcy w celu uniemożliwia użytkownikom dostępu do usługi. Najczęściej dzieje się to poprzez przeciążenie zasobów fizycznych serwera świadczącego usługę lub przeciążenie połączeń sieciowych.  Przeciążenie fizycznych zasobów usługi z powodu występowania wielu żądań w tak krótkim czasie, wypełnia całą dostępną pamięć, spowalnia przetwarzanie lub wyczerpuje przestrzeń dyskową. W skrajnych przypadkach może to doprowadzić nawet do uszkodzenia fizycznych elementów obsługujących te zasoby.

W wyniku analizy zabezpieczeń w Spring, zidentyfikowano lukę w wersjach 6.0.15 i 6.1.2. Jeśli cyberprzestępca dostarczy specjalnie spreparowane żądania HTTP, doprowadzi  do warunków odmowy usługi (DoS). Wrażliwość dotyczy aplikacji, które korzystają z Spring MVC oraz klas Spring Security w wersji 6.1.6+ lub 6.2.1+.

W przypadku tego projektu, wykorzystany został Spring Core 6.1.2 i Spring Security Core 6.2.1, przez co istnieje ryzyko wystąpienia ataku DoS. 

Aby uniknąć nieprzyjemności zalecane jest aby wykonać aktualizację do najnowszych wersji, które zawierają poprawki bezpieczeństwa. 

Użytkownicy wersji, których dotyczy problem, powinni wykonać następujące kroki:

- Użytkownicy Spring Framework 6.0.15 powinni dokonać aktualizacji do wersji 6.0.16.
- Użytkownicy Spring Framework 6.1.2 powinni dokonać aktualizacji do wersji 6.1.3.