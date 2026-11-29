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


## 3. Model danych

### 3.1 Struktura modelu

Model składa się z kilku warstw. Dane źródłowe są oczyszczone w Power Query, na ich podstawie powstaje tabela aktywności i tabela ćwiczeń siłowych, a wszystko jest połączone wspólnym kalendarzem.

| Tabela | Rola | Opis |
|---|---|---|
| `sztanga` | tabela faktów | ćwiczenia ze sztangą (serie, powtórzenia, ciężar, czas między seriami), jeden wiersz to jedno ćwiczenie w danym dniu |
| `male cwiczenia` | tabela faktów | ćwiczenia z hantlami i masą ciała, ciężar podany na jedną rękę |
| `bieżnia` | tabela faktów | jedna sesja: czas, tempo, liczba kroków |
| `ogolne` | tabela faktów | ogólne aktywności z czasem trwania |
| `waga` | tabela faktów | pomiary wagi i obwodu w pasie z godziną |
| `tabela aktywności` | tabela pomocnicza | jeden wiersz na dzień aktywności, z kolumnami `Ogólne`, `Sztanga`, `Małe Ćwiczenia`, `Bieżnia` (1 oznacza, że dana aktywność wystąpiła) |
| `SIŁOWE` | tabela pomocnicza | wspólna tabela ćwiczeń siłowych (dzień, ćwiczenie, powtórzenia, serie, ciężar, rodzaj) z kolumną obliczeniową `Tonaż` |
| `daty` | wymiar | kalendarz wspólny dla całego modelu |
| `Folder na miary` | tabela miar | przechowuje miary DAX |
| `Miary Siłowe` | parametr pola | pozwala przełączać wykres między miarami: obciążenie, powtórzenia, serie, tonaż |

**Tabela aktywności.** Powstała z dat i typów aktywności czterech źródeł (bieżnia, małe ćwiczenia, ogólne, sztanga). Dane połączono, usunięto duplikaty pary (dzień, typ aktywności), a następnie przestawiono typy w kolumny. Dzięki temu dzień z kilkoma ćwiczeniami liczy się jako jeden dzień aktywny. Tabela ma też kolumnę obliczeniową `Różnica do poprzedniej`, czyli liczbę dni od poprzedniej aktywności, używaną do analizy przerw. Waga nie jest w niej uwzględniona, bo pomiar nie jest aktywnością.

**Tabela SIŁOWE.** Łączy ćwiczenia ze sztangą i ćwiczenia z hantlami oraz masą ciała w jedną strukturę, żeby porównywać je tymi samymi miarami. Kolumna `Tonaż` to iloczyn powtórzeń, serii i ciężaru.

**Kalendarz.** Tabela `daty` została wygenerowana narzędziem Bravo (SQLBI) na podstawie ukrytego szablonu `DateAutoTemplate`. Zawiera rok, kwartał, miesiąc, dzień tygodnia, numer tygodnia oraz hierarchię `Calendar`. Pierwszym dniem tygodnia jest poniedziałek, a kultura modelu to `pl-PL`. Automatyczne tabele dat Power BI są wyłączone, więc model nie tworzy ukrytych kalendarzy dla każdej kolumny z datą.

### 3.2 Relacje

Każda tabela z datą jest połączona z kalendarzem relacją wiele do jednego, od kolumny `Dzień` do `daty[Date]`. Filtr przepływa z kalendarza do tabel faktów.

```mermaid
flowchart LR
    sztanga --> daty
    male["male cwiczenia"] --> daty
    bieznia["bieżnia"] --> daty
    ogolne --> daty
    waga --> daty
    aktywnosci["tabela aktywności"] --> daty
    silowe["SIŁOWE"] --> daty
    daty["daty (kalendarz)"]
```

| Z tabeli | Kolumna | Do tabeli | Kolumna |
|---|---|---|---|
| `sztanga` | `Dzień` | `daty` | `Date` |
| `male cwiczenia` | `Dzień` | `daty` | `Date` |
| `bieżnia` | `Dzień` | `daty` | `Date` |
| `ogolne` | `Dzień` | `daty` | `Date` |
| `waga` | `Dzień` | `daty` | `Date` |
| `tabela aktywności` | `Dzień` | `daty` | `Date` |
| `SIŁOWE` | `Dzień` | `daty` | `Date` |

