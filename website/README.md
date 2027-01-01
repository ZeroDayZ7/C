# Strona książki C

Statyczny landing page zbudowany w HTML, CSS i JavaScript — bez frameworków i zależności npm.

## Podgląd lokalny

Otwórz `index.html` w przeglądarce. Strona korzysta z istniejących materiałów w katalogu głównym repozytorium:

- `../assets/images/cover/cover.png` — okładka;
- `../Schemat kompilacji programu w C.png` — schemat kompilacji;
- `../c-embedded.pdf` — książka do pobrania.

## Publikacja przez GitHub Actions

Workflow z `.github/workflows/deploy-pages.yml` publikuje stronę po pushu na główną gałąź `master`. Przygotowuje artefakt z zawartości `website/`, dokłada do niego okładkę, schemat i PDF z katalogu głównego oraz dostosowuje ścieżki do publikacji. Oryginalny PDF pozostaje w katalogu głównym repozytorium — nie utrzymujemy drugiej kopii źródłowej.

W ustawieniach repozytorium wybierz **Settings → Pages → Build and deployment → Source: GitHub Actions**. Workflow używa środowiska `github-pages`, oficjalnych akcji przypiętych do pełnych SHA i ograniczonych uprawnień.
