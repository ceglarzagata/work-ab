# REZ-101: Tygodniowa liczba rezerwacji sal (wersja zweryfikowana z kodem i LSP)

Status: szkic po weryfikacji z kodem `api/` i symbolami C# (LSP). Oryginał `.plans/REZ-101.md` z `main` nie jest zmieniany.
Podstawa: oryginalny plan z `main`, kod aplikacji, LSP (wbudowane narzędzie `LSP` z pluginem `csharp-lsp` oraz `csharp-definition` w kontenerze Docker) i OpenWiki.
Nie uruchamiałem buildu ani testów (`./check.sh api` nie był wykonywany).

Zwracaj `weekly_booking_count` jako liczbę całkowitą dla każdej sali z `GET /rooms`.
Użyj typu `Room` dla tej trasy.
Zachowaj aktywne sale bez pasujących rezerwacji. Zwracaj dla nich zero.
Zachowaj filtr biura i filtr wyposażenia bez rozróżniania wielkości liter.
Nie zmieniaj odpowiedzi administracyjnych, odpowiedzi o dostępności ani innych tras.
Interfejs użytkownika, wykresy i eksporty są poza zakresem.

## Reguła tygodnia (zamyka otwarte pytanie)

Źródło: OpenWiki, wiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week`.

- Tydzień biura zaczyna się w poniedziałek o 06:00 czasu lokalnego i kończy tuż przed 06:00 w następny poniedziałek (koniec wyłączony).
- Strefa czasowa jest osobna dla każdego biura (`offices.time_zone`).
- Liczymy potwierdzone rezerwacje (`status='confirmed'`) według `starts_at_utc`: początek włącznie, koniec wyłącznie.
- Poniedziałek 00:00–06:00 lokalnie należy jeszcze do poprzedniego tygodnia. Dotyczy to zarówno `now`, jak i `starts_at_utc`.

## Wyniki weryfikacji kroków oryginalnego planu

### Błędne kroki

1. **Krok 2: `FinanceWeek.LocalDay(now, zone)` nie zwraca "chwili w UTC typu `DateTime`".** LSP (hover) pokazuje:
   - `DateOnly FinanceWeek.LocalDay(DateTimeOffset instant, TimeZoneInfo zone)`, czyli datę kalendarzową w strefie biura, a nie chwilę.
   - Biblioteka `Rezerwo.Finance.Weeks` ma jeszcze `DateTimeOffset FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)` (następna północ lokalna jako chwila UTC) oraz `(DateTime, DateTime) Bounds(DateOnly date, TimeZoneInfo zone)` (`ValueTuple<DateTime,DateTime>`, potwierdzone refleksją na `Rezerwo.Finance.Weeks.dll`).
   - Jedyne użycia w aplikacji to `RoomsController.Availability` (`RoomsController.cs:61-62`). `Bounds` nie jest nigdzie używana.
2. **Krok 3: "użyj tych granic bez dodatkowego przeliczania strefy" jest błędny.** Granice tygodnia daje `Bounds`, a nie `LocalDay`, i zwraca czas lokalny, a nie UTC (sprawdzone sondą na bibliotece, daty z grudnia 2026):
   - Obie wartości krotki mają `DateTimeKind.Unspecified`: to czas ścienny strefy biura, np. `2026-11-30 06:00` i `2026-12-07 06:00`. Strefa nie wpływa na te wartości (dla Warszawy i Lizbony wynik jest identyczny).
   - Początek tygodnia to poniedziałek 06:00, koniec to następny poniedziałek 06:00 (wyłączony). Obie granice trzeba przeliczyć na UTC przez `TimeZoneInfo.ConvertTimeToUtc(wartość, zone)`: Warszawa `2026-11-30T05:00Z`..`2026-12-07T05:00Z`, Lizbona `2026-11-30T06:00Z`..`2026-12-07T06:00Z`.
   - Dla dat od wtorku do niedzieli `Bounds` zwraca tydzień zaczynający się w poprzedni poniedziałek, a dla niedzieli 2026-11-29 tydzień `2026-11-23 06:00`..`2026-11-30 06:00`.
   - Przy zmianie czasu `Bounds` nadal zwraca 06:00 lokalnie. Dla Warszawy w tygodniu `2026-03-23`..`2026-03-30` konwersja daje `2026-03-23T05:00Z`..`2026-03-30T04:00Z` (tydzień trwa 6 dni i 23 godziny).
3. **`LocalDay(now)` + `Bounds` nie uwzględnia godziny 06:00 w poniedziałek.** `LocalDay` zwraca samą datę, a `Bounds(poniedziałek)` zawsze zwraca tydzień zaczynający się tego poniedziałku o 06:00. Sonda dla `now` w poniedziałek przed 06:00 lokalnie (np. Warszawa 2026-11-30T04:59Z, czyli 05:59 lokalnie; Lizbona 2026-11-30T05:59Z) daje tydzień `11-30 06:00`..`12-07 06:00`, a wiki wymaga poprzedniego (`11-23 06:00`..`11-30 06:00`).
   - Poprawka: po wyznaczeniu `Bounds` i konwersji początku na UTC, jeśli `now < startUtc`, weź `Bounds(day.AddDays(-7), zone)`. Nie uruchamiałem tego wariantu.
   - Wariant sprawdzony sondą: `LocalDay(now.AddHours(-6), zone)`. Dał oczekiwany tydzień dla wszystkich sprawdzonych chwil (Warszawa 04:59Z, 05:00Z, 05:59Z, 06:00Z, 06:01Z; Lizbona 04:59Z–06:01Z). Zaszywa jednak godzinę 06:00 w kodzie wywołującym, więc wolę wariant z porównaniem `now < startUtc`.
   - Odpowiedni test jest wymagany (kryteria niżej).
3. **Krok 2 pomija źródło strefy.** Zapytanie w `RoomsController.List` nie łączy tabeli `offices`, a `RoomRow` (typ `file`, w tym samym pliku) nie ma `time_zone`. Potrzebny jest `JOIN offices o ON o.id=r.office_id` i pole `time_zone` w `RoomRow`.
4. **Istniejące "tygodnie" w kodzie są sprzeczne z regułą z wiki. Nie używać ich ponownie:**
   - `Rooms/OccupancyWindow.ForOffice` liczy tydzień od poniedziałku 00:00 lokalnie. LSP nie znajduje jej użyć w kodzie aplikacji, używa jej tylko `OccupancyWindowTests` (test pilnuje północy).
   - `Maintenance/OccupancyCacheKey.ForOffice` też grupuje po tygodniach liczonych od dat, bez 06:00. Jej odwołania są tylko wewnątrz tego pliku.
   - Użycie ich dałoby granice przesunięte o 6 godzin. Nie zmieniać ich ani ich testów.

### Kroki i kryteria, które się potwierdziły

- **`Clock.AdjustTime`:** `ApiFactory.Clock` to `FakeTimeProvider`. Lista metod z `csharp-definition` zawiera `AdjustTime(DateTimeOffset value)` obok `SetUtcNow`, `Advance` i `SetLocalTimeZone`. Samo wywołanie z oryginalnego planu istnieje więc w API. Nie potwierdziłem, czy metoda jest publiczna i czy pozwala cofać czas. Zweryfikuje to kompilacja testu.
- **`Room` jest używany tylko w `RoomsController.List`.** LSP (`findReferences` na rekordzie `Room`): deklaracja w `RoomModels.cs:3` oraz `RoomsController.cs:14` (typ zwracany) i `:35` (konstruktor). `AdminRoomsController` używa `RoomRequest`, więc dodanie pola nie zmienia odpowiedzi administracyjnych ani innych tras.
- **`TimeProvider`:** zarejestrowany w `Program.cs` jako singleton, w testach podmieniany przez `ApiFactory` na `FakeTimeProvider` (domyślnie `2026-12-01T09:00:00Z`, wtorek). Wystarczy wstrzyknąć go do `RoomsController`.
- **Filtry** `officeId` (SQL) i `equipment` (w pamięci, `StringComparer.OrdinalIgnoreCase`) oraz `is_active=1` zostają bez zmian.

### Ryzyka w testach (z kodu, nie z LSP)

- **Dane seed** (`SqliteExtensions.SeedAsync`, wykonywane przy starcie hosta, na zegarze fabryki) tworzą 20 potwierdzonych rezerwacji na dni od następnego dnia po `now` (przy domyślnym zegarze 2026-12-02…06, godz. 09/11/13/15 UTC), po 4 na sale 1–5. Sale Lizbony (7–9) mają 0, sala 6 jest nieaktywna. Zegar ustawiony przez `AdjustTime` przed pierwszym `CreateClient()` przesuwa seed razem z nim. Testy powinny wykonać `DELETE FROM bookings` na izolowanej bazie albo jawnie uwzględnić seed.
- **Rezerwacje na granicach tygodnia nie przejdą przez `POST /bookings`:** `BookingService.Create` wymaga godzin pracy biura (08:00–20:00 lokalnie) i minimalnego wyprzedzenia. Poniedziałek 06:00 lokalnie jest odrzucany (`outside_office_hours`). Wstawiaj dane bezpośrednio do SQLite przez `Db.Open()` z `app.Services`.
- **Daty w SQLite są tekstem porównywanym leksykograficznie.** Seed i serwisy zapisują i porównują parametry `DateTime` UTC. W zapytaniu i w danych testowych używaj `DateTime` UTC (`.UtcDateTime`), a nie surowych napisów ISO z `T` i `Z`. Format zapisu zakładam z kodu i nie potwierdziłem go w uruchomionym teście. Pierwszy test graniczny to rozstrzygnie.

## Poprawione kroki implementacji

1. Wstrzyknij `TimeProvider` do `RoomsController(Db db, TimeProvider time)`. Pobierz `now = time.GetUtcNow()`.
2. Rozszerz zapytanie o `JOIN offices o ON o.id=r.office_id` i dodaj `time_zone` do `RoomRow`.
3. Dla każdej strefy (grupuj sale po biurze) wyznacz granice tygodnia w UTC z biblioteki `FinanceWeek` (już importowanej w `RoomsController.cs`):
   - `zone = TimeZoneInfo.FindSystemTimeZoneById(time_zone)`,
   - `day = FinanceWeek.LocalDay(now, zone)` (`DateOnly`),
   - `(start, end) = FinanceWeek.Bounds(day, zone)`: czas lokalny (`Unspecified`), poniedziałek 06:00 .. następny poniedziałek 06:00,
   - `startUtc = TimeZoneInfo.ConvertTimeToUtc(start, zone)`, `endUtc = TimeZoneInfo.ConvertTimeToUtc(end, zone)`,
   - jeśli `now < startUtc` (poniedziałek 00:00–06:00 lokalnie), weź `Bounds(day.AddDays(-7), zone)` i przelicz obie wartości tak samo.
   Obie granice trzeba przeliczać na UTC. Bez tego porównanie z `starts_at_utc` byłoby błędne o offset strefy: o 1 godzinę dla Warszawy zimą (o 2 latem) i dla Lizbony tylko latem (zimą Lizbona ma UTC+0, więc błąd zimą byłby niewidoczny). Poniedziałek 06:00 nie wpada w lukę zmiany czasu, więc `ConvertTimeToUtc` nie rzuci wyjątku.
   Alternatywa bez biblioteki: własne obliczenie z `TimeZoneInfo.ConvertTime(now, zone)` (poniedziałek tego tygodnia + 6 h, a jeśli to później niż lokalne `now`, minus 7 dni). Daje te same granice, ale duplikuje regułę. Preferowana jest biblioteka, a decyzję o pomocniczej statycznej metodzie w `Rooms/` zostaw do potwierdzenia (plik zmian wymienia tylko trzy pliki).
4. Policz rezerwacje jednym zapytaniem na biuro:
   `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND starts_at_utc >= @start AND starts_at_utc < @end AND room_id IN @ids GROUP BY room_id`
   z parametrami `DateTime` UTC. Sale nieobecne w wyniku dostają 0.
5. Zmapuj wynik na `Room` z nowym polem `weekly_booking_count` (int) w `RoomModels.cs`. Zachowaj dotychczasowe filtry i kolejność.

## Granice dla testów (domyślny zegar, grudzień, bez zmiany czasu)

Strefy z seeda: biuro 1 Warszawa `Europe/Warsaw`, biuro 2 Lizbona `Europe/Lisbon`.

| Biuro | Początek (włącznie) | Koniec (wyłącznie) |
|---|---|---|
| Warszawa | 2026-11-30T05:00:00Z | 2026-12-07T05:00:00Z |
| Lizbona | 2026-11-30T06:00:00Z | 2026-12-07T06:00:00Z |

Chwila `now` leży między granicami obu biur dla każdego momentu od 2026-11-30T06:00Z do 2026-12-07T05:00Z. Chwila wcześniejsza niż domyślna, np. 2026-12-01T08:00Z, jest więc poprawna dla obu biur.

## Kryteria akceptacji

- Użyj `ApiFactory`, jego `Clock` i izolowanej bazy SQLite. Zegar ustaw przez `Clock.AdjustTime` na chwilę wcześniejszą niż domyślna (np. 2026-12-01T08:00Z) przed pierwszym `CreateClient()`.
- Sprawdź odpowiedź HTTP jako `JsonElement`, bez nowego typu odpowiedzi C#, i że `weekly_booking_count` jest liczbą całkowitą.
- Wstaw rezerwacje bezpośrednio do SQLite (parametry `DateTime` UTC) po `DELETE FROM bookings` albo z uwzględnieniem seeda.
- Dla Warszawy i Lizbony sprawdź:
  - rezerwacja potwierdzona na początku tygodnia (poniedziałek 06:00 lokalnie) jest liczona,
  - rezerwacja minutę przed początkiem (05:59 lokalnie), w tym taka, która nachodzi na tydzień, nie jest liczona,
  - rezerwacja na końcu tygodnia (następny poniedziałek 06:00 lokalnie) nie jest liczona, a minutę przed nią jest,
  - ta sama chwila UTC liczy się różnie dla obu biur, np. 2026-11-30T05:30:00Z: Warszawa liczy (06:30 lokalnie), Lizbona nie (05:30 lokalnie).
- Rezerwacja anulowana nie jest liczona. Aktywna sala bez rezerwacji jest na liście z licznikiem 0.
- `now` w oknie poniedziałek 00:00–06:00 lokalnie daje licznik poprzedniego tygodnia. Sprawdź to osobno dla obu biur: Warszawa 2026-11-30T04:59Z (05:59 lokalnie) i Lizbona 2026-11-30T05:59Z (05:59 lokalnie) liczą tydzień 2026-11-23 06:00 .. 2026-11-30 06:00 czasu lokalnego, a 05:00Z i 06:00Z (06:00 lokalnie) odpowiednio nowy tydzień.
- Test kontrolny przeliczenia: bez `ConvertTimeToUtc` granica Warszawy byłaby przesunięta o godzinę, więc rezerwacja `2026-11-30T05:30:00Z` ma być liczona dla Warszawy, a nie dla Lizbony.
- Filtry: `officeId=2` zwraca tylko sale Lizbony. `equipment=TABLICA` (inna wielkość liter) zwraca sale z `tablica` (seed: Wisła 1, Odra 2, Warta 3, Douro 8). Liczniki zachowane.
- Sprawdź dokładne identyfikatory sal i ich liczniki (sala 6 jest nieaktywna i nie występuje).
- Tylko `GET /rooms` zwraca nowe pole. `/rooms/{id}/availability` i `/admin/rooms` bez zmian. `HttpSmokeTests` i `OccupancyWindowTests` przechodzą bez modyfikacji.

## Pliki do zmiany

- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider`, `JOIN offices`, `time_zone` w `RoomRow`, granice tygodnia z `FinanceWeek.LocalDay` i `FinanceWeek.Bounds` z konwersją obu granic na UTC, licznik, mapowanie na `Room`.
- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: pole `weekly_booking_count` w `Room`.
- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy): testy z kryteriów.
- Opcjonalnie: mała statyczna klasa pomocnicza z logiką granic.