Między tabelami faktów nie ma żadnych relacji. Łączy je wyłącznie wspólny kalendarz.

### 3.3 Decyzje projektowe

- **Jeden wspólny kalendarz zamiast osobnych dla każdej tabeli.** Jeden filtr daty działa na wszystkie źródła naraz. Tygodnie i miesiące bez aktywności pochodzą z kalendarza, więc zera są widoczne, a nie znikają z wykresów. Przy nieregularnych danych to warunek poprawnej średniej i oceny regularności.
- **Osobna tabela aktywności.** Dni aktywne trzeba liczyć ze wszystkich źródeł jednocześnie, a w tabelach faktów jeden dzień ma wiele wierszy. Tabela z jednym wierszem na dzień eliminuje podwójne liczenie i upraszcza miary regularności.
- **Waga poza tabelą aktywności.** Pomiar wagi nie jest treningiem, więc nie powinien wpływać na wskaźniki regularności. Waga korzysta z kalendarza tak samo jak pozostałe tabele.
- **Wspólna tabela `SIŁOWE`.** Pozwala policzyć tonaż i przełączać wykresy między miarami jednym parametrem pola, bez powielania wizualizacji dla sztangi i hantli.
- **Kolumna `Różnica do poprzedniej` w tabeli aktywności.** Przerwy między aktywnościami są policzone raz i można je wykorzystać w kilku wizualizacjach, np. najdłuższa przerwa.

### 3.4 Ograniczenia modelu

- Tabele faktów mają różną ziarnistość (sztanga: wiele wierszy dziennie, bieżnia: jedna sesja), dlatego nie należy sumować liczby wierszy między tabelami. Do porównań i do liczenia dni aktywnych służy tabela aktywności.
- Ciężar ćwiczeń z hantlami jest podany na jedną rękę. 
- Model nie zawiera osobnych wymiarów ćwiczeń ani typów aktywności. Przy tej liczbie danych wystarczają kolumny tekstowe w tabelach faktów.

## 4. Raport

### 4.1 Statystyka Ogólna  

Pierwsza strona zawiera ogólne informacje o aktywnościach fizycznych. 

-- **1 Karta KPI** -  Pierwsza do lewej zawiera miesięczną średnią treningów oraz liczbę treningów wykonaną w ciągu ostatnich 30 dni.

-- **2 Karta KPI** - Środkowa zawiera szacowany średni i maksymalny 1RM, czyli KPI który pokazuje ile maksymalnie, jednorazowo jest w stanie podnieść jedna osoba. Wynik określono na podstawie najczęściej występującego ćwiczenia, czyli Bar Sumo Deadlift.

-- **3 Karta KPI** - Karta po prawej zawiera WHtR (Waist-to-Height Ratio), czyli wskaźnik stosunku obwodu talii do wzrostu, używany do oceny otyłości brzusznej i ryzyka chorób kardio metabolicznych. Oblicza się go dzieląc obwód talii (w cm) przez wzrost (w cm). Zasada mówi że wynik powyżej 0,50 oznacza podwyższone ryzyko chorób / otyłość. Stąd też stały próg 0,50 oraz wynik liczony na podstawie ostatniego pomiaru.

-- **Wykres liniowy** - Zawiera dane na temat pomiarów wagi i obwodu na przestrzeni czasu z zaznaczą liniami stałymi przerwą trwającą ponad dwa miesiące. 

-- **Tabela / Kalendarz** - Zawiera daty wszystkich aktywności w jednym miejscu.

-- **Karty Aktywności** - Na dole strony znajdują się karty aktywności, które zawierają dodatkowe informacje takie jak ostatnia data wykonania danej aktywności czy maksymalne osiągi.

<img width="1378" height="732" alt="Strona1" src="https://github.com/user-attachments/assets/d9ef51fd-9f4a-41f4-b27d-668ac8f9fdc6" />
(Według stanu na 29.11.2026 r.)

### 4.2 Aktywność Siłowa 

Druga strona skupia się na dominującej aktywności czyli Siłowej (Tabele Sztanga oraz Małe Ćwiczenia).

-- **Slicer**  - Slicer dotyczy wyłącznie wykresu liniowego i zawiera wszystkie ćwiczenia siłowe, czyli takie dla których istnieje kolumna Waga[kg].

