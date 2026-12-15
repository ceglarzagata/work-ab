# REZ-101: Porównanie analiz wpływu (solo vs parallel)

Dwie analiz: `impact-solo.md` (autorstwa Claude solo) i `impact-parallel.md` (trzech podagentów). Porównanie: wspólne ustalenia, luki, przydatność.

---

## 1. Wspólne ustalenia (oba znalazły)

| Ustalenie | impact-solo | impact-parallel |
|-----------|-----------|----------------|
| **Konflikt reguł tygodnia (06:00 vs 00:00)** | ✅ Wyraźnie wskazany jako KONFLIKT (sekcja 3) | ✅ Tabela 3, linie 48-54 (raport musi się zmienić) |
| **api-rooms.spec.ts wymaga zmian** | ✅ Musi dodać "weekly_booking_count" (sekcja 4) | ✅ Linia 34 (złamie się test, 7 kluczy → 8) |
| **Seed danych — wstawić przez SQLite** | ✅ Rezerwacje na granicach 06:00 (sekcja 4.D) | ✅ Linie 23, 97 (godziny pracy 08:00-20:00 odrzucą pn 06:00) |
| **Nowy test WeeklyRoomCountTests.cs** | ✅ Wymagany (sekcja 4.B) | ✅ W planie (linia 82) |
| **Nie ruszać: Availability, OccupancyWindow** | ✅ Zaznaczono (sekcja 1) | ✅ Linie 16-17 (ryzyko kopiowania logiki) |
| **Dwie strefy (Warszawa/Lizbona)** | ✅ Różne offsety UTC (sekcja 1) | ✅ Linia 94 (ta sama chwila UTC liczona inaczej) |
| **TimeProvider, JOIN offices, time_zone** | ✅ Wymagane w RoomsController (sekcja 1) | ✅ Linia 13-14 |
| **weekly_booking_count vs bookings_in_week** | ✅ Zaznaczony konflikt nazw (sekcja 3) | ✅ Linia 52, 76 |

---

## 2. Co znalazło parallel, ale pominąłem solo?

**Bardzo szczegółowe i cenne dla implementacji:**

### 2.1 Kompletna mapa wszystkich plików rezerwo-app (impact-parallel sekcja 1, tabela linie 11-28)

Impact-parallel wymienia każdy plik z kodem:
- Martwy kod: `occupancy-caption.ts`, `BookingExportKey`, `RecurrenceSlot`
- Każdy plik z kontekstem i ryzykiem
- Oznaczenia [U] (ustalenie z kodu) vs [P] (przypuszczenie)

**Impact-solo: tylko pliki bezpośrednio zmieniane** — brakuje mapy ryzyka dla otoczenia.

### 2.2 Luki w testach — bardzo szczegółowe (impact-parallel sekcja 6, linie 90-110)

Parallel wymienia 20+ konkretnych wektorów testowych:

**DST (zmiana czasu)**
- Impact-solo nie wspomina DST
- Impact-parallel: 2026-03-29 (wiosna), 2026-10-25 (jesień), lato
- Konkretnie: "Zimą Lizbona (UTC+0) maskuje brak konwersji `ConvertTimeToUtc`" (linia 95)

**Formaty danych**
- Impact-solo ogólnie — "Format zapisu czasu w SQLite" [P]
- Impact-parallel: "spacja zamiast T w starts_at_utc, brak tzinfo w now" (linie 109-110)

**Regresje**
- Niezmienione trasy: availability, /admin/rooms (sprawdzenie że się nie psuje)
- Helper do wstawiania rezerwacji przez SQLite (brakuje)

**Konkrety testów**
- "rezerwacja nachodząca na granicę (liczona po `starts_at_utc`)" — wktor testowy
- "aktywna sala z licznikiem 0, nieaktywna sala" — edge case'y

### 2.3 Martwe fixture'y w e2e (impact-parallel sekcja 2, linie 37-43)

