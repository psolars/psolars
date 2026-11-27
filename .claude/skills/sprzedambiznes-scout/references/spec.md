# Oryginalna specyfikacja użytkownika

Zbuduj w Pythonie narzędzie, które przeszuka oferty firm na sprzedaż w serwisie https://sprzedambiznes.pl, oceni je pod kątem moich kryteriów i przygotuje raport z najlepszymi okazjami. Pracuj krok po kroku i pokazuj mi wyniki pośrednie.

## Moje parametry (łatwe do zmiany w jednym pliku config)
- Cena zakupu: do 400 000 zł. Oferty bez podanej ceny też uwzględnij, jeśli pasują tematycznie.
- Preferowane: handel, hurtownie, sklepy internetowe, dystrybucja części i komponentów, zaopatrzenie techniczne i przemysłowe, B2B, firmy z potencjałem sprzedaży online i ekspansji na UE.
- Odrzucane: gastronomia, beauty, fitness, usługi czysto lokalne bez potencjału online, biznesy oparte na dzierżawionym terenie, oferty, gdzie główną wartością jest nieruchomość.
- Lokalizacja: cała Polska, z bonusem punktowym za dolnośląskie (mieszkam we Wrocławiu).

## Kim jestem (do oceny dopasowania)
Administrator IT: strony, e-commerce, SEO, automatyzacje, AI. Szukam firmy rentownej, ale zaniedbanej technologicznie (przestarzała strona, brak sklepu lub słabe SEO, ręczne procesy), którą zmodernizuję, zautomatyzuję i rozszerzę na rynki UE. Najlepiej w niszy, gdzie klienci szukają produktów po numerach katalogowych.

## Zasady crawlowania (obowiązkowe)
1. Najpierw sprawdź robots.txt i regulamin serwisu. Jeśli zabraniają automatycznego pobierania, zatrzymaj się i powiedz mi o tym.
2. Maksymalnie 1 zapytanie na 2–3 sekundy, nagłówek User-Agent z opisem celu, ponawianie z odstępem przy błędach.
3. Pobieraj tylko publicznie dostępne strony. Nie loguj się, nie omijaj zabezpieczeń i nie zbieraj danych kontaktowych ani osobowych sprzedających.
4. Zapisuj pobrane strony w lokalnym cache, żeby przy kolejnych uruchomieniach nie pobierać ich ponownie.

## Krok 1: rozpoznanie
- Przeanalizuj strukturę listy ofert (/firmy-na-sprzedaz), paginację (parametr strona=) oraz filtry branży (b=) i województwa (w=).
- Pobierz jedną stronę listy i jedną stronę oferty, pokaż mi, jakie pola da się wyciągnąć, i dopiero potem uruchom pełne pobieranie.

## Krok 2: pobranie danych
Dla każdej oferty zapisz do SQLite:
tytuł, URL, numer oferty, data aktualizacji, cena, przychody, dochody, rok założenia, liczba pracowników, lokalizacja, województwo, branże, charakter działalności, zakres sprzedaży (całość / udziały / ZCP), adres strony firmy (jeśli podany), pełny opis, sekcje „nieruchomości i urządzenia”, „wsparcie posprzedażowe” i „powód sprzedaży”.

## Krok 3: wstępny filtr
Odrzuć oferty z wykluczonych branż i z ceną powyżej limitu. Pokaż mi, ile ofert zostało i ile odpadło z jakiego powodu.

## Krok 4: ocena (scoring 0–100)
Policz i opisz dla każdej oferty:
- Wycena: cena ÷ dochód (im niżej, tym lepiej; ostrożnie przy wartościach poniżej 1, bo mogą oznaczać błędne dane) oraz marża: dochód ÷ przychód.
- Kompletność danych: czy podano przychody, dochody i rok założenia.
- Dopasowanie do profilu: handel/B2B/e-commerce, potencjał SEO i sprzedaży w UE, nisza z numerami katalogowymi.
- Potencjał modernizacji: wzmianki o braku sklepu, starej stronie, sprzedaży telefonicznej lub mailowej, długim stażu firmy.
- Stabilność: wiek firmy, baza stałych klientów, wsparcie przy przekazaniu.
- Czerwone flagi (odejmuj punkty i wypisz je): dochód „szacunkowy” lub „właściciela”, firma oparta na pracy właściciela, teren lub lokal niewchodzący w skład sprzedaży, zależność od jednego klienta lub kanału, brak danych finansowych, sezonowość, sprzedaż udziałów spółki (przejęcie zobowiązań), podejrzanie niska cena.
Wagi zapisz w configu, żebym mógł je zmieniać. Do oceny opisów możesz użyć słów kluczowych, a dla 50 najlepszych ofert dodatkowo krótkiej analizy tekstu przez LLM, jeśli mam dostępny klucz API (zapytaj mnie o to).

## Krok 5: wyniki
1. Plik oferty.xlsx (lub CSV) ze wszystkimi ofertami po filtrze, posortowanymi według wyniku, z kolumnami: wynik, tytuł, cena, przychody, dochody, cena/dochód, marża, lokalizacja, branża, czerwone flagi, URL.
2. Raport raport.md po polsku: TOP 20 ofert z uzasadnieniem, głównymi ryzykami i listą pytań do sprzedającego dla każdej z nich.
3. Krótkie podsumowanie: typowe wyceny w interesujących mnie branżach (mediana ceny/dochodu) i ile ofert w ogóle spełnia kryteria.

## Krok 6: ponowne uruchamianie
Przygotuj skrypt, który przy kolejnym uruchomieniu pobierze tylko nowe lub zaktualizowane oferty i pokaże, co się zmieniło od ostatniego razu (nowe oferty, zmiany cen, oferty usunięte).

Pisz czytelny kod z komentarzami, dodaj README z instrukcją uruchomienia. Zanim zaczniesz pobierać cały serwis, potwierdź ze mną plan.
