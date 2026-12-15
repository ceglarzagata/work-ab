# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`. Wyznacz granice tygodnia przez `FinanceWeek.LocalDay(now, zone)` i `FinanceWeek.Bounds(day, zone)` (poniedziałek 06:00 czasu lokalnego biura, zob. `.plans/REZ-101.md`). `Bounds` zwraca czas lokalny, więc przelicz obie granice na UTC przez `TimeZoneInfo.ConvertTimeToUtc(..., zone)`. Jeśli `now < startUtc`, użyj `Bounds(day.AddDays(-7), zone)`. Porównaj granice w UTC z `starts_at_utc`. Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia, anulowane rezerwacje, liczniki zerowe i oba filtry sal.
