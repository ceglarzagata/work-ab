# REZ-101: wspólna mapa wpływu (analiza równoległa)

Podstawa: `.plans/REZ-101-with-lsp.md`. Zmiana: pole `weekly_booking_count` w `GET /rooms`, tydzień od poniedziałku 06:00 do następnego poniedziałku 06:00 czasu lokalnego biura (koniec wyłączony), zamiast 00:00.

Metoda: trzech podagentów, po jednym na `rezerwo-app`, `rezerwo-e2e`, `rezerwo-reports`. Pracowali tylko do odczytu, bez uruchamiania testów, aplikacji, Dockera i LSP. Poprzedniej mapy wpływu nie czytali. Poniżej scalone raporty. Wiersze i wnioski są ich ustaleniami, których nie sprawdzałem ponownie. Semantyka `FinanceWeek.Bounds/LocalDay` pochodzi z planu (refleksja na DLL), nikt jej tu nie weryfikował.

Oznaczenia: **[U]** ustalenie (z kodu), **[P]** przypuszczenie.

## 1. rezerwo-app

| Plik | Symbol | Skutek | |
|---|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` (11, 19-24, 25-43) | konstruktor, `List` | Brak `TimeProvider`, brak JOIN `offices` (strefa), brak pojęcia tygodnia. Tu trzeba dodać wstrzyknięcie zegara, JOIN, granice tygodnia i licznik. Konstruktor `Room` jest wołany tylko tu. Filtr `equipment` działa w pamięci po zapytaniu, więc licznik trzeba połączyć z wynikiem po filtrach. | [U] |
| tamże (78-86) | `RoomRow` | Brak `time_zone`. Pole bez kolumny w SELECT lub odwrotnie rzuci błąd mapowania (szczegóły Dappera [P]). | [U] |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs` (3-11) | `Room` | Dodać `weekly_booking_count` (int), snake_case jak reszta pól. | [U] |
| `RoomsController.cs` (46-75, 57-60) | `Availability` | Nie zmieniać. Używa granicy doby (00:00), nie tygodnia. Ryzyko skopiowania tej logiki do licznika. Konstrukcja `localStart` może źle liczyć offset w lukach DST (poza zakresem). | [U] / DST [P] |
| `Rooms/OccupancyWindow.cs` (5-12) | `ForOffice` | Tydzień od poniedziałku 00:00. Brak użyć w aplikacji (tylko test). Użycie dla licznika da granice przesunięte o 6 h. Nie używać. | [U] |
| `api/tests/.../OccupancyWindowTests.cs` (10-17) | `Office_local_midnight_rotates_the_bucket` | Pilnuje północy lokalnej. Zielony, dopóki `OccupancyWindow` zostaje bez zmian. | [U] |
| `Maintenance/OccupancyCacheKey.cs` (3-12) | `ForOffice` | Klucz tygodnia po dacie (epoka 2025-01-06), bez 06:00. Brak użyć poza plikiem. Przyszłe użycie z licznikiem rozjechałoby klucz i licznik w oknie pn 00:00-06:00. | [U] / ryzyko [P] |
| `web/apps/admin/components/occupancy-caption.ts` (7-13) | `occupancyCaption` | Tydzień pn-niedz. od 00:00Z po dacie biura. Brak użyć w `web/`. Martwy kod, ale sprzeczny z regułą 06:00. | [U] / ryzyko [P] |
| `Billing/BookingExportKey.cs` (7-11) | `Build` | `ISOWeek` po dacie lokalnej, osobne pojęcie tygodnia. Zmiana go nie dotyka, ale jest rozbieżny z regułą 06:00. | [U] |
| `Bookings/RecurrenceSlot.cs` (5) | `NextWeeklyOccurrence` | `AddDays(7)`. Bez związku. | [U] |
| `Bookings/BookingService.cs` (30-42, 117-120) | walidacja godzin | Godziny pracy 08:00-20:00 w strefie sali. `POST /bookings` nie utworzy rezerwacji w pn 06:00, więc testy graniczne muszą wstawiać dane przez SQLite. | [U] |
| `Infrastructure/SqliteExtensions.cs` (20-21, 125-135) | seed | Biura WAW `Europe/Warsaw`, LIS `Europe/Lisbon`. Seed rezerwacji liczy od `now.Date` (UTC), od następnego dnia, godziny 9/11/13/15 UTC, sale 1-5. Zegar fabryki ustawiony przed `CreateClient()` przesuwa seed. | [U] |
| `db/migrations/001_init.up.sql` (5-6) | `bookings.starts_at_utc TEXT` | Porównania tekstowe. Granice muszą mieć ten sam format zapisu co dane. Format serializacji `DateTime` przez Dapper nie potwierdzony. | schemat [U] / format [P] |
| `api/tests/.../ApiFactory.cs` (15-17, 27-28) | `Clock` (`FakeTimeProvider`, `2026-12-01T09:00Z`) | Zegar podmienia `TimeProvider`, baza SQLite izolowana per fabryka. Domyślny wtorek nie rozróżnia reguły 00:00 od 06:00. | [U] |
| `web/packages/api-client/src/index.ts` (1, 48, 51-53) | `Room`, `ApiRoom`, `mapRoom` | Nowe pole jest ignorowane, nic się nie psuje. Istniejąca niespójność: `mapRoom` czyta `officeId` (camelCase), a API zwraca `office_id`. Niezwiązane ze zmianą. | [U] |
| `HttpSmokeTests.cs` (12-43) | smoke `/rooms`, `Lisbon_room_availability...` | Sprawdza tylko status 200 i wybór `Tejo` po nazwie. Dodatkowe pole nie przeszkadza. Smoke nie wykryje sal gubionych przez zły JOIN. | [U] / skutek JOIN [P] |

