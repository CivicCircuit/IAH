# Polityka bezpieczeństwa

> **Informacja o tłumaczeniu**  
> To tłumaczenie przygotowano z pomocą AI.  
> Tłumaczenie czeka na weryfikację przez rodzimych użytkowników języka polskiego i specjalistów z odpowiednich dziedzin.  
> [Rozstrzygające znaczenie ma standardowa angielska wersja dokumentu.](SECURITY.md)  
> Tego tłumaczenia nie zatwierdzono do użytku w działaniach humanitarnych.

[Strona główna](README.pl.md) · [Wersja w prostym języku angielskim](SECURITY.simple.md)

**Wersja:** 0.1  
**Status:** Wstępny projekt. Nie ustalono jeszcze procedur zgłaszania problemów.

## Zakres
Ta polityka dotyczy problemów związanych z bezpieczeństwem kodu, repozytoriów, stron internetowych, narzędzi i prototypów technicznych IAH. Nie zastępuje służb ratunkowych ani nie zapewnia kanału do zgłaszania nagłych zagrożeń życia.

## Odpowiedzialne ujawnianie luk w zabezpieczeniach
Prosimy, nie publikuj haseł, tokenów dostępu, kluczy prywatnych, danych osobowych ani szczegółowych instrukcji, które pozwoliłyby innym wykorzystać lukę w zabezpieczeniach.

Zanim IAH publicznie zachęci do zgłaszania luk w zabezpieczeniach lub zacznie korzystać z systemów przetwarzających wrażliwe informacje, trzeba uruchomić i przetestować prywatny kanał zgłoszeń. Dopóki nie podamy tu monitorowanego kanału, IAH nie może obiecać przyjęcia zgłoszenia z zachowaniem poufności, potwierdzenia odbioru, zbadania sprawy ani określonego czasu odpowiedzi.

Publiczne dyskusje, zgłoszenia problemów i pliki repozytorium nie są prywatnymi kanałami zgłoszeń. Nie zamieszczaj tam szczegółów dotyczących luk ani wrażliwych informacji.

Nie wymyślaj adresu kontaktowego ani nie zakładaj, że go znasz. Kiedy powstanie odpowiedni adres lub kanał zgłoszeń, dodaj go tutaj i wyjaśnij, kto będzie miał dostęp do zgłoszeń i jak będą rozpatrywane.

## Co zawrzeć w zgłoszeniu
Gdy będzie już dostępny bezpieczny kanał zgłoszeń, przydatne zgłoszenie może zawierać:
- Zwięzły opis problemu i jego możliwych skutków.
- Wskazanie repozytorium, komponentu lub wersji, których dotyczy problem.
- Kroki pozwalające odtworzyć problem bez uzyskiwania dostępu do cudzych danych, zmieniania ich ani ujawniania.
- Wszelkie znane ograniczenia lub czynniki łagodzące skutki.

Nie przeprowadzaj testów na systemach ani danych bez upoważnienia. Unikaj działań, które mogłyby zakłócić działanie usług, zniszczyć dane, naruszyć prywatność lub narazić ludzi na ryzyko.

## Zasady reagowania i usuwania problemów
W miarę swoich możliwości IAH powinna oceniać zgłoszone problemy według ich wagi i możliwych szkód, ograniczać dostęp do zgłoszeń, unikać zbierania zbędnych informacji o osobach zgłaszających, dokumentować decyzje i informować o działaniach naprawczych lub innych wynikach, gdy jest to bezpieczne.

Jeśli poważna luka stwarza niedopuszczalne ryzyko i nie można go odpowiednio ograniczyć, IAH musi wstrzymać lub ograniczyć działanie danej funkcji albo ją wyłączyć. Publiczne ujawnienie informacji powinno się koordynować z myślą o bezpieczeństwie i nie powinno ono narażać ludzi na dodatkową krzywdę.

## Obecne ograniczenia
IAH jest na wczesnym etapie rozwoju. Obecnie skupia się na dokumentacji i badaniach. Nie ma obecnie osobnego zespołu do spraw bezpieczeństwa, monitorowanego kanału zgłaszania luk, służby reagowania na incydenty ani gwarantowanych terminów odpowiedzi. Nie wolno rozpoczynać ani kontynuować prac wymagających zabezpieczeń lub procedur reagowania na incydenty, których IAH nie może zapewnić. Dopóki nie zostaną wdrożone odpowiednie rozwiązania w zakresie bezpieczeństwa i obsługi incydentów, nie wolno wdrażać systemów, które przetwarzają wrażliwe informacje, pełnią funkcje kluczowe dla bezpieczeństwa systemów lub ludzi albo w inny sposób wiążą się z wysokim ryzykiem.

Szersze wymogi dotyczące ochrony przed krzywdzeniem i zarządzania ryzykiem opisano w [Ramach zarządzania](GOVERNANCE.pl.md), a aktualne zasady udziału na [stronie głównej](README.pl.md).
