---
name: sprzedambiznes-scout
description: Buduje i uruchamia w Pythonie narzędzie, które przeszukuje oferty firm na sprzedaż w serwisie sprzedambiznes.pl, zapisuje je do SQLite, filtruje, ocenia (scoring 0–100) pod kątem profilu kupującego (handel, hurt, e-commerce, B2B, części z numerami katalogowymi, zaniedbane technologicznie firmy) i generuje oferty.xlsx oraz raport.md z TOP 20 okazjami. Używaj, gdy użytkownik chce szukać firmy do kupienia, przeskanować / odświeżyć oferty z sprzedambiznes.pl, ocenić okazje przejęcia, zmienić kryteria lub wagi oceny, albo zobaczyć, co się zmieniło od ostatniego przebiegu.
---

# sprzedambiznes-scout — wyszukiwarka firm na sprzedaż

Narzędzie w Pythonie, które etycznie crawluje https://sprzedambiznes.pl, ocenia
oferty pod kątem kryteriów kupującego i przygotowuje raport z najlepszymi
okazjami. Pracuj **krok po kroku**, po każdym kroku pokazuj wyniki pośrednie i
zatrzymuj się w punktach kontrolnych (⛔) na potwierdzenie użytkownika.

Pełna, oryginalna specyfikacja użytkownika: `references/spec.md` — przeczytaj ją
przed pierwszym uruchomieniem. Domyślne parametry: `references/config.example.yaml`.

## Gdzie trzymać kod

Domyślnie w katalogu `business-scout/` w bieżącym repozytorium (chyba że
użytkownik wskaże inny). Jeśli katalog już istnieje — **nie pisz od nowa**,
użyj istniejącego kodu, configu, cache i bazy (przejdź do „Ponowne uruchamianie”).

Docelowa struktura:

```
business-scout/
├── config.yaml          # WSZYSTKIE parametry: limity, branże, słowa kluczowe, wagi
├── scout/
│   ├── http.py          # klient HTTP: rate limit, User-Agent, retry, cache na dysku
│   ├── parse.py         # parsowanie listy i strony oferty (BeautifulSoup)
│   ├── db.py            # schemat SQLite + upsert + historia zmian
│   ├── filter.py        # wstępny filtr z licznikami powodów odrzucenia
│   ├── score.py         # scoring 0–100 + czerwone flagi
│   ├── llm.py           # opcjonalna analiza LLM dla TOP 50 (tylko gdy jest klucz)
│   └── report.py        # oferty.xlsx, raport.md, podsumowanie
├── run.py               # CLI: recon | crawl | filter | score | report | update | all
├── requirements.txt     # requests, beautifulsoup4, lxml, pyyaml, openpyxl (+ anthropic opcjonalnie)
├── cache/               # pobrane HTML (gitignore)
├── data/scout.db        # SQLite (gitignore)
└── README.md            # instrukcja uruchomienia po polsku
```

Pisz czytelny kod z komentarzami (po polsku lub angielsku — konsekwentnie).
Dodaj `cache/`, `data/`, `out/` do `.gitignore`.

## Zasady crawlowania (obowiązkowe, nie negocjowalne)

1. **Najpierw** pobierz `https://sprzedambiznes.pl/robots.txt` i znajdź regulamin
   serwisu. Sprawdź `Disallow` dla `/firmy-na-sprzedaz` i stron ofert oraz zapisy
   o automatycznym pobieraniu / scrapingu / kopiowaniu treści.
   ⛔ Jeśli robots.txt lub regulamin tego zabraniają — **zatrzymaj się**, zacytuj
   odpowiedni fragment i zapytaj użytkownika. Nie szukaj obejść.
2. Max **1 zapytanie na 2–3 s** (losowy odstęp z tego zakresu; respektuj też
   `Crawl-delay`, jeśli większy). Nagłówek `User-Agent` opisujący cel, np.
   `sprzedambiznes-scout/1.0 (prywatne wyszukiwanie firmy do zakupu; niskie natężenie)`.
   Ponawianie z rosnącym odstępem (np. 5/15/45 s) przy 429/5xx/timeout; przy 403
   lub CAPTCHA — przerwij i zgłoś użytkownikowi.
3. Tylko strony publiczne. **Bez logowania**, bez omijania zabezpieczeń. **Nie
   zapisuj danych kontaktowych ani osobowych** sprzedających (imiona, telefony,
   e-maile) — usuń je z opisu przed zapisem do bazy/raportu. Adres www firmy
   można zapisać, jeśli jest podany w ofercie.
4. Każdą pobraną stronę zapisuj w `cache/` (klucz = hash URL). Kolejne przebiegi
   czytają z cache; strony list odświeżaj, strony ofert tylko nowe lub zmienione.

Jeśli sieć w środowisku blokuje host (błąd proxy), powiedz o tym użytkownikowi
zamiast zgadywać dane.

## Krok 1: rozpoznanie ⛔

- Przeanalizuj listę `/firmy-na-sprzedaz`: paginację (`strona=`), filtry branży
  (`b=`) i województwa (`w=`), jak wyglądają linki do ofert, ile jest stron/ofert.
- Pobierz **jedną** stronę listy i **jedną** stronę oferty. Pokaż tabelę: pole →
  przykładowa wartość → selektor/źródło → czy dostępne. Wymień pola, których nie
  da się wyciągnąć.
- Podaj szacunek: liczba zapytań i czas pełnego pobierania przy 2–3 s/zapytanie.
- ⛔ **Potwierdź plan z użytkownikiem przed pełnym pobieraniem.**