## 2. rezerwo-e2e

| Plik | Symbol | Skutek | |
|---|---|---|---|
| `tests/api-rooms.spec.ts` (3-24) | test "GET /rooms zwraca uzgodniony zestaw pól sali" | Porównuje dokładny zestaw 7 kluczy. Dodanie `weekly_booking_count` złamie test. Po `.sort()` nowy klucz jest ostatni. Zmiana testu jest uzasadniona (celowy kontrakt). Plan zostawia sprawdzenie e2e jako otwarte. | [U] |
| `playwright.config.ts` (6, 23-25) | projekt `api` | Dodawany tylko przy ustawionym `REZERWO_API_URL`. Domyślne `npm test` go pomija. Czy jakiś pipeline ustawia zmienną, nie wiadomo (w katalogu brak konfiguracji CI). | [U] / CI [P] |
| `tests/booking.spec.ts`, `tests/admin-rooms.spec.ts` | projekty `booking`, `admin` | Nie wywołują API, działają na danych przykładowych (`apiMode` = mock, dopóki `NEXT_PUBLIC_API_MODE !== "api"`). Bez wpływu. | [U] (zakładając brak tej zmiennej) |
| `tests/fixtures/occupancy-response.ts` | `occupancyAt`, `occupancyResponse` | Granica tygodnia o północy (`2026-12-13T23:00:00Z`, `bookings_in_week`). Przy regule 06:00 granica byłaby 05:00Z. Nie importowany. | [U] |
| `tests/fixtures/dashboard-calendar.ts` (3) | `firstDayOfWeek: 1` | Pn jako pierwszy dzień, bez godziny. Nie importowany. | [U] |
| `tests/fixtures/admin-kpi.json` | `clock`, `timeZone`, grupy `2026-P52/P53` | Dane tygodni finansowych. Nie importowany. Agent przeczytał tylko początek pliku. | [U] (częściowo) |
| `tests/support/booking-summary.ts` (1-6) | `ledgerBucket` | Zaokrągla do pn 00:00 (UTC), bez strefy i 06:00. Nie importowany. Użyty w przyszłości byłby sprzeczny z regułą. | [U] / ryzyko [P] |
| `tests/fixtures/recurring-booking.ts`, `finance-csv.ts` | `weeklySeries`, CSV | Bez związku. Nie importowane. `finance-csv.ts` nieprzejrzany szczegółowo. | [U] |

Wniosek: wszystkie fixture'y i `support/booking-summary.ts` są martwe. Wykonywane są tylko trzy specyfikacje.

## 3. rezerwo-reports

