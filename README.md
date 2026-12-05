<!-- header:start -->
<h1 align="center">OpenTraceTrack</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opentracetrack"><img src="docs/readme/icon.png" alt="OpenTraceTrack" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Prędkościomierz z HUD-em jak w samolocie i rejestrator tras, który dzieli przejazd na środki transportu.</strong><br>
  <em>An aircraft-style HUD speedometer and a track recorder that splits a journey by mode of transport.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opentracetrack"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenTraceTrack?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="HUD i mapa podczas nagrywania trasy" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="Statystyki tras i rekordy" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenTraceTrack – Przesiadki (Android)" width="260">
</p>
<!-- header:end -->

**Prędkościomierz z HUD-em jak w samolocie i rejestrator tras GPS dla Androida** – nagrywa przejazd z podziałem na środki transportu i zapisuje go w uniwersalnym GPX, który otworzysz w Stravie, Garmin Connect, Komoot, OsmAnd czy QGIS.

[![Build & Release](../../actions/workflows/android.yml/badge.svg)](../../actions/workflows/android.yml)

*[English below](#english)*

## Pobieranie

Najnowsza wersja jest zawsze w **[Releases → Latest](../../releases/latest)**. Każdy wypchnięty tag `vX.Y.Z` buduje i publikuje nowe wydanie, a aplikacja sama proponuje aktualizację i instaluje ją bez przeglądarki.

1. Pobierz `OpenTraceTrack-x.y.z.apk` na telefon.
2. Otwórz plik i zezwól na instalację z tego źródła.
3. Wymagany Android 10 (API 29) lub nowszy.

## Funkcje

### HUD
| | |
|---|---|
| **Styl lotniczy** | Taśma prędkości z wektorem trendu i znacznikiem maksimum, taśma wysokości z prędkością pionową, taśma kursu (z GPS w ruchu, z kompasu w miejscu), ślad ruchu z ostatnich minut (kierunek jazdy w górę) z wektorem 30 s i pierścieniami zasięgu, przeciążenie, stan GPS. |
| **Styl prosty** | Duże cyfry na łuku prędkości, wysokość, prędkość pionowa i kurs. |
| **Odbicie na szybie** | Tryb lustrzany – połóż telefon pod szybą samochodu, a HUD odbije się czytelnie. |
| **Kolory i poświata** | Biel, zielony fosfor, bursztyn, cyjan; miękki blask jak na prawdziwym wyświetlaczu. |
| **Jednostki** | Metryczne, imperialne i lotnicze/morskie (węzły, stopy, mile morskie). |

### Nagrywanie
- Usługa w tle z powiadomieniem (pauza, znacznik), ekran zawsze włączony, blokada przed przypadkowym dotykiem.
- **Środki transportu w jednym nagraniu**: pieszo, wędrówka, bieg, rower, hulajnoga, motocykl, samochód, autobus, tramwaj, pociąg, samolot, łódź, narty, inne. Zmiana zaczyna nowy fragment.
- **Wykrywanie przesiadek** po prędkości: podpowiedź albo automatyczny podział, cofnięty do chwili, gdy zmiana faktycznie nastąpiła.
- Automatyczna pauza na postojach, filtr dokładności, odstęp punktów 1–10 s, barometr, ostrzeżenie o przekroczeniu prędkości.
- Nagranie przerwane przez system można wznowić – punkty zapisują się do bazy na bieżąco.
- Głośne ostrzeżenie, gdy w trakcie nagrania wyłączysz lokalizację, i podpowiedź, gdy aplikacja ma tylko przybliżoną lokalizację.
- Przewodnik „Praca w tle” z krokami dla Twojego telefonu (Xiaomi, Samsung, Huawei, Oppo, Vivo…), żeby system nie przerywał długich nagrań.
- **Start bez otwierania aplikacji**: kafelek w szybkich ustawieniach, widżet na ekranie głównym i skróty na ikonie aplikacji.
- **Jedź tą trasą**: wybrana trasa (nagrana lub zaimportowana) jest rysowana na mapie nagrywania, widać odchylenie i dystans do końca, a po zjechaniu z trasy telefon wibruje.

### Trasy
- Mapa (MapLibre; podkład ciemny, jasny lub kolorowy) z trasą w kolorach środków transportu.
- Statystyki, profil prędkości i wysokości – przesuwasz palcem po wykresie, punkt pokazuje się na mapie.
- Edycja fragmentów: zmiana środka transportu, podział w wybranym miejscu, łączenie, usuwanie.
- Znaczniki z nazwą i opisem, notatki, ulubione, wyszukiwanie, filtry, sortowanie, zaznaczanie wielu tras.
- Statystyki ogólne: okresy, środki transportu, ostatnie 12 miesięcy, rekordy i **mapa cieplna** wszystkich tras.
- **Mapy offline**: okolicę trasy pobierzesz jednym dotknięciem, a już oglądane kafelki zostają w pamięci (do 256 MB) – mapa działa w terenie bez zasięgu.

### Eksport i dane
| Format | Zawartość |
|---|---|
| **GPX 1.1** | Fragment = `<trk>` z `<type>` (walking, cycling, driving, train…), pauzy = osobne `<trkseg>`, prędkość i kurs w standardowym rozszerzeniu Garmin TrackPointExtension v2, liczba satelitów w `<sat>`. Dokładność, ciśnienie i podsumowania w przestrzeni nazw `gpxreg` – inne programy je pomijają. |
| **GeoJSON** | Feature na fragment (MultiLineString), czasy w `coordTimes`, prędkości, kolor i statystyki we właściwościach. |
| **KML** | Dla Google Earth – `gx:Track` z czasem każdego punktu. |
| **CSV** | Wiersz na punkt: czas, współrzędne, wysokość, prędkość (m/s i km/h), kurs, dokładność, satelity, ciśnienie. |

Podział przy eksporcie: **jeden plik**, **plik na fragment** (każda przesiadka osobno) albo **plik na środek transportu** (np. cały rower razem).

**Import GPX, KML, GeoJSON i FIT** (zegarki i liczniki Garmin, Wahoo, Coros, Suunto) z dowolnej aplikacji – także przez „Otwórz w” / „Udostępnij”. Typ aktywności jest rozpoznawany, brakujące prędkości wyliczane. Plik wyeksportowany z OpenTraceTrack wraca 1:1 i nie dubluje się.

**Baza** to zwykły plik SQLite z czytelnym schematem (`tracks`, `segments`, `points`, `waypoints`, `meta`; czas w ms UTC, wartości w jednostkach SI). Kopia zapasowa to jeden plik, który otworzysz też w DB Browser for SQLite. Wczytanie kopii scala trasy po UUID – istniejące są pomijane. **Automatyczna kopia** trafia do wybranego folderu (np. synchronizowanego z chmurą) po każdym nagraniu, codziennie albo co tydzień. Schemat bazy ma numerowane migracje, więc aktualizacje aplikacji nie tracą danych.

## Prywatność

Trasy, znaczniki i ustawienia są tylko w telefonie – bez konta, analityki i reklam. Lokalizacja w tle działa wyłącznie podczas nagrania (z widocznym powiadomieniem). Internet służy tylko do kafelków mapy i sprawdzania aktualizacji. Po awarii dziennik błędów zostaje w telefonie i to Ty decydujesz, czy go udostępnić. Szczegóły i licencje: Ustawienia → O aplikacji.

## Tłumaczenia

Teksty interfejsu są w zwykłych zasobach Androida: `app/src/main/res/values/strings.xml` (angielski, domyślny) i `values-pl/strings.xml` (polski). Nowy język:

1. Skopiuj `values/strings.xml` do `values-<kod>/strings.xml` (np. `values-de`) i przetłumacz teksty. `{0}`, `{1}` to miejsca na wartości – zostaw je bez zmian. Bloki `<plurals>` mają formy zależne od liczby (dla danego języka np. `one`, `few`, `many`, `other`).
2. Dopisz `<locale android:name="<kod>" />` w `app/src/main/res/xml/locales_config.xml`.

Język pojawi się sam w Ustawieniach i w systemowym wyborze języka aplikacji (Android 13+) – kod nie wymaga zmian.

## Architektura

```
app/src/main/java/com/blacksingularities/gpxreg/
  data/     modele, baza SQLite (TrackDb), statystyki (StatsAccumulator), ustawienia, jednostki
  record/   LocationHub (GNSS bez Usług Google), SensorHub (horyzont, barometr), Telemetry,
            Recorder (filtr, autopauza, fragmenty), ModeDetector, RecordingService
  io/       GPX (zapis/odczyt), GeoJSON, KML, CSV, import KML/GeoJSON/FIT, DataPort (pliki, kopie bazy)
  update/   aktualizacje z GitHub Releases (PackageInstaller)
  ui/       Compose: HUD (Canvas), mapa (MapLibre), ekrany, motyw
  widget/   widżet ekranu głównego, kafelek szybkich ustawień, skróty
  i18n/     wybór języka i odczyt tekstów z res/values*/strings.xml
```

Kotlin · Jetpack Compose · Material 3 · MapLibre Native · bez Usług Google Play.

## Budowanie

Wymagany JDK 17+ i Android SDK (API 36):

```bash
./gradlew :app:assembleDebug
```

```bash
./gradlew testDebugUnitTest
```

Wydania podpisuje CI kluczem z sekretów repozytorium (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_PASSWORD`, `SIGNING_KEY_ALIAS`). Aktualizacje w aplikacji działają tylko między wersjami podpisanymi tym samym kluczem – bez sekretów CI podpisuje kluczem testowym, który zmienia się przy każdym budowaniu.

---

## English

**An aircraft-style HUD speedometer and GPS track recorder for Android.** It records trips split by transport mode and saves them as universal GPX that opens in Strava, Garmin Connect, Komoot, OsmAnd or QGIS.

- **HUD**: aviation style (speed and altitude tapes, heading tape, motion trail (track-up) with a 30 s vector and range rings, vertical speed, G) or simple big digits. Four symbol colours, glow, and a mirror mode for windshield reflection.
- **Recording** in the background with a notification, auto-pause, accuracy filter, barometer, speed warning, and recovery after the system kills the app.
- **Multiple transport modes in one recording** (14 modes). Switching starts a new section. Speed-based detection can suggest a switch or split automatically, back-dated to the moment the change actually happened.
- **Track details**: map coloured by mode, statistics, speed/elevation profile linked to the map, section editing (change mode, split, merge, delete), markers, notes.
- **Export** to GPX 1.1, GeoJSON, KML or CSV – as one file, one file per section or one file per transport mode. **Import** GPX, KML, GeoJSON and FIT from any app.
- **Follow a route**: any saved or imported track is drawn on the recording map with distance off-route and to the end; the phone vibrates when you leave it.
- **Offline maps** for the area around a track, a heat map of all your tracks, a home-screen widget, a Quick Settings tile and launcher shortcuts.
- **Automatic backup** to a folder of your choice (e.g. one synced with the cloud).
- **Database**: a plain, documented SQLite file. Backup is a single file; restoring merges tracks by UUID without duplicates.
- **In-app updates** from GitHub Releases, with the change notes of every version you skipped.
- Polish and English UI (follows the system language or set it in Settings). New languages are plain Android `strings.xml` files – see *Tłumaczenia* above.
- **Privacy**: everything stays on the phone, no account, no analytics; the network is used only for map tiles and update checks.

Download the APK from **[Releases → Latest](../../releases/latest)** (Android 10+).

## Licencja / License

MIT. Mapy: © OpenStreetMap contributors, CARTO, OpenFreeMap. Silnik map: [MapLibre Native](https://github.com/maplibre/maplibre-native) (BSD-2).

---

**Projekt i wykonanie: [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenTraceTrack – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/opentracetrack">redzikowski.com/portfolio/opentracetrack</a></p>
<!-- posters:end -->
