## 1.2.3

- Obok „Postaw kawę” jest teraz także link PayPal do wsparcia rozwoju.

## 1.2.2

- Naprawione zamykanie się aplikacji przy starcie nagrywania na Androidzie 10 i 11 (powiadomienie usługi w tle korzystało z funkcji dostępnej dopiero od Androida 12).
- Drobne poprawki kodu wskazane przez lint.

## 1.2.1

- Ikona aplikacji bez tła: na ekranie głównym widać sam kolorowy emblemat, spójnie z trybem „Bez tła” w OpenDesktop.

## 1.2.0

- Zgłaszanie błędów i sugestii: nowa pozycja „Zgłoś błąd lub sugestię” – opis trafia prosto do autora przez redzikowski.com, e-mail jest opcjonalny.
- Po nieoczekiwanym zamknięciu aplikacja przy następnym uruchomieniu proponuje wysłanie raportu o błędzie – tylko za zgodą użytkownika.

## 1.1.1

- Start nagrywania bez otwierania aplikacji: kafelek w szybkich ustawieniach, widżet na ekranie głównym i skróty na ikonie aplikacji.
- „Jedź tą trasą”: wybrana trasa na mapie nagrywania, odchylenie od śladu, dystans do końca i wibracja po zjechaniu z trasy.
- Mapy offline: pobieranie okolicy trasy i większa pamięć kafelków już oglądanych.
- Mapa cieplna wszystkich tras w statystykach.
- Import KML, GeoJSON i FIT (Garmin, Wahoo, Coros, Suunto) obok GPX.
- Automatyczna kopia bazy do wybranego folderu – po każdym nagraniu, codziennie albo co tydzień.
- Ekran powitalny wyjaśniający uprawnienia, przewodnik „Praca w tle” dla telefonów Xiaomi, Samsung, Huawei, Oppo i Vivo.
- Ostrzeżenie, gdy w trakcie nagrania wyłączysz lokalizację, i podpowiedź przy przybliżonej lokalizacji.
- Ekran „O aplikacji” z prywatnością i licencjami, lokalny dziennik błędów do udostępnienia autorowi.
- Lepsza obsługa czytników ekranu (opis HUD, przełączniki jako jeden element).
- Tłumaczenia w standardowych plikach strings.xml – dodanie języka nie wymaga zmian w kodzie; poprawna odmiana liczebników.
- Migracje schematu bazy i reguły kopii zapasowej Androida (baza i ustawienia przenoszą się na nowy telefon).

## 1.0.8

- Poprawione brakujące tłumaczenie, które blokowało wydanie.

## 1.0.7

- Bez żadnych wzmianek o GitHubie w aplikacji: nowy adres serwera aktualizacji, komunikaty błędów bez nazw zewnętrznych serwerów.

## 1.0.6

- Komunikat o nowej wersji bez listy zmian, linków i informacji, skąd pobierana jest aktualizacja.

## 1.0.3

## 1.0.5

- Dopasowane kolorystycznie tła ikon aplikacji i spójne zasoby graficzne.

- Nowa strona aplikacji z opisem funkcji.
- Jednolita informacja o autorze (Adam Rędzikowski · redzikowski.com) i przycisk „Postaw kawę”.
- Usunięte odnośniki do repozytorium z interfejsu.

## 1.0.2 — Transparent application icon

- Use the transparent application mark in launcher, splash and existing branding surfaces.
- Preserve alpha in legacy and adaptive Android icons; refresh themed icon resources.

# Zmiany

## 1.0.1
- Nowa nazwa: OpenTraceTrack (dawniej GPXreg). Trasy, ustawienia i kopie bazy zostają bez zmian.
- Nowa ikona aplikacji, ikona w powiadomieniach i ekran startowy.
- Ekran nagrywania: logo w górnym pasku, na tabletach HUD i mapa obok siebie.
- HUD: zamiast sztucznego horyzontu (zależnego od pochylenia telefonu) ślad ruchu z ostatnich minut – kierunek jazdy w górę, wektor 30 s i pierścienie zasięgu.
- Taśma kursu nie ucina cyfr przy krawędziach.

## 1.0.0
- Pierwsze wydanie OpenTraceTrack.
- HUD w stylu lotniczym: taśmy prędkości i wysokości, kurs, sztuczny horyzont z drabinką pochylenia i skalą przechylenia, prędkość pionowa, przeciążenie wzdłużne. Wariant prosty z dużymi cyframi, cztery kolory symboli, poświata i tryb lustrzany do odbicia na szybie.
- Nagrywanie trasy w tle z powiadomieniem (pauza, znacznik), automatyczna pauza na postojach, filtr dokładności i wznawianie nagrania przerwanego przez system.
- Zmiana środka transportu w trakcie nagrania (14 rodzajów) tworzy nowy fragment. Podpowiedź albo automatyczny podział po zmianie prędkości – cofnięty do chwili faktycznej przesiadki.
- Mapa z trasą w kolorach środków transportu (ciemna, jasna, kolorowa), znaczniki.
- Szczegóły trasy: statystyki, profil prędkości i wysokości z kursorem na mapie, edycja fragmentów (zmiana środka transportu, podział, łączenie, usuwanie), notatki.
- Eksport do GPX 1.1, GeoJSON, KML i CSV – jeden plik, plik na fragment albo plik na środek transportu. Import GPX z dowolnej aplikacji.
- Baza SQLite o czytelnym schemacie: kopia jednym plikiem i scalanie kopii bez dublowania tras.
- Statystyki: suma za okres, podział na środki transportu, ostatnie 12 miesięcy, rekordy.
- Aktualizacje z GitHub Releases bezpośrednio w aplikacji – z listą zmian wszystkich pominiętych wersji.
- Interfejs po polsku i angielsku.
