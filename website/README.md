# Strona książki C

Statyczny landing page zbudowany w HTML, CSS i JavaScript — bez frameworków, procesu budowania i zależności npm.

## Podgląd lokalny

Otwórz `index.html` w przeglądarce. Strona korzysta z istniejących materiałów w katalogu głównym repozytorium:

- `../cover.png` — okładka;
- `../Schemat kompilacji programu w C.png` — schemat kompilacji;
- `../c-embedded.pdf` — książka do pobrania.

## Publikacja przez GitHub Actions

Workflow powinien udostępnić HTML, CSS i JavaScript z tego katalogu oraz uwzględnić trzy pliki z katalogu głównego. Odnośniki do nich używają ścieżek `../`, dlatego publikowany artefakt musi zachować ten układ albo workflow powinien odpowiednio zmienić ścieżki przy spłaszczaniu strony do katalogu głównego artefaktu. Nie publikuj wyłącznie zawartości `website/` bez materiałów, do których strona prowadzi. Sam PDF pozostaje w głównym katalogu repozytorium — nie utrzymujemy drugiej kopii źródłowej.