-- **Parametr Pola** - Zawiera on miary sumy dla powtórzeń, serii, wagi oraz tonażu. Ta ostatnia to iloraz trzech poprzednich który pozwala kontrolować postęp w treningu. Tonaż dla małych ćwiczeń był wykonywany tak samo jak dla sztangi tj. nie był liczony razy dwa w przypadku hantli.

-- **Wykres Liniowy** - Zawiera miary z parameteru pola opisanego powyżej. 

-- **Wykres Kolumnowy** - Top 5 najczęściej wykonywanych ćwiczeń.

-- **Wykres Słupkowy** - Zawiera zestawienie jednego średniego i maksymalnego RM policzonego dla wszystkich ćwiczeń dla których istnieje waga.

<img width="1372" height="731" alt="Strona2" src="https://github.com/user-attachments/assets/4f429105-b780-49aa-8a80-7d415e7418cd" />
(Według stanu na 29.11.2026 r.)

### 4.3 Regularność

Ostatnia strona zawiera informacje na temat częstotliwości ćwiczeń i aktywności.

-- **1 karta KPI** - Zawiera informacje o średniej i maksymalnej przerwie między jakąkolwiek aktywnością.

-- **2 Karta KPI** - Zawiera informacje o ostatniej odnotowanej aktywności i dniach od ostatniego treningu.

-- **Wykres Liniowy/Krokowy** - Skumulowana liczba aktywności w danym miesiącu.

-- **Wykres Kolumnowy** - Pokazuje w których dniach najczęściej podejmowana jest aktywność.

-- **Wykres Słupkowy 100%** - Udział aktywności na tle wszystkich.

<img width="1379" height="734" alt="Strona3" src="https://github.com/user-attachments/assets/f319add3-396d-455b-bd03-c7518fef5a31" />


# 5 Wnioski i Rekomendacje

## 5. Wnioski i rekomendacje

Liczby poniżej pochodzą z danych po oczyszczeniu (sekcja 2) i są liczone na dzień 29.11.2026. Ostatnia zapisana aktywność to 12.11.2026. Numery w nawiasach odsyłają do kart KPI w dashboardzie: (1) aktywne dni, (2) szacowany 1RM, (3) WHtR.

### 5.1 Wnioski

**1. Siła wyraźnie wzrosła w ciągu roku (KPI 2).**
Szacowany 1RM w martwym ciągu sumo ze sztangą wzrósł z ok. 62 kg w III kwartale 2025 do rekordu 110,5 kg z 31.07.2026. Wyciskanie sztangi leżąc: z ok. 63 kg do 80 kg w III kwartale 2026. Ostatnie sesje (listopad 2026) dają ok. 99 kg w martwym ciągu, czyli ok. 11% poniżej rekordu.

**2. Regularność jest umiarkowana i nierówna (KPI 1).**
W danych jest 133 dni aktywne w okresie od 1.04.2025 do 12.11.2026, co daje średnio 6,65 dnia w miesiącu (miesiące bez aktywności wliczone). Mediana przerwy między aktywnościami to 3 dni, ale 16 z 132 przerw przekroczyło 7 dni, 6 przekroczyło 14 dni, a najdłuższa trwała 44 dni (23.05.2025 do 6.07.2025). We wrześniu 2026 jest tylko 1 dzień aktywny, a od 12.11.2026 do dziś minęło 17 dni bez zapisanej aktywności. Liczba dni aktywnych w kolejnych kwartałach to 30 (IV 2025), 24, 21, 20 i 13 (IV 2026, do 12.11), więc spadek po rekordowym IV kwartale 2025 jest łagodny, a wyraźne są pojedyncze dołki.

**3. Przerwy widać w wynikach.**
Po 54 dniach bez martwego ciągu sumo (18.08 do 11.10.2026) Kajo wrócił od 45 kg i w ciągu czterech tygodni doszedł do 80 kg, podczas gdy 4.08.2026 podnosił 91 kg. Podobnie w podciąganiu: 7 powtórzeń w serii na przełomie 2025 i 2026, a po przerwie w kwietniu i maju 2026 tylko 4-5. W kwietniu 2026, w miesiącu z 5 dniami aktywnymi, szacowany 1RM w martwym ciągu spadł do 80 kg, z 104 kg w marcu. To obserwacje, a nie dowód zależności, bo danych jest niewiele.

