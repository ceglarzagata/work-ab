# REZ-101: Analiza wpływu zmian na rezerwo-app, rezerwo-e2e i rezerwo-reports

## Streszczenie

Zmiana dodaje pole `weekly_booking_count` do endpointu `GET /rooms`. Jest to zmiana wewnętrzna API — nowe pole, brak usunięć ani zmian sygnatury. Wpływ na e2e jest jasny (test musi być zaktualizowany). Wpływ na raporty ujawnia **konflikt reguł tygodnia** między API (06:00 wg wiki) a raportami (00:00 wg definicji), który wymaga rozstrzygnięcia.

---

## 1. Zmiany w `rezerwo-app`

### Zakres zmian (z `.plans/REZ-101-changes.md`)

- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`
  - Wstrzyknąć `TimeProvider`
  - Dodać `JOIN offices o ON o.id=r.office_id`
  - Dodać `time_zone` do `RoomRow`
  - Liczyć rezerwacje na podstawie granic tygodnia (FinanceWeek.LocalDay + FinanceWeek.Bounds)
  - Mapować wynik na `Room` z nowym polem `weekly_booking_count`

- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`
  - Dodać `int weekly_booking_count` do `Room`

- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy)
  - Testy obu granic tygodnia dla Warszawy i Lizbony
  - Rezerwacje na granicach tygodnia (poniedziałek 06:00, koniec 06:00)
  - Rezerwacje anulowane (nie liczone)
  - Sale bez rezerwacji (licznik = 0)
  - Filtry `officeId` i `equipment`
  - Okno poniedziałek 00:00–06:00 lokalnie (poprzedni tydzień)

### Zależności w `rezerwo-app`

**RoomsController → FinanceWeek** (już importowana)
- Wymaga biblioteki `Rezerwo.Finance.Weeks` (dostępna: `.dll` jest w `api/lib/`)
- Metody: `LocalDay`, `Bounds` (czas lokalny `Unspecified`)

**RoomsController → TimeProvider** (już wstrzyknięta w innych kontrolerach)
- Singleton z `Program.cs`
- Testach podmieniany przez `FakeTimeProvider` z `ApiFactory`

**RoomRow** rozszerzony o `time_zone`
- Wymaga JOIN do `offices` (już używane w `Availability`)
- Bezpieczne — tylko dodanie pola, brak zmian w `Room` administracyjnym

### Testowość

**HttpSmokeTests** (linia 16-22 `HttpSmokeTests.cs`)
- Ping `/rooms` sprawdza OK (200)
- Po zmianach: przejdzie bez modyfikacji (dodajemy pole, nie usuwamy)

**OccupancyWindowTests**
- Testuje `OccupancyWindow` (inna klasa, inne reguły tygodnia od 00:00)
- Bez wpływu (nie używa `RoomsController`)

**Nowe testy `WeeklyRoomCountTests`**
- Wymagane (kryterium akceptacji)
- Muszą sprawdzić granicę 06:00 (reguła z wiki)
- Daty: domyślny zegar 2026-12-01T09:00Z (wtorek), granice w sekcji "Granice dla testów"

---

## 2. Zmiany w `rezerwo-e2e`

### Bezpośrednio narażone pliki

**`tests/api-rooms.spec.ts`** (linii 14-23)
```typescript
expect(Object.keys(room).sort()).toEqual([
  "capacity",
  "equipment",
  "hourly_rate_minor",
  "id",
  "is_active",
  "name",
  "office_id",
  // ← MUSISZ DODAĆ "weekly_booking_count" tutaj
]);
```

**Status tych testów bez zmian:**
- `admin-rooms.spec.ts` — testuje POST/PUT, nie GET `/rooms` (bez zmian)
- `fixtures/occupancy-response.ts` — zawiera `bookings_in_week` dla innego endpointu (fixture gotowa, ale nieużywana aktualnie)

### Wymagane zmiany

| Plik | Zmiana | Powód |
|------|--------|-------|
| `api-rooms.spec.ts` | Dodaj `"weekly_booking_count"` do oczekiwanego zestawu pól (linia 14-22, posortowany) | Nowe pole zwracane przez API |

### Bezpieczeństwo zmian

- Zmiana jest lokalna w tescie
- Nie zmienia kontraktu API dla innych polí
- Nie wpływa na testy admin czy inne e2e

---

## 3. Zmiany w `rezerwo-reports`

### Status quo: funkcja raportów

**`definicje.md` (linia 5-15)**
```
Week: Od poniedziałku o 00:00 przez koniec niedzieli w strefie biura.
Bookings in a week: Rezerwacje potwierdzone zaczynające się między 
  poniedziałkiem 00:00 a końcem niedzieli w strefie biura.
```