Impact-parallel odkrył:
- `occupancy-response.ts`: granica 23:00Z (00:00), nigdzie nie używana
- `dashboard-calendar.ts`: `firstDayOfWeek: 1`, nigdzie nie używana
- Konkluzja: **"wszystkie martwe, wykonywane są tylko trzy specyfikacje"**

**Impact-solo: nie zauważyłem martwych fixture'ów** — przeszedłem tylko api-rooms.spec.ts.

### 2.4 Problemy w raportach — SQL (impact-parallel linie 56-61)

Impact-parallel ujawnił:
- `sql/` używa innych reguł: 00:00, `%W` (ISO week), `date_trunc` (Postgres!)
- `partition_key` i `rolling_activity.py` niezgodne z 06:00
- Tabele (`room_occupancy_day`, `booking_fact`) nigdzie nie wywoływane [P]
- **SQL nie będzie działać w SQLite** (`date_trunc` to Postgres)

**Impact-solo: skupiłem się na Python, nie na SQL** — brakuje tego zagrożenia.

### 2.5 Konkretne pytania do potwierdzenia (impact-parallel sekcja 7, linie 111-117)

Impact-parallel formułuje 5 decyzji:
1. Semantyka `--tydzien` z samą datą (tydzień od 06:00 tego dnia?)
2. Nazwa pola wspólnego: `weekly_booking_count` czy `bookings_in_week`
3. Czy `rezerwo-reports` wchodzi w REZ-101 czy osobne zadanie
4. Czy `finance_partition` i `sql/` podlegają regule 06:00
5. Czy `api-rooms.spec.ts` dopisujemy do zakresu REZ-101

**Impact-solo: wskazuję konflikt, ale nie formułuję pytań tak precyzyjnie.**

---

## 3. Co znalazłem solo, ale parallel pominął?

**Strukturalne spojrzenie, bardziej strategiczne:**

### 3.1 Wyraźne opcje rozwiązania konfliktu (impact-solo sekcja 3)

Solo oferuję trzy ścieżki (Opcja A/B/C):

**Opcja A: Zaktualizuj raporty na 06:00** (wyrównaj do wiki/API)
- Zmień `_week_bounds` i test
- Ryzyka: raport zmieni wyniki, może produkcja polegała na 00:00
- **Wymaga biznesowej weryfikacji**

**Opcja B: Zmień wiki/API na 00:00** (wyrównaj do raportów)
- Zmień plan REZ-101
- Ryzyka: OpenWiki była źródłem, konflikt z regułą finansową
- **Wymaga biznesowej weryfikacji**

**Opcja C: Pozostaw obie reguły i udokumentuj**
- API (06:00) i Raporty (00:00) obok siebie
- Ryzyka: duplikacja, zamieszanie
- **Wymaga biznesowej weryfikacji**

**Impact-parallel: wskazuje zmianę, ale nie daje opcji alternatywnych.**

### 3.2 Diagram zależności między projektami (impact-solo sekcja 5)

Solo pokazuję ASCII diagram:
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

**Impact-parallel: opisuje zależności słownie (sekcja 4), brak wizualizacji.**

### 3.3 Podniesienie na temat `mapRoom` i frontendu (impact-solo sekcja 1)

Solo wyjaśniam:
- `weekly_booking_count` zostaje w API, nie trafia do frontu
- Type `Room` w `api-client` bez zmian
- Frontend nie będzie wyświetlać tego pola

**Impact-parallel: wspomina `mapRoom` linia 27, ale nie w kontekście tego co się zmienia.**

### 3.4 Tabela podsumowującą zmiany (impact-solo sekcja 6)

Solo formatuję jasną tabelę:

| Projekt | Plik | Zmiana | Priorytet | Uwagi |
|---------|------|--------|-----------|-------|
| rezerwo-app | RoomsController.cs | Dodaj TimeProvider, JOIN, licznik | MUSI | ... |

**Impact-parallel: wyszczególnia wszystkie pliki, ale bez takiej syntezy.**

---

## 4. Tabela: który dokument dla czego?