| Plik | Symbol | Skutek | |
|---|---|---|---|
| `raport_tygodniowy.py` (20-25) | `_week_bounds` | `time.min` dla początku i końca. Zmienić na 06:00 z `tzinfo=zone` (DST obsłuży `zoneinfo`, 06:00 nie wpada w lukę DST). | [U] |
| tamże (63) | `rows_for_report` | `local_day = requested_day or now.astimezone(zone).date()` gubi godzinę. Dla `now` w pn 00:00-06:00 raport pokaże nowy tydzień, a reguła wymaga poprzedniego. Sama zmiana godziny w `_week_bounds` nie wystarczy. | [U] |
| tamże (28-34, 87-100) | `--tydzien` | Podawana jest sama data. Poprawka dla `now` nie może jej dotyczyć. Semantyka daty poniedziałku (tydzień od 06:00 tego dnia) wymaga decyzji. | kod [U] / decyzja [P] |
| tamże (70-72) | `rows_as_json` | Pole `bookings_in_week`. Plan wprowadza `weekly_booking_count`, co jest sprzeczne z `definicje.md` (21-23). | [U] |
| tamże (2, 76, 87-93) | docstring, nagłówek, help | Opis "dowolny dzień tygodnia" i "dziś" będzie nieprecyzyjny. | [U] |
| `definicje.md` (5-11) | "Week", "Bookings in a week" | Pn 00:00 do końca niedzieli. Do zmiany na pn 06:00 do następnego pn 06:00 (koniec wyłączony). | [U] |
| `README.md` (3, 11, 16) | opis, `--tydzien`, "today's local date" | Wiersz 16 będzie nieprawdziwy, wiersz 11 wymaga opisu semantyki daty. | [U] |
| `exports/finance_partition.py` (4-9) | `partition_key`, `_EPOCH` | Okres po samej dacie (granica 00:00), bez strefy i godziny. Nie wiem, czy ma być zgodny z regułą 06:00. | kod [U] / związek [P] |
| `exports/rolling_activity.py`, `sql/data_freshness.sql` | okna 7-dniowe | Okno kroczące. Bez wpływu. | [U] |
| `sql/manager_digest.sql` (1-8), `sql/room_history.sql` (3) | tydzień po dacie dziennej, `%W` | Granica 00:00 na agregatach dziennych. Reguły 06:00 nie da się wyrazić bez danych godzinowych. | kod [U] / niedopasowanie schematu [P] |
| `sql/office_utilization.sql` (3) | `date_trunc('week', ...)` | Pn 00:00 w strefie biura, składnia Postgresa (nie SQLite, wbrew `AGENTS.md`). | [U] |

Pliki `sql/` i tabele `room_occupancy_day`, `booking_fact` nie są nigdzie wywoływane ani testowane w repo. Czy ktoś ich używa i czy tabele istnieją w schemacie aplikacji, nie wiadomo [P].

### Testy, które padną po przejściu raportu na 06:00 (ręczne wyliczenie z kodu, testów nie uruchamiano)

Dla tygodnia od 2026-12-07: `2026-12-07T05:00Z` do `2026-12-14T05:00Z`.

- `tests/test_raport.py::test_report_shows_new_week_at_0030_on_monday_office_time` (43-54). Dla `2026-12-13T23:30Z` (pn 00:30 lokalnie) wynik 1, test oczekuje 2. Test przypina stare zachowanie, więc trzeba go przepisać, a nie ukrywać regresji.
- `tests/test_raport.py::test_boundary_and_dst_week_end_are_local_boundaries` (65-75). Rezerwacje `12-13T22:59:59Z` i `23:00:00Z` są obie w tygodniu, wynik 2 zamiast 1. Część DST (`2026-03-29T21:59:59Z` i `22:00:00Z`, tydzień 03-23T05:00Z do 03-30T04:00Z) też dałaby 2 zamiast 1.
- Przechodzą: pozostałe 4 testy w `test_raport.py` i `test_export_contract.py` (bez zmian w `partition_key`).

Przy samej zmianie API żaden z tych testów nie padnie, bo raport nie zależy od API.

## 4. Zależności między projektami

- [U] `tickets/REZ-100.md` (34, 50) wymaga zgodności licznika API z raportem tygodniowym i tygodnia w strefie biura. Po wdrożeniu REZ-101 liczby rozjadą się dla rezerwacji w pn 00:00-05:59 lokalnie, dopóki raport i `definicje.md` nie zostaną wyrównane.
- [U] Nazwa pola: plan `weekly_booking_count`, `definicje.md` i raport `bookings_in_week`.
- [U] Raport czyta bazę SQLite aplikacji, nie kod API. Zmiana nie propaguje się sama, każde miejsce z tygodniem zmienia się osobno.
- [U] e2e dotyka `GET /rooms` tylko przez `api-rooms.spec.ts` (tylko z `REZERWO_API_URL`).

