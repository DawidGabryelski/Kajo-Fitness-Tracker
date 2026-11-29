# Kajo Fitness Tracker

Dashboard w Power BI, który porządkuje i analizuje dane treningowe oraz pomiary ciała Kajo, aby pokazać jego aktywność, postępy i obszary do poprawy.

## 1. Opis i cele projektu

### 1.1 Opis projektu

Projekt powstał jako zgłoszenie do konkursu organizowanego przez Data Acolyte i KajoDataSpace. Zadanie polegało na przygotowaniu dashboardu lub trackera na podstawie pliku z danymi treningowymi Kajo (`004_Tracking_Fitness.xlsx`).

Plik zawiera pięć arkuszy prowadzonych ręcznie:

| Arkusz | Zawartość |
|---|---|
| `sztanga` | ćwiczenia ze sztangą: serie, powtórzenia, ciężar, czas między seriami |
| `male cwiczenia` | ćwiczenia z hantlami i masą ciała (ciężar podany na jedną rękę) |
| `ogolne` | ogólne aktywności z czasem trwania (np. Strength Cardio, joga, orbitrek) |
| `bieznia` | czas, tempo i liczba kroków na sesję |
| `waga` | waga i obwód w pasie, razem z datą i godziną pomiaru |

Dane obejmują okres od września 2024 do listopada 2026. Zostały zapisane w różnej strukturze, w nieregularnych odstępach czasu i zawierają błędy typowe dla ręcznego prowadzenia notatek, dlatego przed analizą wymagały oceny i oczyszczenia.

Projekt zrealizowano w Power BI. Dane przygotowano w Power Query, a wskaźniki policzono miarami w języku DAX.

### 1.2 Cel główny

Dostarczyć Kajo czytelny obraz jego aktywności i postępów oraz wskazać, co może zrobić, aby lepiej zrozumieć swoją aktywność i poprawić ogólną kondycję oraz zdrowie.

### 1.3 Cele szczegółowe

1. **Ocena jakości danych.** Znaleźć problemy i nieprawidłowości w danych, zdecydować, czy je poprawić, oznaczyć, wykluczyć, czy pozostawić, i uzasadnić każdą z tych decyzji.
2. **Dobór wskaźników KPI.** Wybrać mierniki, które najlepiej opisują aktywność i postępy Kajo, oraz wyjaśnić, skąd się biorą i co oznaczają.
3. **Wnioski z analizy.** Wskazać, co dane faktycznie mówią o sile, regularności i stanie ciała Kajo.
4. **Rekomendacje.** Zaproponować konkretne działania wynikające z analizy.
5. **Czytelna prezentacja.** Zebrać wyniki w dashboardzie, który pozwala szybko ocenić aktualny stan i przejść do szczegółów poszczególnych aktywności.

### 1.4 Przyjęte zasady

- Plik źródłowy nie jest edytowany. Wszystkie korekty wykonano w Power Query i są opisane w sekcji 2, dzięki czemu można je odtworzyć przy każdym odświeżeniu danych.
- Brakujące pomiary nie są uzupełniane ani interpolowane, ponieważ dane są zbierane nieregularnie.
- Tam, gdzie wniosek opiera się na niewielkiej liczbie obserwacji, opisano go jako obserwację, a nie jako udowodnioną zależność.

## 2. Czyszczenie danych i wykryte nieprawidłowości

### 2.1 Podejście

Dane zostały zapisane ręcznie, więc przed analizą sprawdzono typy kolumn, wartości skrajne i spójność zapisu w każdym z arkuszy. Wszystkie korekty wykonano w Power Query, w zapytaniach z grupy `Base Tables`. Przyjęto następujące reguły decyzyjne:

- **Poprawiam**, gdy poprawny zapis wynika jednoznacznie z kontekstu (sąsiednie wpisy tego samego ćwiczenia, komentarze, logika ćwiczenia).
- **Poprawiam z zastrzeżeniem**, gdy kontekst mocno wskazuje na literówkę, ale nie ma pewności. Takie założenie jest wtedy opisane wprost.
- **Neutralizuję**, gdy wiersz niesie informację o aktywności, ale nie ma w nim danych liczbowych.
- **Pozostawiam**, gdy zmiana nie wpływa na wyniki albo wymagałaby zgadywania.

### 2.2 Wykryte nieprawidłowości i decyzje