| Scenariusz | impact-solo | impact-parallel |
|-----------|-----------|----------------|
| **Szybkie zrozumienie co się zmienia** | ✅ 10 min czytania | ⏳ 20 min, szczegółowy |
| **Pełna inventaryzacja ryzyk** | ⚠️ Ogólnie | ✅ Każdy plik, każde ryzyko [U]/[P] |
| **Decyzja biznesowa (06:00 czy 00:00)** | ✅ 3 opcje, scenariusze | ⚠️ Wskazuje problem, brak opcji |
| **Gotowy plan dla testera** | ⚠️ Wymienia testy | ✅ 20+ wektorów, DST, formatów |
| **Przygotowanie do code review** | ✅ Zbiorczo | ✅ Każdy plik z kontekstem |
| **Wykrycie luk w testach** | ⚠️ Szkicowo | ✅ Luki dla każdego projektu |
| **Mapa martwego kodu** | ❌ Pominięte | ✅ Wyraźnie: `occupancy-caption`, fixture'y |
| **Zagrożenia SQL** | ❌ Pominięte | ✅ `date_trunc` Postgresa w SQLite |
| **Strategiczny obraz ryzyka** | ✅ Wyraźne opcje | ⚠️ Każdy element, brak holizmu |

---

## 5. Wnioski

### Która analiza jest bardziej przydatna przed implementacją?

**impact-parallel** — dla testera i developera
- Każdy plik z tabelą — nic się nie zagubi
- Konkretne zagrożenia [U] vs założenia [P]
- 20+ wektorów testowych — tester wie dokładnie co pisać
- Martwe fixture'y i SQL — nie marnować czasu na nieużywane kody
- Luki DST i formaty — wszystko pokryte

**impact-solo** — dla product ownera i architekt
- Wyraźnie trzy opcje rozwiązania konfliktu (06:00 vs 00:00)
- Czysty obraz zależności (diagram)
- Lepiej dla decyzji biznesowej
- Szybsza lektura (10 vs 20 minut)
- Strategiczny widok ryzyka

### Idealne podejście: czytać oba

1. **Solo na początek** — strategia i decyzja biznesowa (która opcja?)
2. **Parallel do detali** — każdy plik, testów, zagrożenia
3. **Solo znowu na koniec** — summary dla stakeholders

### Luki, które żaden z dokumentów nie pokrył

1. **Impact-parallel nie uwzględnia opcji rozwiązań** — tylko wskazuje problem
2. **Impact-solo nie mapuje SQL** — skupia się na Python i API
3. **Oba pomijają**: jaka będzie komunikacja zmian dla użytkownika (nowe pole w API)?
4. **Oba pomijają**: czy `--tydzien` poniedziałek 06:00 czy 00:00 (semantyka daty)?

---

## 6. Rekomendacje przed implementacją

### Obowiązkowe
1. ✅ Czytaj impact-parallel sekcję 1 (każdy plik)
2. ✅ Czytaj impact-solo sekcję 3 (opcje konfliktu)
3. ✅ Mów z biznesem: która opcja?

### Zalecane dla quality
1. ✅ Czytaj impact-parallel sekcję 6 (luki w testach)
2. ✅ Czytaj impact-solo sekcję 4 (edge case'y)
3. ✅ Sprawdź martwe kody (impact-parallel linia 43)
4. ✅ Uwaga na SQL (impact-parallel linia 59)

---

## Metoda analiz

**impact-solo**: solo czytanie kodu bez LSP, bez runowania testów/aplikacji.
- Przeczytałem: plany, kod RoomsController, RoomModels, e2e testy, raport Python, testy raportów.
- Spojrzenie jednoosobowe, bardziej strategiczne.

**impact-parallel**: trzej podagenci, każdy projekt osobno, również read-only.
- Przeczytali więcej plików, bardziej szczegółowe mapowanie.
- Trzy perspektywy, ale brak synchronizacji między nimi (np. SQL).
- Oba nie uruchamiały testów, Dockera, LSP.