## Ograniczenia weryfikacji i otwarte kwestie

- LSP na hoście nie rozwiązuje pakietów projektu testowego i `Dapper` (projekty nie są przywrócone na hoście), więc `hover` na `FakeTimeProvider` nie zadziałał. Członków `FakeTimeProvider` i `FinanceWeek` odczytałem przez `csharp-definition` w kontenerze Docker.
- Sygnatury `FinanceWeek` i zachowanie `Bounds`, `LocalDay` i `FollowingMidnightUtc` sprawdziłem refleksją na `api/lib/Rezerwo.Finance.Weeks.dll` (program w katalogu tymczasowym poza repozytorium), dla dat z grudnia 2026 i tygodnia ze zmianą czasu w marcu 2026. To nie jest pełny przegląd kodu biblioteki. Granice godzinowe w innych strefach niż Warszawa i Lizbona nie były badane.
- Nie ustalono: publiczności i semantyki `FakeTimeProvider.AdjustTime` (czy może cofać czas), dokładnego formatu zapisu czasu w SQLite.
- Ticket mówi o "bieżącym tygodniu", a wiki o tygodniu finansowym. Reguła z wiki jest przyjęta, ale warto to potwierdzić z biznesem.
- Nie sprawdzono wpływu na testy w `../rezerwo-e2e` ani na `mapRoom` w `web/packages/api-client`. AGENTS.md zaleca sprawdzić e2e dla zmian widocznych dla użytkownika.