**`raport_tygodniowy.py` — funkcja `_week_bounds` (linii 20-25)**
```python
monday = local_day - timedelta(days=local_day.weekday())  # Poniedziałek 00:00
start_local = datetime.combine(monday, time.min, tzinfo=zone)  # Poniedziałek 00:00
next_monday = monday + timedelta(days=7)  # Następny poniedziałek
end_local = datetime.combine(next_monday, time.min, tzinfo=zone)  # Następny poniedziałek 00:00
```

**Test w `test_raport.py` (linia 43-54)**
- `test_report_shows_new_week_at_0030_on_monday_office_time`
- Potwierdzenie: nowy tydzień pokazuje się o 00:30 (pół godziny po północy lokalnie)

### KONFLIKT: Reguła tygodnia (06:00 vs 00:00)

**Reguła z OpenWiki (plan REZ-101-with-lsp, linia 14-21)**
- Tydzień biura zaczyna się **poniedziałek 06:00** czasu lokalnego
- Kończy się tuż przed 06:00 w następny poniedziałek (koniec wyłączony)
- Źródło: wiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week`
- **Reguła finanisowa** — zaproponowana dla API

**Reguła z raportów (`rezerwo-reports/definicje.md` i `raport_tygodniowy.py`)**
- Tydzień zaczyna się **poniedziałek 00:00** czasu lokalnego
- Kończy się następny poniedziałek 00:00 (koniec wyłączony)
- **Reguła istniejąca** — testowana, działająca

### Scenariusze konfliktu

Dla rezerwacji na **poniedziałek 06:00 lokalnie**:

| Scenariusz | API (06:00 wiki) | Raport (00:00 def.) | Wynik |
|-----------|------------------|-------------------|-------|
| Rezerwacja na 06:30 lokalnie poniedziałek | Liczona (w nowym tygodniu) | Liczona (w tygodniu, bo 00:00–00:00) | ✓ Zgoda |
| Rezerwacja na 03:00 lokalnie poniedziałek | Nie liczona (w poprzednim) | Liczona (w nowym tygodniu) | ✗ **Konflikt** |
| Rezerwacja o 05:59 lokalnie poniedziałek | Nie liczona (przed 06:00) | Liczona | ✗ **Konflikt** |

### Wpływ na e2e

**Nie ma bezpośredniego testowania raportów w `rezerwo-e2e`** (testy end-to-end dla pracownika i managera, nie dla raportów).

Jednak jeśli interfejs użytkownika managera będzie wyświetlać liczbę rezerwacji (na podstawie API lub raportów), liczby mogą się nie zgadzać dla rezerwacji w oknie 00:00–06:00.

### Wymagane działania

**Opcja A: Zaktualizuj raporty na 06:00** (wyrównaj do wiki/API)
- Zmień `_week_bounds` aby zaczynać od 06:00
- Zaktualizuj test `test_report_shows_new_week_at_0030_on_monday_office_time`
- Ryzyka:
  - Raport zmieni wyniki dla rezerwacji 00:00–06:00
  - Produkcja mogła polegać na obecnej regule
  - **Wymaga ⚠️ biznesowej weryfikacji**

**Opcja B: Zmień wiki/API na 00:00** (wyrównaj do raportów)
- Zmień plan `.plans/REZ-101-with-lsp` (sekcja "Reguła tygodnia")
- Zmień `WeeklyRoomCountTests` (granice dla Warszawy/Lizbony)
- Ryzyka:
  - OpenWiki była źródłem — zmiana może wymagać zgody biznesu
  - Konflikt z czystą regułą finansową
  - **Wymaga ⚠️ biznesowej weryfikacji**

**Opcja C: Pozostaw obie reguły i udokumentuj**
- API (06:00) dla `weekly_booking_count`
- Raporty (00:00) dla `bookings_in_week`
- Dodaj do `definicje.md` uwagę o różnicy
- Ryzyka:
  - Duplikacja logiki, różne wyniki dla tego samego okresu
  - Zamieszanie dla użytkownika
  - **Wymaga ⚠️ biznesowej weryfikacji**

---

## 4. Luki w testach i potencjalne problemy

### A. Test `api-rooms.spec.ts` (wymaga zmian)

**Obecny problem:**
```typescript
// Linie 14-22: Oczekiwane pola nie zawierają "weekly_booking_count"
expect(Object.keys(room).sort()).toEqual([
  "capacity", "equipment", "hourly_rate_minor", "id",
  "is_active", "name", "office_id",
  // ← brakuje "weekly_booking_count"
]);
```

**Rezultat:**
- Test **się psuje** gdy dodamy pole
- Musi być zaktualizowany przed merge/push

### B. E2E brak testowania licznika

**Problem:**
- Test `api-rooms.spec.ts` sprawdza tylko typ odpowiedzi
- Nie sprawdza **wartości** `weekly_booking_count`
- Nie spawdza czy licznik jest obliczany poprawnie dla obu biur

**Ryzyko:**
- API może zwrócić `weekly_booking_count: null` lub zły typ
- E2E nie złapie błędu

**Rekomendacja:**
- Rozważ dodanie testu np. `api-rooms-weekly-count.spec.ts`
- Zaloguj się, sprawdź `/rooms?officeId=1`, weryfikuj liczniki są liczbami

### C. Raporty: potencjalna niezgodność

**Problem:**
- Raport może pokazywać różne liczby dla rezerwacji 00:00–06:00
- Liczba rezerwacji w API ≠ liczba w raporcie dla tego samego okresu

**Ryzyko:**
- Użytkownik widzi 5 rezerwacji w API, 6 w raporcie → zamieszanie
- Nie pokrywa się z `bookings_in_week` w raportach

**Rekomendacja:**
- **Musi być rozstrzygnięcie przed implementacją** (patrz sekcja 3)
- Wymaganą biznesową weryfikację którea reguła jest "słuszna"

### D. Seed danych w testach

**Problem (z `.plans/REZ-101-with-lsp`, linija 55):**
- Seed tworzy 20 rezerwacji na dni od następnego dnia po `now`
- Zegar ustalony przez `Clock.AdjustTime` przesuwa seed razem
- Rezerwacje na granicach tygodnia nie mogą być wstawione przez `/bookings` (wymaga godzin pracy)

**Rekomendacja:**
- Testy muszą wstawić dane bezpośrednio do SQLite (`Db.Open()`)
- Użyj `DateTime` UTC (`.UtcDateTime`), nie surowych napisów
- Izoluj testy: `DELETE FROM bookings` lub uwzględnij seed

---

## 5. Zależności między projektami

```
rezerwo-app (API)
  ├── Zwraca weekly_booking_count w /rooms
  │
