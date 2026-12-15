# REZ-101: Tygodniowa liczba rezerwacji sal (wersja zweryfikowana z kodem, bez LSP)

Status: szkic po weryfikacji z kodem `api/`. Oryginał `.plans/REZ-101.md` pozostaje bez zmian.
Weryfikacja polegała na czytaniu kodu. Nie uruchamiałem LSP, buildu ani testów (`./check.sh api` nie był wykonywany).

Zwracaj `weekly_booking_count` jako liczbę całkowitą dla każdej sali z `GET /rooms`.
Użyj typu `Room` dla tej trasy.
Zachowaj aktywne sale bez pasujących rezerwacji. Zwracaj dla nich zero.
Zachowaj filtr biura i filtr wyposażenia bez rozróżniania wielkości liter.
Nie zmieniaj odpowiedzi administracyjnych, odpowiedzi o dostępności ani innych tras.
Interfejs użytkownika, wykresy i eksporty są poza zakresem.

## Reguła tygodnia

Źródło: OpenWiki, wiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week`.

- Tydzień biura zaczyna się w poniedziałek o 06:00 czasu lokalnego i kończy tuż przed 06:00 w następny poniedziałek (koniec wyłączony).
- Strefa czasowa należy do każdego biura osobno (`offices.time_zone`).
- Liczymy potwierdzone rezerwacje (`status='confirmed'`) według `starts_at_utc`: początek tygodnia włącznie, koniec wyłącznie.
- Poniedziałek 00:00–06:00 lokalnie należy jeszcze do poprzedniego tygodnia. Dotyczy to `now` i `starts_at_utc`.

## Wyniki weryfikacji planu z kodem

### Błędne lub niebezpieczne założenia z oryginalnego planu

1. **Krok 2 (`FinanceWeek.LocalDay`) nie jest poprawny do wyznaczania tygodnia.**
   - Biblioteka `api/lib/Rezerwo.Finance.Weeks.dll` nie ma źródeł. Bez LSP nie potwierdzę jej sygnatur ani semantyki.
   - Jedyne użycie w kodzie to `RoomsController.Availability` (`RoomsController.cs:61-62`): `LocalDay(DateTimeOffset, TimeZoneInfo)`, a jej wynik trafia do `FollowingMidnightUtc(day, zone)`. To sugeruje "dzień lokalny / północ", a nie "tydzień od poniedziałku 06:00".
   - Twierdzenie planu, że zwraca UTC `DateTime`, z kodu nie wynika. Nie ma dowodu ani za, ani przeciw.
   - Decyzja: nie używać `FinanceWeek` w tej zmianie. Granice liczymy sami z `TimeZoneInfo` (algorytm niżej). Plik zmian nie powinien odwoływać się do `LocalDay`.
2. **Istniejące "tygodnie" w kodzie nie pasują do reguły z wiki. Nie używać ich ponownie.**
   - `Rooms/OccupancyWindow.ForOffice` liczy tydzień od poniedziałku 00:00 lokalnie. `OccupancyWindowTests` pilnuje tej północy.
   - `Maintenance/OccupancyCacheKey` też grupuje po tygodniach liczonych od północy.
   - Użycie ich dałoby granice przesunięte o 6 godzin względem wiki. Nie zmieniaj ich ani ich testów.
3. **Krok 3 plan pomija zapytanie o strefę.** Zapytanie w `List` nie łączy tabeli `offices`, a `RoomRow` nie ma `time_zone`. Trzeba dołączyć `JOIN offices o ON o.id=r.office_id` i dodać `time_zone` do lokalnego `RoomRow` (typ `file`, więc zmiana nie wycieka na inne trasy).
4. **Kryterium "ustaw zegar przez `Clock.AdjustTime` na chwilę wcześniejszą niż domyślna data" jest niepewne.**
   - W repozytorium nie ma użycia `AdjustTime`. `ApiFactory.Clock` to `FakeTimeProvider`, ustawiony na `2026-12-01T09:00:00Z`.
   - Nie zweryfikowałem API `FakeTimeProvider` (pakiet nie jest dostępny lokalnie). Według mojej wiedzy ma `SetUtcNow` i `Advance`, a nie `AdjustTime`, i `SetUtcNow` nie cofa czasu. To do sprawdzenia przy kompilacji testu.
   - Cofanie zegara nie jest potrzebne. Domyślny `now` (wtorek 2026-12-01 09:00Z) leży wewnątrz tygodnia obu biur (granice niżej). Jeśli test potrzebuje innego `now`, ustaw go do przodu przed pierwszym `CreateClient()`, bo seed korzysta z zegara przy starcie hosta.
5. **Dane seed zaburzają liczniki i nie da się dodać rezerwacji na granicach przez API.**
   - Seed (`SqliteExtensions.SeedAsync`) tworzy przy domyślnym zegarze 20 potwierdzonych rezerwacji na 2026-12-02…06 (godz. 09, 11, 13, 15 UTC), po 4 na sale 1–5. Sale Lizbony (7–9) mają 0. Sala 6 (Bzura) jest nieaktywna.
   - `POST /bookings` wymaga godzin pracy biura 08:00–20:00 lokalnie i minimum 30 minut wyprzedzenia. Rezerwacja na poniedziałek 06:00 lokalnie jest odrzucana (`outside_office_hours`).
   - Testy muszą więc wstawiać rezerwacje bezpośrednio do SQLite. Użyj `app.Services.GetRequiredService<Db>().Open()` i `DELETE FROM bookings`, żeby odizolować dane, albo zaplanuj oczekiwania względem seeda.
6. **Format czasu w SQLite.** Czasy są przechowywane jako tekst i porównywane leksykograficznie. Seed i serwisy zapisują i porównują parametry typu `DateTime` UTC (Dapper przez Microsoft.Data.Sqlite), a `Db` ma handler dla `DateTimeOffset`, który używa `.UtcDateTime`.
   - W zapytaniu i w danych testowych używaj `DateTime` UTC (`.UtcDateTime`), jak w `Availability`. Nie wstawiaj do testu surowych napisów ISO z `T` i `Z`: `'2026-11-30 05:00:00'` i `'2026-11-30T05:00:00Z'` porównują się inaczej na granicy.
   - Dokładny format zapisu zakładam z zachowania Microsoft.Data.Sqlite i nie sprawdzałem tego w uruchomionym teście. Pierwszy test graniczny to potwierdzi.

### Kroki, które okazały się poprawne

- `TimeProvider` jest już zarejestrowany w `Program.cs` jako singleton. Wystarczy wstrzyknąć go do `RoomsController(Db db, TimeProvider time)`.
- `Room` jest konstruowany tylko w `RoomsController.List`. `AdminRoomsController` używa `RoomRequest` i zwraca `new { id }`, więc dodanie pola do `Room` nie zmienia odpowiedzi administracyjnych.
- Filtry: `officeId` działa w SQL, a `equipment` w pamięci z `StringComparer.OrdinalIgnoreCase`. Zostają bez zmian. `is_active=1` zostaje w SQL.
- Nazwa pola `weekly_booking_count` jest zgodna z konwencją modelu (`office_id`, `is_active`). Do potwierdzenia testem JSON.

## Poprawione kroki implementacji

1. Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz `now = time.GetUtcNow()`.
2. Rozszerz zapytanie o `JOIN offices o ON o.id=r.office_id` i dodaj `o.time_zone` do `RoomRow`.
3. Dla każdej strefy (grupuj po `office_id`) wyznacz granice tygodnia w UTC:
   - `zone = TimeZoneInfo.FindSystemTimeZoneById(time_zone)`,
   - `local = TimeZoneInfo.ConvertTime(now, zone).DateTime`,
   - `start = local.Date.AddDays(-((7 + (int)local.DayOfWeek - (int)DayOfWeek.Monday) % 7)).AddHours(6)`,
   - jeśli `start > local`, to `start = start.AddDays(-7)` (okno poniedziałek 00:00–06:00),
   - `end = start.AddDays(7)`,
   - `startUtc = TimeZoneInfo.ConvertTimeToUtc(start, zone)`, `endUtc = TimeZoneInfo.ConvertTimeToUtc(end, zone)`.
   Poniedziałek 06:00 nie wpada w lukę zmiany czasu (zmiany są w niedzielę w nocy), więc `ConvertTimeToUtc` jest bezpieczne.
   Rozważ wydzielenie tego do małej statycznej metody (np. w `Rooms/`) z testem jednostkowym. To decyzja do potwierdzenia, bo oryginalny plik zmian wymienia tylko trzy pliki.
4. Policz rezerwacje dla sal biura jednym zapytaniem na biuro:
   `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND starts_at_utc >= @start AND starts_at_utc < @end AND room_id IN @ids GROUP BY room_id`
   z parametrami `DateTime` UTC. Sale, których nie ma w wyniku, dostają 0.
5. Zmapuj wynik na `Room` z nowym polem `weekly_booking_count` (int) w `RoomModels.cs`. Zachowaj dotychczasowe filtry i kolejność.

## Granice dla testów (przy domyślnym zegarze 2026-12-01T09:00Z, grudzień, bez zmiany czasu)

Strefy z seeda: Warszawa `Europe/Warsaw` (biuro 1), Lizbona `Europe/Lisbon` (biuro 2).

| Biuro | Początek (włącznie) | Koniec (wyłącznie) |
|---|---|---|
| Warszawa | 2026-11-30T05:00:00Z | 2026-12-07T05:00:00Z |
| Lizbona | 2026-11-30T06:00:00Z | 2026-12-07T06:00:00Z |

## Kryteria akceptacji

- Użyj `ApiFactory`, jego `Clock` i izolowanej bazy SQLite. Zegar ustaw przed pierwszym `CreateClient()`; domyślny `now` mieści się w obu tygodniach.
- Sprawdź odpowiedź HTTP jako `JsonElement`, bez nowego typu odpowiedzi C#. Sprawdź, że `weekly_booking_count` jest liczbą całkowitą.
- Wstaw rezerwacje bezpośrednio do SQLite (parametry `DateTime` UTC), po `DELETE FROM bookings` albo z uwzględnieniem seeda.
- Dla Warszawy i Lizbony sprawdź:
  - rezerwacja potwierdzona na początku tygodnia (poniedziałek 06:00 lokalnie) jest liczona,
  - rezerwacja minutę przed początkiem (05:59 lokalnie) nie jest liczona, nawet jeśli nachodzi na tydzień,
  - rezerwacja na końcu tygodnia (następny poniedziałek 06:00 lokalnie) nie jest liczona, a minutę przed nią jest,
  - tę samą chwilę UTC liczoną inaczej dla obu biur, np. 2026-11-30T05:30:00Z: Warszawa liczy (06:30 lokalnie), Lizbona nie (05:30 lokalnie).
- Rezerwacja anulowana nie jest liczona.
- Aktywna sala bez rezerwacji pozostaje na liście z `weekly_booking_count` równym 0.
- Zegar w oknie poniedziałek 00:00–06:00 lokalnie daje licznik poprzedniego tygodnia.
- Filtry: `officeId=2` zwraca tylko sale Lizbony. `equipment=TABLICA` (inna wielkość liter) zwraca sale z `tablica` (w seedzie: Wisła 1, Odra 2, Warta 3, Douro 8). Liczniki zachowane.
- Sprawdź dokładne identyfikatory sal i ich liczniki (seed: sala 6 jest nieaktywna i nie występuje).
- Tylko `GET /rooms` zwraca nowe pole. `/rooms/{id}/availability` i `/admin/rooms` bez zmian. `HttpSmokeTests` i `OccupancyWindowTests` nadal przechodzą bez modyfikacji.

## Pliki do zmiany

- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: wstrzyknięcie `TimeProvider`, `JOIN offices`, `time_zone` w `RoomRow`, liczenie tygodnia i licznika, mapowanie na `Room`.
- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: nowe pole `weekly_booking_count` w `Room`.
- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy): testy z kryteriów powyżej.
- Opcjonalnie: mała statyczna klasa pomocnicza z logiką granic tygodnia.

## Otwarte kwestie

- Ticket mówi o "bieżącym tygodniu", a wiki o tygodniu finansowym. Reguła z wiki jest przyjęta, ale warto to potwierdzić z biznesem.
- API `FakeTimeProvider` (`AdjustTime` kontra `SetUtcNow`/`Advance`) i format tekstowy czasu w SQLite potwierdzi dopiero pierwszy uruchomiony test.
- Nie sprawdzono wpływu na testy w `../rezerwo-e2e` ani na `mapRoom` w `web/packages/api-client` (dodatkowe pole w odpowiedzi nie powinno szkodzić, ale nie zweryfikowano). AGENTS.md zaleca sprawdzić e2e dla zmian widocznych dla użytkownika.
