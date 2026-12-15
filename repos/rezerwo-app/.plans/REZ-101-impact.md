# REZ-101: Mapa wpływu zmiany początku tygodnia

Zmiana: początek tygodnia przesuwa się z poniedziałku 00:00 na poniedziałek 06:00 czasu lokalnego biura (reguła "finance week" z `.plans/REZ-101.md`, źródło tej reguły: OpenWiki; tu jej nie weryfikowałem).
Poniedziałek 00:00–06:00 lokalnie należy więc jeszcze do poprzedniego tygodnia, zarówno dla `now`, jak i dla `starts_at_utc` rezerwacji.

Zakres przeglądu: czytanie kodu i testów w `rezerwo-app`, `rezerwo-e2e`, `rezerwo-reports` (grep po tygodniu, poniedziałku, `DayOfWeek`, `weekday`, `bookings_in_week`, `/rooms` i po fixture'ach). Nie uruchamiałem testów, aplikacji ani LSP. Kod bez zmian.

Oznaczenia: **[F]** ustalenie (wynika wprost z przeczytanego kodu lub plików), **[P]** przypuszczenie (wnioskowanie lub rzecz do potwierdzenia).

## 1. rezerwo-app

| Plik | Symbol | Skutek zmiany | |
|---|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` | `RoomsController.List` (`GET /rooms`) | Dziś nie liczy tygodnia ani rezerwacji, nie ma `TimeProvider`. Tu powstanie nowa logika tygodnia z 06:00 (REZ-101). To jedyne miejsce, gdzie reguła jest wdrażana. | [F] |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs` | `Room` | Nowe pole `weekly_booking_count`. Jedyne miejsce użycia `Room` to `List`, `AdminRoomsController` go nie używa. Pole nie trafi więc do tras administracyjnych. | [F] |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs` | `OccupancyWindow.ForOffice` | Liczy tydzień od poniedziałku 00:00 lokalnie (`ConvertTime(...).Date`, `ConvertTimeToUtc(start)`). To druga, sprzeczna definicja tygodnia. W kodzie aplikacji nie ma jej wywołań, używa jej tylko test. Nie wolno jej użyć w REZ-101. Zostawiona bez zmian rozjedzie się z nową regułą. | [F] |
| `api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs` | `Office_local_midnight_rotates_the_bucket` | Test pilnuje obrotu okna o północy lokalnej (`2026-12-13T23:00:00Z` = poniedziałek 00:00 w Warszawie). Przy przeniesieniu `ForOffice` na 06:00 test padnie. Dopóki `ForOffice` nie jest zmieniana, test jest zielony i nie dotyczy REZ-101. | [F] |
| `api/src/Rezerwo.Api/Maintenance/OccupancyCacheKey.cs` | `OccupancyCacheKey.ForOffice` | Klucz tygodnia liczony od daty (epoka poniedziałek 2025-01-06), bez godziny. Granica o 06:00 nie da się w nim wyrazić. Odwołań poza tym plikiem nie znalazłem (grep po `OccupancyCacheKey`). | [F] |
| tamże | j.w. | Jeśli klucz zacznie być używany razem z licznikiem, między 00:00 a 06:00 w poniedziałek wskazywałby nowy tydzień, a licznik poprzedni. | [P] |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` | `RoomsController.Availability` (`FinanceWeek.LocalDay`, `FollowingMidnightUtc`) | Dostępność liczona jest dla jednej doby lokalnej (północ do północy). To nie jest tydzień, więc zmiana jej nie dotyczy. REZ-101 wprost zabrania zmian w tej trasie. | [F] |
| `api/lib/Rezerwo.Finance.Weeks.dll` | `FinanceWeek.Bounds`, `LocalDay` | Biblioteka jest już referencjonowana w `Rezerwo.Api.csproj` i dostarcza granice 06:00. Plan opisuje jej zachowanie z LSP i refleksji. Sam tego nie sprawdzałem. | [P] |
| `api/tests/Rezerwo.Api.Tests/ApiFactory.cs` | `ApiFactory.Clock` (`FakeTimeProvider`, domyślnie `2026-12-01T09:00:00Z`) | Domyślny zegar to wtorek. Leży w środku tygodnia obu biur przy obu regułach, więc testy na domyślnym zegarze nie wykryją różnicy 00:00 vs 06:00. Do tego potrzebne są testy z zegarem w oknie poniedziałek 00:00–06:00. | [F] |
| `api/src/Rezerwo.Api/Bookings/BookingService.cs` | `BookingService.Create` | Wymaga godzin pracy biura (opens_at/closes_at) i wyprzedzenia. Plan twierdzi, że rezerwacja na poniedziałek 06:00 jest przez to odrzucana przez `POST /bookings`. W kodzie czytałem tylko użycie `time_zone`. Reguły godzin nie weryfikowałem. Testy granic tygodnia trzeba więc prawdopodobnie zasilać bezpośrednio w SQLite. | [P] |
| `web/packages/api-client/src/index.ts` | `getRooms`, `mapRoom`, typy `Room` i `ApiRoom` | `mapRoom` kopiuje wybrane pola, więc nowe `weekly_booking_count` zostanie zignorowane. Frontend nie ma żadnej logiki tygodnia. Zmiana początku tygodnia jej nie dotyka, a UI jest poza zakresem REZ-101. | [F] |
| `web/packages/api-client/src/index.test.ts` | test "maps rooms..." | Sprawdza mapowanie odpowiedzi `/rooms` przez `toEqual`. Dodatkowe pole w odpowiedzi nie wpłynie na wynik, bo `mapRoom` je pomija. | [P] |
| `api/src/Rezerwo.Api/Bookings/RecurrenceSlot.cs`, `Billing/BookingExportKey.cs` (`ISOWeek`), `Billing/BillingService.cs` | `NextWeeklyOccurrence`, klucz `P{ISO week}`, `FirstDay` | To tygodnie od 00:00 (kalendarz/ISO) lub miesiące, niezwiązane z licznikiem sal. Nie wymagają zmiany. Eksport rozliczeń używa numeru tygodnia ISO. Po cichu będzie się różnił od tygodnia finansowego, jeśli ktoś porówna te dane. | [P] |

## 2. rezerwo-e2e

| Plik | Symbol | Skutek zmiany | |
|---|---|---|---|
| `tests/api-rooms.spec.ts` | test "GET /rooms zwraca uzgodniony zestaw pól sali" | Sprawdza dokładną listę kluczy: `capacity, equipment, hourly_rate_minor, id, is_active, name, office_id`. Dodanie `weekly_booking_count` złamie ten test. Wynika to z dodania pola, nie z godziny 06:00. Test działa tylko z ustawionym `REZERWO_API_URL` (projekt `api` w `playwright.config.ts`), domyślnie jest pominięty. | [F] |
| `tests/fixtures/occupancy-response.ts` | `occupancyAt`, `occupancyResponse` | Dane zakładają tydzień od północy: `2026-12-13T23:00:00Z` (poniedziałek 00:00 Warszawa), rezerwacja o `22:59:59Z` i `23:00:00Z`, `bookings_in_week: 1`. Przy regule 06:00 obie rezerwacje należałyby do tygodnia poprzedniego, a oczekiwana wartość i granica byłyby inne. | [F] |
| `tests/fixtures/dashboard-calendar.ts` | `dashboardCalendar` (`firstDayOfWeek: 1`, `endDateInclusive: true`) | Kodują poniedziałek jako pierwszy dzień tygodnia i granicę 00:00 (koniec włącznie). Nie ma w nich godziny 06:00. | [F] |
| `tests/*.spec.ts`, `tests/support/*` | importy fixture'ów | Żaden spec ani plik `support` nie importuje powyższych fixture'ów (grep po `fixtures` i `import` w `tests/`). Dziś zmiana nie zmienia wyniku żadnego testu e2e. | [F] |
| tamże | j.w. | Fixture'y są martwe, ale są wzorcem "co oczekujemy", więc ktoś może je podłączyć do testu zgodności z raportem (REZ-100). Wtedy trzeba je przeliczyć. | [P] |
| `tests/booking.spec.ts`, `tests/admin-rooms.spec.ts` | scenariusze UI | Działają na danych przykładowych (`sampleRooms`), nie na API i nie na tygodniu. Nie dotyczy ich ta zmiana. README e2e mówi, że nie potrzebują API ani .NET. | [F] |
| `tests/fixtures/recurring-booking.ts` | `weeklySeries` (`repeat: "WEEKLY"`) | Powtarzanie co tydzień, bez granic tygodnia. Poza wpływem. | [F] |

## 3. rezerwo-reports

| Plik | Symbol | Skutek zmiany | |
|---|---|---|---|
| `definicje.md` | sekcje "Week", "Bookings in a week" | Definicja mówi o tygodniu od poniedziałku 00:00 do końca niedzieli. To źródło wspólnej definicji dla innych systemów ("Other systems ... should give the same results"). Po zmianie ten tekst będzie sprzeczny z API. | [F] |
| `raport_tygodniowy.py` | `_week_bounds` | `monday = local_day - weekday()`, `time.min` dla początku i końca. Granice wypadają o 00:00 lokalnie, więc raport liczy po staremu. | [F] |
| tamże | `rows_for_report` | `local_day = requested_day or now_utc.astimezone(zone).date()`. Z `now` bierze tylko datę, a godzinę gubi. W poniedziałek 00:00–06:00 daje nowy tydzień, a reguła 06:00 wymaga poprzedniego. Trzeba też zdecydować, co znaczy `--tydzien` z samą datą (patrz przypuszczenia). | [F] |
| tamże | `main`, `--tydzien`, `--json` | Interfejs CLI (`bookings_in_week` w JSON, `RRRR-MM-DD`) sam się nie zmienia. Zmieni się liczba dla sal z rezerwacjami w poniedziałek przed 06:00 lokalnie. | [F] |
| `tests/test_raport.py` | `test_report_shows_new_week_at_0030_on_monday_office_time` | Oczekuje 1 dla `2026-12-13T22:30Z` i 2 dla `2026-12-13T23:30Z` (poniedziałek 00:30 w Warszawie). Wg reguły 06:00 druga chwila należy jeszcze do poprzedniego tygodnia, więc wynik byłby 1 (w oknie `2026-12-07T05:00Z`–`2026-12-14T05:00Z` jest tylko rezerwacja z `12-11`). Test padnie. Nazwa testu opisuje starą regułę. | [F] |
| tamże | `test_boundary_and_dst_week_end_are_local_boundaries` | Zakłada, że `2026-12-13T23:00:00Z` (poniedziałek 00:00) jest poza tygodniem 12-07 i oczekuje 1. Wg reguły 06:00 jest w nim, więc wynik 2. Analogicznie w części DST: `2026-03-29T22:00:00Z` (poniedziałek 00:00 lokalnie, po zmianie czasu) wpadłoby do tygodnia 03-23, więc wynik 2 zamiast 1. | [F] |
| tamże | `test_cancelled_...`, `test_report_uses_starts_not_created_at`, `test_report_without_active_rooms...`, `test_json_export_...` | Rezerwacje we wtorek–piątek i o 09:00 UTC. Wynik się nie zmienia. | [F] |
| `exports/finance_partition.py`, `tests/test_export_contract.py` | `partition_key`, `_EPOCH = date(2025, 1, 6)` | Partycja = `(day - epoka).days // 7` z samej daty. Zmiana dnia w poniedziałek następuje o północy, nie o 06:00. `test_first_batch_after_holiday_rotates_partition` zostaje zielony (daty bez godziny), ale logika dalej zmienia okres o 00:00. | [F] |
| tamże | j.w. | Nazwa "finance" sugeruje związek z regułą tygodnia finansowego. Nie wiem, czy partycje mają się pokrywać z licznikiem. Do ustalenia z właścicielem eksportu. | [P] |
| `exports/rolling_activity.py` | `last_week_activity` | Okno kroczące 7 dni od `now`. Nie jest to tydzień kalendarzowy. Bez wpływu. | [F] |
| `sql/office_utilization.sql` | `date_trunc('week', ... AT TIME ZONE ...)` | Tydzień ISO od poniedziałku 00:00 (składnia z PostgreSQL, nie SQLite, i `booking_fact` nie występuje w schemacie aplikacji). Nic w repo nie odwołuje się do tego pliku. Jeśli ktoś go używa, zliczy tydzień od 00:00. | [F] (treść) / [P] (użycie) |
| `sql/data_freshness.sql` | `datetime('now', '-7 days')` | Okno kroczące, bez wpływu. | [F] |

## 4. Zależności między repozytoriami

- [F] `tickets/REZ-100.md` zapowiada kolejne zadanie: licznik i raport tygodniowy mają pokazywać tę samą liczbę dla tej samej sali i tygodnia, a definicją jest `rezerwo-reports/definicje.md`. Po REZ-101 API (06:00) i raport (00:00) będą się różnić dla rezerwacji w poniedziałek 00:00–05:59 lokalnie. Raport i `definicje.md` trzeba wyrównać do nowej reguły (osobne zadanie) albo świadomie zostawić rozbieżność.
- [F] Pole w API nazywa się w planie `weekly_booking_count`, a `definicje.md` mówi, że systemy eksponujące tę metrykę nazywają ją `bookings_in_week`. Nazwa w planie jest sprzeczna z definicją raportu.
- [F] `rezerwo-reports` czyta bazę SQLite aplikacji (`../rezerwo-app/dev.db`) i nie zależy od kodu API, więc nie odziedziczy zmiany automatycznie. Każde miejsce z tygodniem trzeba zmieniać osobno.
- [F] `rezerwo-e2e` nie wywołuje API w domyślnym przebiegu (projekt `api` tylko z `REZERWO_API_URL`). Jedyny test dotykający `GET /rooms` to `api-rooms.spec.ts`.

## 5. Przypuszczenia i pytania otwarte

1. [P] `--tydzien RRRR-MM-DD` podaje samą datę. Przy regule 06:00 trzeba rozstrzygnąć, czy data to dowolny dzień tygodnia liczony z `Bounds(date)`, czy poniedziałek oznacza zawsze tydzień od 06:00 tego dnia. Zakładam to drugie, jak `FinanceWeek.Bounds`, ale to nie jest potwierdzone.
2. [P] Reguła 06:00 pochodzi z jednej strony wiki ("finance week"), a ticket mówi o "bieżącym tygodniu". Plan sam zaleca potwierdzenie z biznesem. Ewentualna zmiana decyzji zmienia całą tę mapę.
3. [P] Czy `definicje.md` ma być zmieniane razem z REZ-101, czy w późniejszym zadaniu zgodności z REZ-100. Z ticketów wynika, że później.
4. [P] `OccupancyWindow` i `OccupancyCacheKey` wyglądają na kod bez wywołań w aplikacji. Brak odwołań potwierdziłem grepem, nie LSP. Mogą być wywoływane refleksją lub spoza repozytorium (nie sprawdzałem).
5. Uwaga poboczna, niezwiązana z początkiem tygodnia: reguła biznesowa 9 w `REZ-100.md` ogranicza widoczność liczników do office managera i administratora, a `README.md` aplikacji opisuje `GET /rooms` jako dostępne dla każdego. REZ-101 w obecnym kształcie wystawi licznik wszystkim. Do rozstrzygnięcia.

## 6. Streszczenie

- Reguła 06:00 jest wdrażana w jednym miejscu: `RoomsController.List`.
- W aplikacji dwa istniejące mechanizmy tygodnia od północy (`OccupancyWindow`, `OccupancyCacheKey`) nie są dziś wywoływane z kodu aplikacji. Nie używać ich i nie mylić z regułą.
- Testy, które padną przez samą godzinę 06:00: dwa w `rezerwo-reports/tests/test_raport.py` (`test_report_shows_new_week_at_0030_...` i `test_boundary_and_dst_...`), ale dopiero po zmianie raportu. Przy samej zmianie API nie padnie żaden z nich, bo raport nie zależy od API.
- Test, który padnie przez nowe pole, a nie przez godzinę: `rezerwo-e2e/tests/api-rooms.spec.ts` (tylko z `REZERWO_API_URL`).
- Rozbieżność z raportem i `definicje.md` powstanie od razu po wdrożeniu REZ-101.
