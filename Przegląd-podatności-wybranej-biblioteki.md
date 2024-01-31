## Przegląd bezpieczeństwa biblioteki (framework'a) Spring

W wyniku analizy podatności w Spring, zidentyfikowano lukę w wersjach 6.0.15 i 6.1.2. Jeśli atakujący dostarczy specjalnie spreparowane żądanie HTTP, może doprowadzić do wyczerpania zasobów i przerwy w działaniu usługi (DoS*). 
Podatność dotyczy aplikacji, które korzystają z Spring MVC oraz klas Spring Security w wersji 6.1.6+ lub 6.2.1+.

W przypadku naszego systemu, wykorzystany został moduł Spring Core 6.1.2 oraz moduł Spring Security Core 6.2.1, przez co istnieje ryzyko wystąpienia ataku DoS. 

Aby zniwelować ryzyko, zalecane jest, aby zaktualizować moduły przynajmniej do wersji odpowiednio 6.1.3 oraz 6.2.2 

<i>Źródło: https://spring.io/security/cve-2024-22233</i>

* ***Atak DoS (Denial of Service)*** to metoda którą posługują się cyberprzestępcy w celu uniemożliwia użytkownikom dostępu do usługi. Najczęściej dzieje się to poprzez przeciążenie zasobów fizycznych serwera świadczącego usługę lub przeciążenie połączeń sieciowych.  Przeciążenie fizycznych zasobów usługi z powodu występowania wielu żądań w tak krótkim czasie, wypełnia całą dostępną pamięć, spowalnia przetwarzanie lub wyczerpuje przestrzeń dyskową. W skrajnych przypadkach może to doprowadzić nawet do uszkodzenia fizycznych elementów obsługujących te zasoby.