## Krok 2: pobranie danych → SQLite

Tabela `offers` (klucz: numer oferty, fallback URL). Pola:
tytuł, URL, numer oferty, data aktualizacji, cena, przychody, dochody, rok
założenia, liczba pracowników, lokalizacja, województwo, branże, charakter
działalności, zakres sprzedaży (całość / udziały / ZCP), adres strony firmy,
pełny opis, „nieruchomości i urządzenia”, „wsparcie posprzedażowe”, „powód
sprzedaży”. Dodatkowo: `first_seen`, `last_seen`, `content_hash`, `is_active`,
surowe teksty kwot (np. „ok. 300 tys. zł”, „szacunkowy”) obok wartości liczbowych.

Parsowanie kwot: obsłuż „tys.”, „mln”, spacje, przecinki, zakresy, „do
negocjacji”, brak ceny → `NULL`. Zachowaj informację, czy dochód jest roczny /
miesięczny (przelicz na roczny) i czy jest „szacunkowy” / „właściciela”.

Pokaż: ile ofert pobrano, kompletność pól (% niepustych), 3 przykładowe rekordy.

## Krok 3: wstępny filtr

Odrzuć: cena > `max_price` (oferty bez ceny zostają, jeśli pasują tematycznie)
oraz wykluczone branże / słowa kluczowe z configu. Pokaż tabelę: ile zostało,
ile odpadło i **z jakiego powodu** (jedna oferta może mieć kilka powodów —
licz główny i wszystkie).

## Krok 4: scoring 0–100

Wszystkie wagi, progi i słowa kluczowe w `config.yaml`. Dla każdej oferty zapisz
wynik cząstkowy każdej kategorii + listę uzasadnień + listę czerwonych flag.

- **Wycena**: cena ÷ dochód roczny (niżej = lepiej) i marża dochód ÷ przychód.
  Wartość cena/dochód < 1 traktuj podejrzliwie (prawdopodobnie błędne dane —
  flaga, nie bonus).
- **Kompletność danych**: przychody, dochody, rok założenia.
- **Dopasowanie do profilu**: handel/hurt/B2B/e-commerce/dystrybucja części,
  potencjał SEO i sprzedaży w UE, nisza z numerami katalogowymi (słowa: „numer
  katalogowy”, „części zamienne”, „OEM”, „indeks”, „komponenty”, „łożyska”…).
- **Potencjał modernizacji**: brak sklepu, stara strona, sprzedaż telefoniczna /
  mailowa, ręczne procesy, długi staż firmy.
- **Stabilność**: wiek firmy, stali klienci, wsparcie przy przekazaniu.
- **Bonus lokalizacji**: dolnośląskie.
- **Czerwone flagi** (odejmują punkty, zawsze wypisane): dochód „szacunkowy” /
  „właściciela”, firma oparta na pracy właściciela, teren/lokal poza transakcją,
  zależność od jednego klienta/kanału, brak danych finansowych, sezonowość,
  sprzedaż udziałów (przejęcie zobowiązań), podejrzanie niska cena.

Wynik przytnij do 0–100. Pokaż rozkład wyników i TOP 10 z rozbiciem punktów.

**LLM (opcjonalnie)**: ⛔ zapytaj użytkownika, czy ma klucz API (np.
`ANTHROPIC_API_KEY`). Jeśli tak — dla 50 najlepszych ofert krótka analiza opisu
(dopasowanie, ryzyka, potencjał modernizacji, pytania do sprzedającego) jako
JSON; wynik LLM może korygować score w ograniczonym zakresie (waga w configu).
Bez klucza — pomiń ten krok, wszystko działa na słowach kluczowych. Klucz tylko
ze zmiennej środowiskowej, nigdy w configu ani w repo. Do budowy wywołań
Claude API użyj skilla `claude-api` (aktualne ID modeli).

## Krok 5: wyniki (katalog `out/`)

1. **`oferty.xlsx`** (fallback CSV): wszystkie oferty po filtrze, sortowane wg
   wyniku. Kolumny: wynik, tytuł, cena, przychody, dochody, cena/dochód, marża,
   lokalizacja, branża, czerwone flagi, URL (klikalny). Zamroź nagłówek, autofiltr.
2. **`raport.md`** po polsku: TOP 20 — dla każdej: kluczowe liczby, uzasadnienie
   wyniku, główne ryzyka, lista 5–8 konkretnych pytań do sprzedającego.
3. **Podsumowanie** (w raporcie i w czacie): mediana cena/dochód w interesujących
   branżach, ile ofert ogółem / po filtrze / z wynikiem ≥ progu.

## Ponowne uruchamianie (`python run.py update`)

- Odśwież strony list, porównaj z bazą: pobierz tylko oferty nowe lub ze zmienioną
  datą aktualizacji / hashem.
- Oferty nieobecne na liście → `is_active = 0` (nie kasuj).
- Zapisz zmiany w tabeli `changes` (nowa / zmiana ceny / zmiana pól / usunięta).
- Przelicz filtr + scoring + raporty i pokaż diff: nowe oferty (z wynikiem),
  zmiany cen (stara → nowa), oferty usunięte, awanse do TOP 20.

## Zmiana kryteriów

Gdy użytkownik chce zmienić limit ceny, branże, wagi itp. — edytuj tylko
`config.yaml` i uruchom `python run.py score report` (bez ponownego crawlowania).