rezerwo-e2e
  ├── Testuje shape odpowiedzi (musi zaktualizować api-rooms.spec.ts)
  └── Mógłby testować wartości (rozważ dodać test)

rezerwo-reports
  ├── Definiuje bookings_in_week (00:00 reguła)
  ├── KONFLIKT: API (06:00) vs Raporty (00:00)
  └── Wymaga biznesowej decyzji przed implementacją API
```

---

## 6. Podsumowanie zmian

| Projekt | Plik | Zmiana | Priorytet | Uwagi |
|---------|------|--------|-----------|-------|
| rezerwo-app | RoomsController.cs | Dodaj TimeProvider, JOIN, licznik | MUSI | Wymagane przez plan |
| rezerwo-app | RoomModels.cs | Dodaj weekly_booking_count do Room | MUSI | Wymagane przez plan |
| rezerwo-app | WeeklyRoomCountTests.cs | Nowy test | MUSI | Wymagane przez kryteria |
| rezerwo-e2e | api-rooms.spec.ts | Dodaj "weekly_booking_count" do oczekiwanego zestawu pól | MUSI | Test się psuje bez tego |
| rezerwo-e2e | Nowy test (opcjonalnie) | Sprawdź wartości weekly_booking_count | POWINNA | Pokrycie funkcjonalności |
| rezerwo-reports | definicje.md, raport_tygodniowy.py, test_raport.py | Wyrównaj regułę tygodnia (06:00 lub 00:00) | DECYZJA | Konflikt — czeka na biznesowe rozstrzygnięcie |

---

## 7. Kroki przed implementacją

1. ⚠️ **Ustaw konflikt reguły tygodnia:**
   - Czy API powinna liczyć od 06:00 (wiki) czy od 00:00 (raporty)?
   - Czy raport powinna być zaktualizowana do 06:00?
   - Biznesowe potwierdzenie przed zmianami kodu

2. ✅ **Zaplanuj testy e2e:**
   - Zaktualizuj `api-rooms.spec.ts` (dodaj pole)
   - Opcjonalnie: nowy test dla wartości licznika

3. ✅ **Przygotuj dane testowe:**
   - Zaplanuj INSERT rezerwacji na granicach (06:00 lokalnie)
   - Zaplanuj DELETE seed lub izolację testów

4. ✅ **Implementuj w kolejności:**
   - RoomModels (nowe pole)
   - RoomsController (logika)
   - WeeklyRoomCountTests (testy)
   - Zaktualizuj api-rooms.spec.ts (e2e)
   - Opcjonalnie: raport (jeśli decyzja biznesowa mówi wyrównać)