| Nr | Tabela | Problem | Skala | Decyzja | Uzasadnienie |
|---|---|---|---|---|---|
| 1 | `sztanga` | Daty zapisane tekstem z przecinkiem zamiast kropki (`31,07.2026`), przez co kolumna `Dzień` miała mieszane typy | 7 wierszy | Zamiana przecinka na kropkę i zmiana typu na Data | Jednoznaczny błąd zapisu. Bez korekty wiersze nie trafiłyby na oś czasu ani do tabeli aktywności. |
| 2 | `male cwiczenia` | Ten sam błąd zapisu dat (`26.04,2026`, `27.04,2026`) | 13 wierszy | Zamiana przecinka na kropkę i zmiana typu na Data | Jak wyżej. Te wiersze tworzą dwie sesje z kwietnia 2026, które zniknęłyby z analizy regularności. |
| 3 | `sztanga` | Czas między seriami zapisany jako godziny:minuty:sekundy (`02:30:00`), choć z kontekstu chodzi o minuty:sekundy (2 min 30 s) | 383 wiersze | Przeliczenie na sekundy (90, 120, 150, 180) i zmiana nazwy kolumny na `Czas między seriami (sekundy)` | Przerwa 2,5 godziny między seriami jest nierealna. Excel zinterpretował zapis `2:30` jako czas zegarowy. Bez korekty średnia przerwa wyszłaby w godzinach. |
| 4 | `sztanga` | 100 powtórzeń w jednej serii przy ciężarach 20-50 kg (martwy ciąg sumo, wyciskanie, uginanie ze sztangą) | 8 wierszy (11.10.2026 i 17.02.2026) | Zamiana 100 na 10 (poprawka z zastrzeżeniem) | 100 powtórzeń nie jest realne w tym zakresie ciężarów. Wzorzec 30, 40, 45 kg w jednej sesji wygląda na rozgrzewkę, a 10 to najprawdopodobniej literówka z dodatkowym zerem. Bez korekty szacowany 1RM wyniósłby np. 195 kg przy sztandze 45 kg i zafałszował główny KPI. |
| 5 | `sztanga`, `male cwiczenia` | Ciężar 175 kg przy ćwiczeniach z hantlami (wiosłowanie jednorącz, uginanie, przysiad goblet, przysiad z wyciskaniem jednorącz) | 4 wiersze | Zamiana 175 na 17,5 | Przesunięty przecinek. Sąsiednie wpisy tych ćwiczeń z kwietnia i maja 2026 mają 17,5 kg. |
| 6 | `sztanga` | Wiersz zastępczy z 30.07.2026 (`Inne różne ćwiczenia`, komentarz o własnym secie po przerwie): litera `x` w kolumnach liczbowych oraz puste serie i powtórzenia | 1 wiersz | Puste wartości i `x` w ciężarze zamienione na 0. Wiersz pozostaje, więc dzień liczy się jako aktywny | Trening się odbył, więc nie należy go usuwać z regularności. Zero w ciężarze i seriach zapewnia, że nie wpływa on na tonaż. |
| 7 | `bieznia` | Liczba kroków zapisana tekstem z niełamliwą spacją jako separatorem tysięcy (`3 709`) | 11 wierszy | Konwersja na liczbę całkowitą z ustawieniem kultury `pl` | Ustawienie kultury pozwala poprawnie odczytać zapis bez ręcznego usuwania spacji. |
| 8 | `waga` | Godzina pomiaru zapisana jako data i godzina | 35 wierszy | Wyodrębnienie samej godziny (typ Czas) | Godzina jest potrzebna do rozróżnienia pomiarów porannych i wieczornych. |
| 9 | `sztanga`, `ogolne` | Puste komentarze | cała kolumna | Zamiana pustych wartości na pusty tekst | Zapewnia spójny typ kolumny tekstowej. Nie zmienia wyników. |

### 2.3 Zauważone i pozostawione bez zmian

| Obserwacja | Decyzja | Powód |
|---|---|---|
| `Kolejność` = 21 w sesji z 29.03.2026, w której są tylko trzy ćwiczenia | Bez zmian | Kolumna nie jest używana w analizie, a poprawna wartość to tylko przypuszczenie. |
| `Push ups` w arkuszu `sztanga` ma ciężar 1 kg | Bez zmian | To wpis zastępczy dla ćwiczenia z masą ciała, jego wpływ na tonaż jest pomijalny. |
| Różne zapisy tego samego ćwiczenia (`Push ups` i `Push up`) oraz literówki w nazwach | Bez zmian | Nie wpływa na KPI, które opierają się na martwym ciągu sumo. |
| Pomiary wagi o różnych porach dnia (11 z 35 wykonano po 20:00) | Pozostawione, godzina zachowana w danych | Waga wieczorna bywa wyższa, więc godzina pozwala to uwzględnić przy interpretacji. |
| Nieregularne pomiary wagi (najdłuższa luka 144 dni) | Bez interpolacji | Dane uzupełnione sztucznie sugerowałyby dokładność, której nie ma. |
| Dane `bieznia` zaczynają się dopiero 31.07.2026 (11 sesji), a wpisy w `male cwiczenia` kończą się 11.05.2026 | Bez zmian | To ograniczenie zakresu danych, a nie błąd. Wpływa na to, jak ostrożnie można wnioskować o tych aktywnościach. |
