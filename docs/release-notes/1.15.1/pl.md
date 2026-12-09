# Summer Browser 1.15.1

Wydano 20 lipca 2026

Summer Browser 1.15.1 rozszerza aplikacje Summer o ustawienia i widżety oraz dodaje pełny system „Teraz odtwarzane”. Przeglądarka zyskuje autouzupełnianie płatności i wielojęzycznych profili. Summer jest przygotowany do dystrybucji przez Mac App Store.

## Najważniejsze nowości

- Dodano widżet „Teraz odtwarzane”, który śledzi aktywny dźwięk i obraz między kartami, pokazuje grafikę lub podgląd wideo na żywo i udostępnia odtwarzanie, zmianę pozycji, głośności, źródła i fokusu.
- Dodano widżety aplikacji z izolowanym wykonywaniem, akcjami przekazywanymi przez gospodarza, responsywnymi rozmiarami, przeciąganiem, unoszeniem, dokowaniem, odłączaniem, zachowaniem stanu i automatyczną widocznością.
- Dodano deklaratywne ustawienia aplikacji Summer, w tym sekcje, pola warunkowe, walidację, tajne wartości, resetowanie i konfigurację wbudowaną w informacje o aplikacji.
- Dodano autouzupełnianie zapisanych kart płatniczych, bezpieczny magazyn lokalny, zarządzanie kartami, wykrywanie pól i interfejs ustawień.
- Dodano pakowanie do Mac App Store, uprawnienia aplikacji, obsługę izolowanego środowiska wykonawczego i automatyczne narzędzia do wydań.

## Aplikacje Summer i widżety

- Aplikacje mogą dołączać co najmniej jeden widżet i udostępniać go w ustawieniach „Aplikacje i widżety”.
- Dodano wielokrotnego użytku SDK widżetów, udostępniające kontekst aplikacji, akcje gospodarza, przeciąganie, wygląd w spoczynku i przesyłanie klatek obszaru roboczego.
- Dodano ograniczenia uprawnień widżetów i sprawdzanie HTML, skryptów, stylów, zasobów i poleceń gospodarza pochodzących z aplikacji.
- Dodano dokumentację widżetów, pokrycie schematu, przykłady i automatyczne testy cyklu życia, dokowania, izolacji i multimediów.
- Dodano konfigurowalne ustawienia CaptainWord i przeniesiono jego opcje do specyfikacji ustawień aplikacji Summer.
- Informacje o aplikacji mają nową kartę „Ustawienia”. Opisy, metadane, etykiety stanu, czynności, podglądy obrazów i wbudowane ustawienia są w pełni czytelne w trybie jasnym.

## Autouzupełnianie i import z przeglądarki

- Dodano profile kart płatniczych, wyświetlanie marki karty, edycję i usuwanie oraz automatyczne wypełnianie formularzy kart kredytowych.
- Rozpoznawanie pól imienia i nazwiska, adresu, kontaktu i płatności działa w większej liczbie rzeczywistych formularzy.
- Poprawiono autouzupełnianie formularzy po angielsku, hebrajsku i arabsku, w tym lokalne etykiety pól, kolejność adresu i sposób wyświetlania profili.
- Uproszczono zarządzanie zapisanymi profilami i dodano czytelniejsze awatary, podsumowania, widoki bez danych i elastyczne układy.
- Dodano import danych przeglądarki podczas pierwszego uruchomienia. Opcje importu są widoczne także bez zakładek.

## macOS i Mac App Store

- Dodano cele kompilacji Mac App Store, obsługę profili aprowizacji i uprawnień, pakiety uniwersalne, walidację i dokumentację wydania.
- Dodano pobieranie, sesje i dostęp do plików bezpieczne w izolowanym środowisku oraz obsługę zakładek z ograniczonym zakresem bezpieczeństwa.
- Usprawniono przenoszenie zakładek Safari i diagnostykę migracji.
- Dodano integrację z ustawieniem domyślnej przeglądarki w macOS i pełną tożsamość przeglądarki zgodną z Chromium.
- W pakietach macOS usprawniono wyszukiwanie na stronie, przywracanie kart i działanie widżetów oraz rozszerzono testy pierwszego uruchomienia.

## Ulepszenia przeglądarki i multimediów

- Dodano wbudowaną stronę `summer://error` dla błędów nawigacji.
- Usprawniono śledzenie sesji multimedialnych i sterowanie odtwarzaniem przy aktywacji kart i zmianach nawigacji.
- Skróty na pulpicie utworzone przez sklep są zachowywane podczas aktualizacji, a aplikacja uruchamia się z nich pewniej.
- Dodano osobną sekcję „Aplikacje i widżety” dla zainstalowanych aplikacji i aktywnych widżetów.

## Poprawki

- Naprawiono wykrywanie aktualizacji, które mogło zgłaszać aktualizację do już zainstalowanej wersji.
- Naprawiono kontrast ikony autouzupełniania zapisanych haseł.
- Naprawiono kontrast informacji o aplikacjach Summer w jasnym motywie. Kolor pierwszego planu wyróżnionych głównych czynności dopasowuje się do motywu.
- Poprawiono kolejność i prezentację profili autouzupełniania w językach pisanych od lewej do prawej i od prawej do lewej.
- Naprawiono skróty pulpitu, by instalacje zarządzane przez sklep po aktualizacji nadal otwierały właściwy cel.

## Rozwój i wydawanie

- Udokumentowano kontrakty ustawień aplikacji Summer i widżetów oraz rozszerzono schemat manifestu aplikacji.
- Dodano ukierunkowane testy kart, profili autouzupełniania, widżetów, ustawień aplikacji, CaptainWord, sterowania multimediami, integracji macOS, migracji Safari, zasad aktualizacji i procesów wydawania.
- Poprawiono ustawienia kontroli typów w interfejsie wydawania, by wszystkie kontrole jakości działały w czystej kopii roboczej.