## 5. Miejsca wymagające zmian (podsumowanie)

1. `RoomsController.cs`, `RoomModels.cs`: sama funkcja (REZ-101, w planie).
2. Nowy `WeeklyRoomCountTests.cs`: w planie.
3. `rezerwo-e2e/tests/api-rooms.spec.ts`: dopisać nowy klucz (nie ma go w `REZ-101-changes.md`).
4. `rezerwo-reports`: `raport_tygodniowy.py`, `definicje.md`, `README.md`, dwa testy. Prawdopodobnie osobne zadanie (zgodność z REZ-100). Do uzgodnienia, czy w zakresie REZ-101.
5. Nie ruszać: `Availability`, `OccupancyWindow`, `OccupancyCacheKey` (nie używać dla licznika).

## 6. Luki w testach

**API (`rezerwo-app`)**
- Brak testu licznika i kształtu JSON `Room` (snake_case, liczba całkowita). Dziś `GET /rooms` ma tylko smoke (200) i wybór `Tejo`.
- Brak testów reguły 06:00: początek włącznie, koniec wyłączony, rezerwacje 05:59, 06:00 i 06:01.
- Brak testu `now` w oknie pn 00:00-06:00 (Warszawa `04:59Z`/`05:00Z`, Lizbona `05:59Z`/`06:00Z`) i rezerwacji w tym oknie.
- Brak testu dwóch stref: ta sama chwila UTC (np. `2026-11-30T05:30Z`) liczona inaczej dla Warszawy i Lizbony, sale z obu biur w jednej odpowiedzi.
- Brak testów DST (2026-03-29, 2026-10-25) i lata. Zimą Lizbona (UTC+0) maskuje brak konwersji `ConvertTimeToUtc`.
- Brak testów: anulowane, rezerwacja nachodząca na granicę (liczona po `starts_at_utc`), aktywna sala z licznikiem 0, nieaktywna sala, filtry `officeId` i `equipment` (bez rozróżniania wielkości liter) z licznikami, niezmienione kształty `availability` i `/admin/rooms`.
- Brak helpera do wstawiania rezerwacji przez SQLite (`POST /bookings` odrzuca godziny poza 08:00-20:00).
- Do potwierdzenia [P]: czy `FakeTimeProvider.AdjustTime` jest publiczne i pozwala cofać czas, w jakim formacie Dapper zapisuje `DateTime` do SQLite.

**e2e (`rezerwo-e2e`)**
- Nic nie sprawdza wartości licznika, typu całkowitego, zera, braku pola w innych trasach, reguły 06:00, okna 00:00-06:00, stref, filtrów ani DST. Brak sterowania zegarem, więc te przypadki należą do testów integracyjnych .NET [P].
- Projekt `api` nie wchodzi w domyślny przebieg. Martwe fixture'y nie dają żadnej ochrony.
- Tryb `api` frontendu (`mapRoom`) nie jest pokryty.

**reports (`rezerwo-reports`)**
- Brak testów okna pn 00:00-06:00 przez `now` (05:59 i 06:00 lokalnie), granic 06:00 (włącznie i wyłącznie), `--tydzien` dla dnia środka tygodnia, niedzieli i poniedziałku, parsowania `--tydzien` i `main`.
- Brak DST na 06:00 (wiosna po zmianie, jesień 2026-10-25), brak biura Lizbona, brak testu per strefa dla `now` w oknie.
- Brak testu zgodności z API na wspólnych wektorach (`2026-11-30T04:59Z`, `05:00Z`, `05:59Z`, `06:00Z`) i nazwy pola.
- Brak testu formatów `starts_at_utc` (spacja zamiast `T`, bez `Z`) oraz `now` bez `tzinfo`. `sql/` i `rolling_activity.py` bez testów.

## 7. Decyzje do potwierdzenia

1. Semantyka `--tydzien` z datą poniedziałku (tydzień od 06:00 tego dnia?).
2. Nazwa pola wspólnego: `weekly_booking_count` czy `bookings_in_week`.
3. Czy `rezerwo-reports` (raport, `definicje.md`) wchodzi w REZ-101, czy w osobne zadanie zgodności z REZ-100.
4. Czy `finance_partition` i `sql/` mają podlegać regule 06:00.
5. Czy `api-rooms.spec.ts` dopisujemy do zakresu REZ-101 (osobny projekt, ale test kontraktu).