**4. Wzrost siły nie przełożył się na obniżenie obwodu w pasie (KPI 3).**
Obwód w pasie spadł z 103 cm (wrzesień 2024) do 92 cm w lutym 2026, ale od listopada 2025 waha się w przedziale 92-97 cm. Ostatni pomiar (10.11.2026) to 96 cm przy wzroście 181 cm, czyli WHtR 0,53. Wskaźnik nigdy nie zszedł poniżej progu 0,50 (najniżej 0,51). Waga w tym czasie mieściła się w przedziale 73,8-78,2 kg. Z danych nie da się ustalić, dlaczego tak jest, bo nie ma w nich informacji o żywieniu ani śnie.

**5. Trening jest skoncentrowany na sztandze, a pozostałe aktywności zanikają.**
Sztanga to 47% zapisanych aktywności (liczonych jako dzień i typ), ogólne 27%, małe ćwiczenia 19%, bieżnia 8%. Wpisy małych ćwiczeń kończą się 11.05.2026. Bieżnia pojawiła się 31.07.2026: 7 sesji w sierpniu, potem po jednej w miesiącu.

### 5.2 Rekomendacje

**1. Główna: ustalić stały rytm i pilnować długości przerw.**
Cel: co najmniej 8 aktywnych dni w ciągu 30 dni (KPI 1), czyli ok. 2 treningi tygodniowo, wobec dzisiejszej średniej 6,65 dnia w miesiącu. Dodatkowa zasada: przerwa nie dłuższa niż 7 dni. W danych taką granicę przekroczyło 16 przerw, a każda długa przerwa kosztowała kilka tygodni odbudowy (wniosek 3). Pomaga stała pora i dni tygodnia zamiast planowania z dnia na dzień.

**2. Po przerwie wracać stopniowo.**
Dane pokazują, że po dłuższej przerwie Kajo i tak zaczyna od wyraźnie lżejszych obciążeń i odbudowuje wynik przez ok. 4 tygodnie. Warto zaplanować to świadomie: zacząć od ciężarów wyraźnie poniżej ostatniego poziomu roboczego i zwiększać je z tygodnia na tydzień, zamiast mierzyć się z rekordem od razu.

**3. Obwód w pasie mierzyć regularnie i przyjąć cel.**
Pomiar raz w tygodniu, rano, w tym samym dniu tygodnia i tą samą techniką (dziś pomiary są rzadkie, a 11 z 35 wykonano wieczorem, więc trudno je porównywać). Cel pośredni: powrót do 92 cm z lutego 2026. Cel docelowy: poniżej 90,5 cm (połowa wzrostu), czyli WHtR poniżej 0,50. Sam trening siłowy w analizowanym okresie nie obniżył talii, więc warto rozważyć też czynniki, których dane nie obejmują, np. żywienie. WHtR jest wskaźnikiem przesiewowym, a w razie wątpliwości warto skonsultować się z lekarzem lub dietetykiem.

**4. Dodać do tygodnia jedną aktywność uzupełniającą.**
Np. bieżnię raz w tygodniu albo powrót do ćwiczeń z hantlami. Dzięki temu rytm nie zależy wyłącznie od sztangi, a w tygodniach, w których sztanga odpada, nadal jest aktywny dzień.

**5. Poprawić sposób zapisu danych.**
Większość nieprawidłowości z sekcji 2 to błędy wpisywania. Pomogą: lista rozwijana z nazwami ćwiczeń, walidacja dat i zakresu powtórzeń (np. do 30), zapis czasu między seriami w sekundach oraz zapisywanie każdej serii osobno. Wtedy przyszłe analizy będą dokładniejsze, bo dziś nie widać wyniku pojedynczej serii.

### 5.3 Ograniczenia wniosków

- Dane prowadzone ręcznie i nieregularnie: 35 pomiarów wagi w ciągu 26 miesięcy (najdłuższa luka 144 dni), więc wnioski o ciele pokazują kierunek, a nie dokładny przebieg.
- 1RM jest szacowany wzorem Epleya z serii roboczych, a nie mierzony próbą maksymalną.
- Dane nie zawierają informacji o żywieniu, śnie ani samopoczuciu, więc nie da się wskazać przyczyn zmian, a jedynie je opisać.
- Dla bieżni (11 sesji) i małych ćwiczeń (wpisy do 11.05.2026) liczba obserwacji jest zbyt mała na wnioski o trendach.
