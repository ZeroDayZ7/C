![Okładka książki](./cover.png)

<div class="page"></div>

# Kolejność realizacji materiałów

| Etap | Zakres          | Cel                                                            |
| ---- | --------------- | -------------------------------------------------------------- |
| 1    | Rozdziały 1–10  | Solidne opanowanie języka C                                    |
| 2    | Rozdziały 11–15 | Kompilacja, linker, zaawansowane C, biblioteka, testy          |
| 3    | Rozdziały 16–19 | Reprezentacja danych, elektronika, CPU i dokumentacja          |
| 4    | Rozdziały 20–29 | Bare-metal i podstawowe peryferia MCU                          |
| 5    | Rozdziały 30–34 | Komunikacja sprzętowa                                          |
| 6    | Rozdziały 35–39 | Architektura firmware, niezawodność, pamięć trwała, bootloader |
| 7    | Rozdziały 40–42 | RTOS i FreeRTOS                                                |
| 8    | Rozdziały 43–45 | Konkretne architektury i platformy                             |
| 9    | Rozdziały 46–50 | Sieci, IoT, bezpieczeństwo i jakość                            |
| 10   | Rozdziały 51–56 | Optymalizacja, narzędzia, workflow i CI/CD                     |
| 11   | Rozdziały 57–59 | Projekty praktyczne i laboratoria                              |
| 12   | Rozdziały 60–69 | Specjalizacje, słownik i materiały referencyjne                |

## Zasady przygotowywania kolejnych lekcji

Każdy przyszły plik powinien – odpowiednio do tematu – zawierać:

1. **Cel lekcji** – czego nauczysz się po jej ukończeniu.
2. **Wyjaśnienie pojęć** – od intuicji do precyzyjnej definicji.
3. **Składnię i reguły języka** – jeśli temat dotyczy C.
4. **Przykłady kodu** – kompletne, czytelne i możliwe do skompilowania, o ile nie są zależne od sprzętu.
5. **Wyjaśnienie kodu** – co robi każda istotna instrukcja i dlaczego.
6. **Perspektywę embedded** – gdzie i po co wykorzystuje się dane zagadnienie w firmware.
7. **Pułapki i błędy** – szczególnie UB, błędy pamięci, wyścigi i problemy sprzętowe.
8. **Zależności platformowe** – wyraźne wskazanie, co jest standardem C, a co zależy od MCU, kompilatora lub SDK.
9. **Ćwiczenia** – od prostych do trudniejszych.
10. **Podsumowanie** – najważniejsze reguły i pojęcia.
11. **Pytania kontrolne** – sprawdzenie zrozumienia.
12. **Mini-projekt** – jeśli temat nadaje się do praktycznego zastosowania.

## Ważne rozróżnienia, które mają być zachowane w całym kursie

- **C standard** – co gwarantuje język.
- **Compiler/toolchain** – co zapewnia konkretny kompilator i linker.
- **Architecture** – co wynika z CPU i ABI.
- **MCU vendor** – co wynika z konkretnego mikrokontrolera.
- **SDK/HAL/RTOS** – co zapewnia biblioteka lub system.
- **Board** – co wynika ze schematu i połączeń konkretnej płytki.

Nie należy przedstawiać przykładu dla jednego mikrokontrolera jako uniwersalnej reguły dla całego embedded.

---

## Docelowy rezultat nauki

Po przejściu głównej ścieżki powinieneś umieć:

- pisać poprawny, czytelny i bezpieczny kod C;
- rozumieć wskaźniki, pamięć, stos, stertę i reprezentację danych;
- analizować kompilację, pliki obiektowe, symbole i linker script;
- czytać datasheet i reference manual;
- konfigurować rejestry i peryferia mikrokontrolera;
- tworzyć sterowniki GPIO, timerów, ADC, DMA i interfejsów komunikacyjnych;
- projektować firmware bez RTOS i z RTOS;
- diagnozować błędy sprzętowe i programowe;
- testować, profilować i optymalizować firmware;
- budować kompletne urządzenia z aktualizacją, diagnostyką i zabezpieczeniami.

# CZĘŚĆ I – Fundamenty języka C

## 1. Środowisko programistyczne i pierwszy program

### 1.1. Czym jest język C?

- Historia i przeznaczenie języka C.
- C jako język kompilowany.
- C a C++ – najważniejsze różnice.
- C a języki wysokiego poziomu.
- Typowe zastosowania C: systemy operacyjne, firmware, sterowniki, biblioteki, narzędzia.
- Zalety i ograniczenia języka C.
- Co oznacza przenośność kodu C?

### 1.2. Narzędzia

- Kompilator GCC.
- Clang/LLVM.
- Kompilatory producentów mikrokontrolerów.
- Edytor i IDE.
- Terminal i podstawowe polecenia.
- Instalacja toolchaina.
- Zmienne środowiskowe i `PATH`.
- Debug build i release build.

### 1.3. Pierwszy program

- Struktura programu C.
- Funkcja `main`.
- `#include`.
- `printf` i `puts`.
- Zwracanie kodu zakończenia.
- Kompilacja i uruchamianie programu.
- Komunikaty ostrzeżeń i błędów.
- Komentarze jedno- i wieloliniowe.

### 1.4. Standardy języka

- C90/C95.
- C99.
- C11.
- C17.
- C23 – najważniejsze zmiany.
- Jak wybrać standard kompilacji?
- Różnice między standardem a rozszerzeniami kompilatora.
- Dokumentacja standardu i dokumentacja kompilatora.

## 2. Typy danych i reprezentacja wartości

### 2.1. Podstawowe typy danych

- `char`, `signed char`, `unsigned char`.
- `short`, `int`, `long`, `long long`.
- `float`, `double`, `long double`.
- `_Bool` i `bool` z `<stdbool.h>`.
- `void`.
- Typy arytmetyczne i typy skalarne.

### 2.2. Modyfikatory typów

- `signed`.
- `unsigned`.
- `short`.
- `long`.
- Zakresy typów.
- Minimalne gwarancje standardu.
- Różnice między platformami.
- Typy zależne od implementacji.

### 2.3. Typy o jawnej szerokości

- `<stdint.h>`.
- `int8_t`, `uint8_t`.
- `int16_t`, `uint16_t`.
- `int32_t`, `uint32_t`.
- `int64_t`, `uint64_t`.
- Typy `least` i `fast`.
- `intptr_t` i `uintptr_t`.
- `intmax_t` i `uintmax_t`.
- Kiedy typ o konkretnej szerokości jest wymagany?
- Typy do rejestrów i protokołów.

### 2.4. Rozmiary i wyrównanie

- Operator `sizeof`.
- `sizeof` typu i obiektu.
- `CHAR_BIT`.
- `<limits.h>`.
- `<float.h>`.
- Wyrównanie obiektów.
- `_Alignof` / `alignof`.
- Padding.
- Różnice ABI.
- Dlaczego `int` nie zawsze ma 32 bity?

### 2.5. Przepełnienie i konwersje `[ISTNIEJE]`

- Przepełnienie typów unsigned.
- Przepełnienie signed i undefined behavior.
- Konwersje niejawne.
- Konwersje jawne – rzutowanie.
- Utrata danych przy konwersji.
- Konwersje signed/unsigned.
- Promocje całkowite.
- Konwersje arytmetyczne.
- Stałe liczbowe i ich sufiksy.
- Bezpieczne porównywanie różnych typów.
- Pułapki związane z `size_t`.

### 2.6. Liczby zmiennoprzecinkowe

- Reprezentacja IEEE 754.
- Mantysa, wykładnik i znak.
- Precyzja `float` i `double`.
- Błędy zaokrągleń.
- Porównywanie liczb zmiennoprzecinkowych.
- `NaN` i nieskończoność.
- `isnan`, `isfinite`.
- Koszt obliczeń zmiennoprzecinkowych na MCU.
- Fixed-point vs floating-point.

## 3. Zmienne, stałe, zakres i czas życia

### 3.1. Deklaracja i inicjalizacja `[ISTNIEJE]`

- Deklaracja obiektu.
- Definicja obiektu.
- Inicjalizacja.
- Przypisanie.
- Inicjalizacja zerowa.
- Inicjalizacja częściowa.
- Nieokreślona wartość zmiennej lokalnej.
- Inicjalizacja agregatów.
- Designated initializers.

### 3.2. Zakres identyfikatorów `[ISTNIEJE]`

- Zakres blokowy.
- Zakres plikowy.
- Zakres prototypu funkcji.
- Zakres funkcji.
- Zagnieżdżone bloki.
- Przesłanianie nazw.
- Dobre nazewnictwo i unikanie konfliktów.

### 3.3. Czas życia i storage duration `[ISTNIEJE]`

- Automatic storage duration.
- Static storage duration.
- Allocated storage duration.
- Obiekty globalne.
- Obiekty lokalne.
- Lokalne `static`.
- Czas życia a zakres.
- Kiedy obiekt przestaje istnieć?
- Wiszące wskaźniki.

### 3.4. Linkage i widoczność

- External linkage.
- Internal linkage.
- No linkage.
- `static` na poziomie pliku.
- `extern`.
- Deklaracje i definicje.
- Widoczność symboli.
- Zasada jednej definicji obiektu w programie.

### 3.5. Kwalifikatory i specyfikatory

- `const`.
- `volatile`.
- `restrict`.
- `_Atomic`.
- `static` w różnych kontekstach.
- `register` – znaczenie historyczne i współczesne.
- `_Thread_local`.
- Kombinowanie kwalifikatorów.
- Deklaracje złożone.

## 4. Operatory i wyrażenia

### 4.1. Operatory arytmetyczne

- `+`, `-`, `*`, `/`, `%`.
- Dzielenie całkowite.
- Reszta z dzielenia.
- Priorytet operatorów.
- Nawiasy i czytelność.
- Dzielenie przez zero.

### 4.2. Operatory porównania i logiczne

- `==`, `!=`.
- `<`, `>`, `<=`, `>=`.
- `&&`, `||`, `!`.
- Short-circuit evaluation.
- Różnica między `&` a `&&`.
- Różnica między `|` a `||`.
- Typowe błędy w warunkach.

### 4.3. Operatory przypisania i inkrementacji

- `=`.
- `+=`, `-=`, `*=`, `/=`, `%=`.
- `++`, `--`.
- Preinkrementacja i postinkrementacja.
- Sekwencjonowanie efektów ubocznych.
- Niebezpieczne wyrażenia z wielokrotną modyfikacją.

### 4.4. Operator warunkowy i pozostałe

- Operator `?:`.
- Operator przecinka.
- Operator `sizeof`.
- Operator `_Alignof`.
- Operator adresu `&`.
- Operator dereferencji `*`.
- Operator dostępu `.` i `->`.
- Rzutowanie.
- Priorytet i łączność operatorów.

### 4.5. Operacje bitowe `[ISTNIEJE]`

- System binarny.
- AND, OR, XOR, NOT.
- Przesunięcia `<<` i `>>`.
- Maski bitowe.
- SET, CLEAR, TOGGLE, CHECK.
- Maskowanie pól bitowych.
- Wyciąganie wartości z pola bitowego.
- Modyfikacja wybranych bitów.
- Typy unsigned w operacjach bitowych.
- Pułapki promocji całkowitych.
- Bezpieczne tworzenie masek.
- Makra i funkcje do operacji bitowych.

## 5. Sterowanie przepływem programu

### 5.1. Instrukcje warunkowe

- `if`.
- `if/else`.
- `else if`.
- Zagnieżdżone warunki.
- `switch`.
- `case`, `default`.
- `break`.
- Fall-through.
- `enum` w `switch`.
- Walidacja danych wejściowych.

### 5.2. Pętle

- `while`.
- `do/while`.
- `for`.
- Pętle zagnieżdżone.
- `break` i `continue`.
- Pętle nieskończone.
- Warunki zakończenia.
- Off-by-one errors.
- Pętle o przewidywalnym czasie wykonania.

### 5.3. Sterowanie w firmware

- Główna pętla `while(1)`.
- Superloop.
- Polling.
- Harmonogramowanie zadań bez RTOS.
- Maszyna stanów.
- Flagi zdarzeń.
- Unikanie blokujących opóźnień.
- Reakcja na timeout.

## 6. Funkcje

### 6.1. Podstawy funkcji

- Deklaracja funkcji.
- Prototyp.
- Definicja.
- Wywołanie.
- Parametry i argumenty.
- Typ zwracany.
- `void` jako lista parametrów.
- `return`.
- Funkcje bez wartości zwracanej.

### 6.2. Przekazywanie argumentów

- Przekazywanie przez wartość.
- Kopiowanie argumentów.
- Przekazywanie wskaźników.
- Modyfikowanie obiektu wywołującego.
- Parametry wejściowe, wyjściowe i wejścia/wyjścia.
- Wskaźniki do `const`.
- Walidacja wskaźników.

### 6.3. Zaawansowane funkcje

- Rekurencja.
- Funkcje zwracające wskaźnik.
- Wskaźniki do funkcji.
- Tablice wskaźników do funkcji.
- Callbacki.
- Funkcje wariadyczne.
- `inline` i `static inline`.
- Funkcje czyste jako koncepcja optymalizacji.
- Konwencje wywołań i ABI.

### 6.4. Projektowanie interfejsów funkcji

- Małe funkcje o jednej odpowiedzialności.
- Kontrakty funkcji.
- Precondition i postcondition.
- Kody błędów.
- Typy wyników.
- Unikanie ukrytych efektów ubocznych.
- Dokumentowanie parametrów.
- Projektowanie API modułu.

## 7. Tablice, tekst i bufory

### 7.1. Tablice `[ISTNIEJE]`

- Deklaracja tablic.
- Inicjalizacja.
- Indeksowanie.
- Indeksy od zera.
- Tablice o stałym rozmiarze.
- Tablice o rozmiarze wyznaczanym przy deklaracji.
- Tablice wielowymiarowe.
- Tablice jako argumenty funkcji.
- Przekazywanie długości tablicy.
- `sizeof` tablicy.
- Tablica a wskaźnik.

### 7.2. Tablice znaków i tekst `[ISTNIEJE]`

- Typ `char`.
- Łańcuchy zakończone `'\0'`.
- Literały tekstowe.
- Tablice znaków.
- Pojemność i długość.
- `strlen`.
- `strcmp`.
- `strcpy` i ryzyka.
- `strncpy` i jej ograniczenia.
- `snprintf`.
- Kodowanie ASCII.
- UTF-8 i bajty.
- Tekst a surowe dane binarne.

### 7.3. Bufory `[ISTNIEJE]`

- Bufor wejściowy i wyjściowy.
- Bufory stałej wielkości.
- Pojemność a aktualna długość.
- Przepełnienie bufora.
- Walidacja długości.
- `memcpy`.
- `memmove`.
- `memset`.
- `memcmp`.
- Bufory pakietów.
- Bufory UART/SPI/I²C.
- Bufor kołowy.
- Double buffering.
- Ping-pong buffers.

### 7.4. Bezpieczna obsługa danych

- Kontrola granic.
- Walidacja indeksów.
- Walidacja długości.
- Terminator null.
- Błędy odczytu poza buforem.
- Błędy zapisu poza buforem.
- Integer overflow w obliczaniu rozmiaru.
- Bezpieczne kopiowanie struktur.
- Parsowanie danych z urządzeń.

## 8. Wskaźniki i pamięć

### 8.1. Wskaźniki – fundamenty `[ISTNIEJE]`

- Adres obiektu.
- Operator `&`.
- Deklaracja wskaźnika.
- Dereferencja `*`.
- `NULL`.
- Wskaźnik niezainicjalizowany.
- Wskaźnik wiszący.
- Wskaźnik do obiektu.
- Wskaźnik do `const`.
- Wskaźnik stały.
- Wskaźnik do stałego obiektu.

### 8.2. Arytmetyka wskaźników `[ISTNIEJE]`

- Zależność przesunięcia od typu.
- Wskaźniki i tablice.
- Różnica wskaźników.
- Porównywanie wskaźników.
- Granice tablicy.
- Wskaźnik jeden za końcem.
- Niedozwolona dereferencja.
- Wskaźniki do różnych typów.
- `uintptr_t` i adresy.

### 8.3. Wskaźniki zaawansowane `[ISTNIEJE]`

- Wskaźnik do wskaźnika.
- `void *`.
- Wskaźnik do struktury.
- Wskaźnik do tablicy.
- Wskaźnik do funkcji.
- Tablica wskaźników.
- Wskaźnik do tablicy.
- Kwalifikatory wskaźników.
- Wskaźniki generyczne.
- Callbacki z `void *context`.

### 8.4. Pamięć dynamiczna `[ISTNIEJE]`

- `malloc`.
- `calloc`.
- `realloc`.
- `free`.
- Sprawdzanie `NULL`.
- Wycieki pamięci.
- Double free.
- Use-after-free.
- Fragmentacja sterty.
- Błędne rozmiary alokacji.
- Własność pamięci.
- Wzorce zarządzania pamięcią.
- Dlaczego dynamiczna alokacja jest ograniczana w embedded?

### 8.5. Model pamięci programu `[ISTNIEJE]`

- Flash / pamięć programu.
- RAM.
- `.text`.
- `.rodata`.
- `.data`.
- `.bss`.
- Heap.
- Stack.
- Sekcje niestandardowe.
- Obiekty globalne i statyczne.
- Obiekty automatyczne.
- Dane stałe.
- Mapa pamięci procesu i MCU.

### 8.6. Stos i sterta

- Jak działa stos.
- Ramka stosu.
- Prolog i epilog funkcji.
- Zmienne lokalne.
- Parametry funkcji.
- Przepełnienie stosu.
- Głęboka rekurencja.
- Wielkość stosu w MCU.
- Heap i allocator.
- Fragmentacja.
- Statyczne pule pamięci.
- Stack watermark.

## 9. Struktury, enum, typedef i union

### 9.1. Struktury `[ISTNIEJE]`

- Definicja `struct`.
- Tworzenie obiektów.
- Inicjalizacja pozycyjna.
- Designated initializers.
- Dostęp przez `.`.
- Dostęp przez `->`.
- Zagnieżdżone struktury.
- Tablice struktur.
- Wskaźniki do struktur.
- Przekazywanie struktur do funkcji.
- Struktury jako interfejs danych.
- `const struct *`.

### 9.2. Układ struktury `[ISTNIEJE]`

- `sizeof(struct)`.
- Padding.
- Alignment.
- Kolejność pól.
- ABI.
- Struktury a formaty binarne.
- Struktury a rejestry.
- Dlaczego nie serializować struktury przez ślepe kopiowanie?
- `offsetof`.
- `_Static_assert`.
- Kontrola layoutu.

### 9.3. Typy wyliczeniowe `[ISTNIEJE]`

- `enum`.
- Wartości automatyczne.
- Wartości jawne.
- Stany urządzenia.
- Kody błędów.
- Maszyny stanów.
- Reprezentacja i rozmiar.
- Ograniczenia enum w protokołach.
- Walidacja wartości pochodzącej z zewnątrz.

### 9.4. `typedef` `[ISTNIEJE]`

- Alias typu.
- `typedef struct`.
- Aliasy wskaźników.
- Aliasy typów platformowych.
- Czytelność i ukrywanie informacji.
- Kiedy `typedef` pomaga, a kiedy przeszkadza?
- Typy z `<stdint.h>`.

### 9.5. Unie `[ISTNIEJE]`

- `union`.
- Wspólny obszar pamięci.
- Rozmiar unii.
- Aktywny człon.
- Interpretowanie reprezentacji.
- Ograniczenia aliasingu.
- Unia z tagiem/enum.
- Tagged union.
- `memcpy` do kopiowania reprezentacji.
- Endianness.

### 9.6. Pola bitowe

- Bit-fields.
- Deklaracja pól bitowych.
- Oszczędzanie miejsca.
- Zależność layoutu od implementacji.
- Kolejność bitów.
- Pola bitowe a rejestry sprzętowe.
- Dlaczego maski bitowe bywają bezpieczniejsze?
- Kiedy używać pól bitowych?

## 10. Preprocesor, nagłówki i moduły

### 10.1. Preprocesor `[ISTNIEJE]`

- Etapy przetwarzania.
- `#include`.
- `#define`.
- `#undef`.
- `#if`.
- `#ifdef`.
- `#ifndef`.
- `#elif`.
- `#else`.
- `#endif`.
- `defined`.
- Predefined macros.
- Makra zależne od kompilatora.

### 10.2. Makra `[ISTNIEJE]`

- Makra obiektowe.
- Makra funkcyjne.
- Nawiasowanie argumentów.
- Wielokrotna ewaluacja.
- Operator `#`.
- Operator `##`.
- Variadic macros.
- Makra wieloliniowe.
- Makra debug.
- Makra do rejestrów.
- Dlaczego funkcja `static inline` bywa lepsza?

### 10.3. Pliki `.h` i `.c` `[ISTNIEJE]`

- Rola nagłówka.
- Rola pliku źródłowego.
- Include guards.
- `#pragma once` i jego status.
- Deklaracje funkcji.
- Definicje funkcji.
- Deklaracje typów.
- Zależności nagłówków.
- Minimalizowanie include.
- Samowystarczalne nagłówki.

### 10.4. Linkage i symbole `[ISTNIEJE]`

- `extern`.
- `static`.
- Internal linkage.
- External linkage.
- Symbol globalny.
- Symbol lokalny.
- Wielokrotna definicja.
- Undefined reference.
- Name collision.
- Ukrywanie implementacji modułu.

### 10.5. Organizacja modułów

- Moduł i jego API.
- Prywatne funkcje modułu.
- Prywatny stan modułu.
- Interfejs i implementacja.
- Zależności między modułami.
- Warstwy abstrakcji sprzętu.
- Moduły sterowników.
- Moduły usług.
- Moduły aplikacyjne.
- Unikanie cyklicznych zależności.

---

# CZĘŚĆ II – C na poziomie zaawansowanym

## 11. Kompilacja, asembler i linker

### 11.1. Pełny proces budowania `[ROZWINĄĆ]`

- Preprocessing.
- Kompilacja do kodu pośredniego.
- Generowanie asemblera.
- Asemblacja.
- Pliki obiektowe.
- Linkowanie.
- Biblioteki statyczne.
- Biblioteki współdzielone.
- Plik wykonywalny.
- Debug symbols.

### 11.2. GCC i Clang

- `-std`.
- `-Wall`, `-Wextra`, `-Wpedantic`.
- `-Werror`.
- `-O0`, `-O1`, `-O2`, `-O3`, `-Os`, `-Og`.
- `-g`.
- `-c`.
- `-I`, `-D`.
- `-L`, `-l`.
- `-S`, `-E`.
- `-fno-common`.
- `-ffunction-sections`, `-fdata-sections`.
- `--gc-sections`.
- `-flto`.
- `-march`, `-mcpu`, `-mthumb`.
- Odczytywanie pełnej komendy kompilatora.

### 11.3. Asembler – podstawy

- C a asembler.
- Rejestry CPU.
- Instrukcje load/store.
- Operacje arytmetyczne.
- Skoki i warunki.
- Wywołanie funkcji.
- Powrót z funkcji.
- Stos w asemblerze.
- Odczyt prostego disassembly.
- Jak kompilator tłumaczy C na instrukcje?

### 11.4. Linker

- Rola linkera.
- Symbole.
- Relokacje.
- Sekcje.
- Biblioteki.
- Rozwiązywanie referencji.
- Plik mapy linkera.
- Skrypt linkera.
- Linker script.
- Sekcje niestandardowe.
- `ENTRY`.
- `KEEP`.
- `NOLOAD`.
- `PROVIDE`.
- Diagnostyka błędów linkera.

### 11.5. Narzędzia binarne

- `nm`.
- `objdump`.
- `readelf`.
- `size`.
- `strings`.
- `ar`.
- `objcopy`.
- `hexdump`.
- Analiza ELF.
- Symbol table.
- Sekcje i segmenty.
- Analiza rozmiaru firmware.

## 12. Zaawansowane reguły języka C

### 12.1. Undefined, unspecified i implementation-defined behavior

- Undefined behavior (UB).
- Unspecified behavior.
- Implementation-defined behavior.
- Dlaczego UB jest groźne?
- Przykłady UB.
- Signed overflow.
- Out-of-bounds.
- Use-after-free.
- Nieprawidłowe przesunięcia.
- Strict aliasing.
- Unsequenced modifications.

### 12.2. Model obiektów i typowanie

- Obiekt w rozumieniu C.
- Reprezentacja obiektu.
- Effective type.
- Strict aliasing.
- Compatible types.
- Qualifiers.
- Object representation.
- Trap representations – zależnie od typu i implementacji.
- `unsigned char` i dostęp do reprezentacji bajtowej.
- `memcpy` a aliasing.

### 12.3. Precyzyjne operacje na pamięci

- `memcpy` vs `memmove`.
- `memset` i zerowanie obiektów.
- Czy `memset(..., 0, ...)` zawsze tworzy poprawny obiekt?
- Kopiowanie struktur.
- Padding i dane niezainicjalizowane.
- Porównywanie struktur przez `memcmp`.
- Bezpieczne parsowanie bajtów.
- Wyrównanie adresów.
- Nieprawidłowe rzutowania wskaźników.

### 12.4. Zaawansowane deklaracje

- Czytanie złożonych deklaracji.
- Wskaźnik do funkcji.
- Wskaźnik do tablicy.
- Tablica wskaźników.
- Kwalifikatory w deklaracjach.
- `typedef` i złożone typy.
- Deklaratory funkcji.
- `restrict`.
- `inline`.
- `_Noreturn` / `noreturn`.

### 12.5. Atomiki i model pamięci C11

- `_Atomic`.
- `<stdatomic.h>`.
- `atomic_load`.
- `atomic_store`.
- `atomic_fetch_add`.
- Compare-and-exchange.
- Memory order.
- `memory_order_relaxed`.
- Acquire/release.
- Sequential consistency.
- Lock-free operations.
- Atomiki a ISR – ograniczenia platformy.
- Różnica między atomowością a `volatile`.

## 13. Biblioteka standardowa C

### 13.1. Wejście i wyjście

- `<stdio.h>`.
- `printf`.
- `scanf` i ryzyka.
- `puts`, `getchar`, `putchar`.
- `snprintf`.
- Strumienie.
- Pliki.
- `fopen`, `fclose`.
- `fread`, `fwrite`.
- `fseek`, `ftell`.
- `perror`.
- Dlaczego część funkcji stdio nie jest używana w małym firmware?

### 13.2. Pamięć i alokacja

- `<stdlib.h>`.
- `malloc`, `calloc`, `realloc`, `free`.
- `qsort`.
- `bsearch`.
- `abort`.
- `exit`.
- `atexit`.
- Konwersje tekstu na liczby.
- `strtol`, `strtoul`, `strtod`.

### 13.3. Tekst i znaki

- `<string.h>`.
- `<ctype.h>`.
- `<wchar.h>` – przegląd.
- Funkcje `str*`.
- Funkcje `mem*`.
- Walidacja wejścia.
- Bezpieczne parsowanie.
- Kodowanie znaków.

### 13.4. Matematyka i czas

- `<math.h>`.
- `<time.h>`.
- Funkcje matematyczne.
- Zaokrąglanie.
- Funkcje trygonometryczne.
- Pomiar czasu.
- Czas kalendarzowy a czas monotoniczny.
- Ograniczenia biblioteki na MCU.

### 13.5. Nagłówki języka

- `<assert.h>`.
- `<errno.h>`.
- `<limits.h>`.
- `<float.h>`.
- `<stddef.h>`.
- `<stdint.h>`.
- `<inttypes.h>`.
- `<stdbool.h>`.
- `<stdarg.h>`.
- `<stdatomic.h>`.
- `<stdalign.h>`.
- `<setjmp.h>` – zastosowania i ryzyka.
- `<signal.h>` – przegląd i ograniczenia.

## 14. Algorytmy i struktury danych w C

### 14.1. Podstawowe algorytmy

- Wyszukiwanie liniowe.
- Wyszukiwanie binarne.
- Sortowanie bąbelkowe.
- Selection sort.
- Insertion sort.
- Quicksort.
- Mergesort.
- Złożoność czasowa.
- Złożoność pamięciowa.
- Big O.

### 14.2. Struktury danych

- Tablica statyczna.
- Tablica dynamiczna.
- Lista jednokierunkowa.
- Lista dwukierunkowa.
- Stos.
- Kolejka.
- Kolejka cykliczna.
- Ring buffer.
- Hash table.
- Drzewo.
- Graf.
- Heap jako struktura danych.
- Pule obiektów.

### 14.3. Struktury danych dla embedded

- Bufor kołowy UART.
- Kolejka zdarzeń.
- Tablica próbek ADC.
- Bufor DMA.
- Kolejka komunikatów.
- Statyczna pula struktur.
- Kolejka bez blokad – podstawy.
- Deterministyczne struktury danych.
- Ograniczanie dynamicznej alokacji.

## 15. Diagnostyka, debugowanie i testowanie C

### 15.1. Debugowanie

- Debugger.
- Breakpoint.
- Watchpoint.
- Step into / over / out.
- Call stack.
- Watch variables.
- Rejestry CPU.
- Pamięć pod adresem.
- Disassembly.
- Debugowanie optymalizowanego kodu.

### 15.2. GDB

- Uruchamianie GDB.
- Breakpointy.
- Warunki breakpointów.
- `print`.
- `display`.
- `x` – badanie pamięci.
- `info registers`.
- `backtrace`.
- `disassemble`.
- Core dump.
- Debugowanie plików ELF.

### 15.3. Sanitizery i analiza

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- MemorySanitizer – dostępność i ograniczenia.
- ThreadSanitizer.
- Static analysis.
- GCC analyzer.
- Clang Static Analyzer.
- Valgrind – środowiska wspierane.
- Fuzz testing.
- Code coverage.

### 15.4. Testy

- Test jednostkowy.
- Test integracyjny.
- Test systemowy.
- Test regresyjny.
- Test graniczny.
- Test błędnych danych.
- Mock i fake.
- Testowanie modułów bez sprzętu.
- Host-based testing.
- Testowanie kodu zależnego od hardware.
- Testy deterministyczne.

---

# CZĘŚĆ III – Architektura komputera i elektronika dla programisty

## 16. Systemy liczbowe i cyfrowa reprezentacja danych

### 16.1. Systemy liczbowe

- Dziesiętny.
- Binarny.
- Szesnastkowy.
- Ósemkowy.
- Konwersje między systemami.
- Zapis wartości w hex.
- Grupowanie bitów i bajtów.

### 16.2. Reprezentacja liczb całkowitych

- Unsigned binary.
- Znak i moduł.
- Uzupełnienie do dwóch.
- Zakres reprezentacji.
- Negacja bitowa.
- Przepełnienie.
- Rozszerzanie znaku.
- Obcinanie bitów.

### 16.3. Bajty i kolejność danych

- Bit, nibble, bajt, słowo.
- Endianness.
- Little-endian.
- Big-endian.
- Serializacja.
- Deserializacja.
- Wyrównanie danych.
- Format pakietu.
- Protokół binarny.

### 16.4. Kody i formaty

- ASCII.
- UTF-8.
- BCD.
- Gray code.
- Parzystość.
- CRC.
- Checksum.
- Kodowanie danych pomiarowych.

## 17. Podstawy elektroniki

### 17.1. Wielkości elektryczne

- Napięcie.
- Prąd.
- Rezystancja.
- Moc.
- Prawo Ohma.
- Prawo Kirchhoffa.
- Obwód otwarty i zwarcie.
- Masa/GND.
- Zasilanie i pobór prądu.

### 17.2. Elementy elektroniczne

- Rezystor.
- Kondensator.
- Cewka.
- Dioda.
- LED.
- Tranzystor BJT.
- MOSFET.
- Stabilizator napięcia.
- Przetwornica.
- Kwarc i rezonator.
- Przycisk i przełącznik.

### 17.3. Sygnały

- Sygnał analogowy.
- Sygnał cyfrowy.
- Stan logiczny HIGH/LOW.
- Progi logiczne.
- Pull-up.
- Pull-down.
- Open-drain.
- Open-collector.
- Debouncing.
- Zakłócenia i szum.
- Ochrona wejść.

### 17.4. Pomiary

- Multimetr.
- Oscyloskop.
- Analizator logiczny.
- Generator sygnału.
- Pomiar napięcia.
- Pomiar prądu.
- Pomiar częstotliwości.
- Interpretacja przebiegów.
- Bezpieczne pomiary.

## 18. Architektura procesora i mikrokontrolera

### 18.1. Komputer od środka

- CPU.
- ALU.
- Jednostka sterująca.
- Rejestry.
- Magistrale.
- Pamięć.
- Wejście/wyjście.
- Cykl pobrania i wykonania instrukcji.
- Przerwania sprzętowe.

### 18.2. Architektura CPU

- RISC i CISC.
- Rejestry ogólnego przeznaczenia.
- Program Counter.
- Stack Pointer.
- Link Register.
- Status Register.
- Tryby procesora.
- Endianness CPU.
- Pipeline – podstawy.
- Cache – podstawy.

### 18.3. Mikrokontroler

- CPU core.
- Flash.
- SRAM.
- ROM/boot ROM.
- GPIO.
- Timery.
- UART.
- SPI.
- I²C.
- ADC.
- DAC.
- PWM.
- DMA.
- Watchdog.
- RTC.
- Clock controller.
- Reset controller.
- NVIC lub odpowiednik kontrolera przerwań.

### 18.4. MCU a MPU i SoC

- Mikrokontroler vs mikroprocesor.
- SoC.
- Pamięć zewnętrzna.
- MMU.
- MPU.
- System operacyjny.
- Bare-metal.
- Linux embedded.
- Kiedy wybrać MCU, MPU lub SoC?

## 19. Dokumentacja sprzętowa

### 19.1. Datasheet

- Czym jest datasheet?
- Parametry elektryczne.
- Pinout.
- Obudowa.
- Tabela funkcji pinów.
- Limity napięć i prądów.
- Charakterystyki czasowe.
- Wymagania zasilania.

### 19.2. Reference manual

- Mapa pamięci.
- Opis rejestrów.
- Bity rejestrów.
- Peryferia.
- Sekwencje konfiguracji.
- Status i flagi.
- Rejestry tylko do odczytu.
- Rejestry write-one-to-clear.
- Reserved bits.
- Procedury producenta.

### 19.3. Errata i dokumenty uzupełniające

- Errata.
- Application notes.
- Programming manual.
- Core technical reference manual.
- Schemat płytki.
- Dokumentacja bootloadera.
- Dokumentacja SDK/HAL.
- Weryfikacja rewizji układu.

---

# CZĘŚĆ IV – Embedded C i bare-metal

## 20. Wprowadzenie do programowania embedded

### 20.1. Czym jest firmware?

- Firmware a aplikacja.
- Bare-metal.
- Bootloader.
- Sterownik.
- HAL.
- BSP.
- Middleware.
- RTOS.
- Warstwy firmware.

### 20.2. Środowisko embedded

- Host i target.
- Cross-compilation.
- Toolchain.
- Debug probe.
- Płytka rozwojowa.
- Flashowanie.
- Reset.
- UART console.
- Firmware image.
- Plik HEX/BIN/ELF.

### 20.3. Pierwszy projekt bare-metal

- Utworzenie projektu.
- Pliki źródłowe.
- Startup code.
- Tablica wektorów.
- `main`.
- Inicjalizacja zegara.
- Konfiguracja pinów.
- Pętla główna.
- Budowanie i flashowanie.
- Pierwsze GPIO blink.

## 21. Pamięć i mapa adresowa mikrokontrolera

### 21.1. Mapa pamięci

- Przestrzeń adresowa.
- Flash.
- SRAM.
- Boot ROM.
- Rejestry peryferiów.
- Aliasy pamięci.
- Obszary zarezerwowane.
- Memory-mapped I/O.

### 21.2. Sekcje programu

- `.text`.
- `.rodata`.
- `.data`.
- `.bss`.
- `.isr_vector`.
- Sekcje inicjalizacyjne.
- Sekcje no-init.
- Sekcje peryferyjne.
- Sekcje umieszczane w konkretnej pamięci.

### 21.3. Startup i inicjalizacja RAM

- Reset handler.
- Kopiowanie `.data` z Flash do RAM.
- Zerowanie `.bss`.
- Ustawianie stosu.
- Inicjalizacja runtime.
- Wywołanie konstruktorów – jeśli środowisko ich używa.
- Przejście do `main`.
- Zachowanie po resecie.

### 21.4. Skrypt linkera w praktyce

- Definiowanie pamięci.
- `MEMORY`.
- `SECTIONS`.
- Umieszczanie kodu.
- Umieszczanie danych.
- Stack i heap.
- Symbole początku i końca sekcji.
- Rezerwowanie pamięci.
- Kontrola rozmiaru firmware.
- Analiza map file.

## 22. Rejestry sprzętowe i MMIO

### 22.1. Dostęp do rejestrów `[ISTNIEJE]`

- Adres rejestru.
- Wskaźnik do rejestru.
- `volatile`.
- Typ o określonej szerokości.
- Odczyt rejestru.
- Zapis rejestru.
- Maska bitowa.
- SET/CLEAR/TOGGLE/CHECK.

### 22.2. Rodzaje rejestrów

- Control register.
- Status register.
- Data register.
- Configuration register.
- Interrupt enable register.
- Interrupt status register.
- FIFO register.
- Rejestry read-only.
- Rejestry write-only.
- Rejestry write-one-to-clear.
- Rejestry set/reset.

### 22.3. Bezpieczna obsługa rejestrów

- Reserved bits.
- Read-modify-write.
- Efekty uboczne odczytu.
- Efekty uboczne zapisu.
- Kolejność dostępu.
- Szerokość operacji.
- Wyrównanie.
- Barriers.
- Atomic bit set/clear registers.
- Dokumentacja producenta.

### 22.4. Abstrakcja rejestrów

- Definicje adresów.
- Struktury rejestrów.
- Nagłówki producenta.
- CMSIS.
- Makra bitowe.
- Funkcje drivera.
- HAL vs LL vs direct register access.
- Kiedy używać każdej warstwy?

## 23. GPIO

### 23.1. Podstawy GPIO

- Pin wejściowy.
- Pin wyjściowy.
- Push-pull.
- Open-drain.
- Pull-up.
- Pull-down.
- High impedance.
- Alternate function.
- Stan logiczny.

### 23.2. Konfiguracja GPIO

- Włączenie zegara portu.
- Tryb pinu.
- Typ wyjścia.
- Rezystory wewnętrzne.
- Szybkość wyjścia.
- Odczyt wejścia.
- Zapis wyjścia.
- Toggle.
- Pin multiplexing.

### 23.3. Praktyczne ćwiczenia GPIO

- Miganie LED.
- Przycisk.
- Przycisk z pull-up.
- Przycisk z pull-down.
- Sterowanie kilkoma LED.
- Odczyt stanu przełącznika.
- Debouncing programowy.
- Debouncing sprzętowy.
- Obsługa wielu pinów.

## 24. Zegary i reset mikrokontrolera

### 24.1. Źródła zegara

- HSI / wewnętrzny oscylator.
- HSE / zewnętrzny oscylator.
- LSI.
- LSE.
- Kwarc.
- PLL.
- Clock tree.

### 24.2. Konfiguracja zegarów

- Prescaler.
- Mnożnik PLL.
- AHB/APB lub odpowiedniki.
- Zegar CPU.
- Zegar peryferiów.
- Zegar ADC.
- Zegar USB.
- Stabilizacja źródła.
- Przełączanie źródeł zegara.
- Clock security.

### 24.3. Reset

- Power-on reset.
- Brown-out reset.
- External reset.
- Software reset.
- Watchdog reset.
- Reset flags.
- Przyczyny restartu.
- Sekwencja startowa.

## 25. Przerwania i wyjątki

### 25.1. Mechanizm przerwań `[ISTNIEJE]`

- Zdarzenie sprzętowe.
- Żądanie przerwania.
- Kontroler przerwań.
- Priorytety.
- Maskowanie.
- Wektor przerwania.
- Wejście do ISR.
- Powrót z ISR.

### 25.2. ISR `[ISTNIEJE]`

- Interrupt Service Routine.
- Minimalna obsługa zdarzenia.
- Potwierdzanie flag.
- Odczyt danych.
- Flagi zdarzeń.
- Przekazywanie pracy do main.
- Zakaz długich operacji w ISR.
- Czas wykonania ISR.
- Zagnieżdżanie przerwań.

### 25.3. Synchronizacja ISR i main `[ROZWINĄĆ]`

- `volatile`.
- Atomowość dostępu.
- Sekcje krytyczne.
- Krótkie wyłączanie przerwań.
- Spójność wielu pól.
- Bufor producent-konsument.
- Ring buffer.
- Lost update.
- Race condition.
- Atomiki i ograniczenia MCU.

### 25.4. NVIC i wyjątki ARM Cortex-M

- NVIC.
- IRQ.
- Exception number.
- Priorytety.
- Pending i active.
- SysTick.
- NMI.
- HardFault.
- MemManage.
- BusFault.
- UsageFault.
- Fault status registers.
- Analiza fault handlera.

## 26. Timery i liczniki

### 26.1. Podstawy timerów

- Timer.
- Counter.
- Prescaler.
- Auto-reload.
- Overflow.
- Update event.
- Input clock.
- Częstotliwość i okres.
- Rozdzielczość.
- Timer 16-bitowy i 32-bitowy.

### 26.2. Tryby pracy

- Basic timer.
- General-purpose timer.
- Advanced-control timer.
- Up-counting.
- Down-counting.
- Center-aligned.
- One-pulse.
- Input capture.
- Output compare.
- Encoder mode.

### 26.3. Zastosowania

- Opóźnienia nieblokujące.
- Pomiar czasu.
- Pomiar szerokości impulsu.
- Pomiar częstotliwości.
- Generowanie okresowych przerwań.
- Harmonogram zadań.
- Pomiar czasu wykonania.
- Debouncing przycisku.

## 27. PWM

### 27.1. Podstawy PWM

- Częstotliwość.
- Okres.
- Duty cycle.
- Rozdzielczość.
- Wartość compare.
- Prescaler.
- Auto-reload.

### 27.2. Konfiguracja PWM

- Kanały timerów.
- Wyjście PWM.
- Polaryzacja.
- Preload.
- Synchronizacja kanałów.
- Dead time.
- Complementary outputs.

### 27.3. Zastosowania

- Jasność LED.
- Sterowanie silnikiem DC.
- Serwomechanizm.
- Przetwornice.
- Generowanie sygnałów.
- Ograniczenia elektryczne i termiczne.

## 28. ADC i DAC

### 28.1. ADC

- Konwersja analogowo-cyfrowa.
- Rozdzielczość.
- Zakres wejściowy.
- Vref.
- Quantization.
- Sampling rate.
- Sample-and-hold.
- Czas próbkowania.
- Kanały.
- Multipleksowanie.
- Kalibracja.

### 28.2. Obsługa ADC

- Konwersja pojedyncza.
- Continuous conversion.
- Scan mode.
- Trigger z timera.
- Polling.
- Interrupt.
- DMA.
- Oversampling.
- Średnia i filtracja.
- Obsługa błędów.

### 28.3. DAC

- Konwersja cyfrowo-analogowa.
- Rozdzielczość.
- Zakres wyjściowy.
- Bufor wyjściowy.
- Trigger.
- DMA.
- Generowanie przebiegów.
- Ograniczenia obciążenia.

### 28.4. Przetwarzanie pomiarów

- Kalibracja.
- Offset.
- Gain error.
- Szum.
- Filtr średniej ruchomej.
- Filtr medianowy.
- Filtr IIR/FIR – wprowadzenie.
- Jednostki fizyczne.
- Konwersja wyniku na wartość rzeczywistą.

## 29. DMA

### 29.1. Podstawy DMA

- Direct Memory Access.
- Kanały i strumienie.
- Źródło i cel.
- Transfer memory-to-memory.
- Peripheral-to-memory.
- Memory-to-peripheral.
- Transfer complete.
- Half-transfer.
- Transfer error.

### 29.2. Konfiguracja DMA

- Szerokość danych.
- Increment mode.
- Circular mode.
- Normal mode.
- Priorytet.
- Burst.
- FIFO – zależnie od MCU.
- Żądania DMA.
- Mapowanie peryferiów.

### 29.3. DMA a współbieżność

- Bufory DMA.
- Wyrównanie.
- Cache coherency w MCU z cache.
- Double buffering.
- Half-buffer processing.
- Ring buffer.
- Synchronizacja z ISR.
- Własność bufora.
- Unikanie modyfikacji podczas transferu.

---

# CZĘŚĆ V – Komunikacja i interfejsy sprzętowe

## 30. UART i USART

### 30.1. Podstawy UART

- TX i RX.
- Baud rate.
- Start bit.
- Data bits.
- Parity.
- Stop bits.
- Full-duplex.
- Half-duplex.
- Poziomy logiczne.
- UART a RS-232 i RS-485.

### 30.2. Obsługa UART

- Polling.
- Interrupt.
- DMA.
- Odbiór bajtów.
- Odbiór ramek.
- Bufor kołowy.
- Timeout.
- Wykrywanie błędów.
- Overrun.
- Framing error.
- Parity error.

### 30.3. Protokoły nad UART

- Ramkowanie.
- Separator.
- Długość ramki.
- Nagłówek.
- Payload.
- CRC.
- Parser stanowy.
- Synchronizacja po błędzie.
- Komendy tekstowe.
- Protokół binarny.
- CLI urządzenia.

## 31. SPI

### 31.1. Podstawy SPI

- SCK.
- MOSI.
- MISO.
- CS/SS.
- Master i slave.
- Full-duplex.
- Shift register.
- Tryby SPI.
- CPOL.
- CPHA.
- Bit order.
- Częstotliwość zegara.

### 31.2. Obsługa SPI

- Inicjalizacja.
- Transmisja.
- Odbiór.
- Transakcja.
- Chip select.
- Polling.
- Interrupt.
- DMA.
- Timeout.
- Błędy komunikacji.
- Wielu slave'ów.

### 31.3. Urządzenia SPI

- Pamięć Flash.
- Wyświetlacz.
- Czujnik.
- ADC.
- DAC.
- Radio.
- Karta SD.
- Ograniczenia długości przewodów i sygnałów.

## 32. I²C

### 32.1. Podstawy I²C

- SDA.
- SCL.
- Master i target/slave.
- Adres 7-bitowy.
- Adres 10-bitowy.
- Start.
- Stop.
- ACK/NACK.
- Open-drain.
- Pull-up.
- Clock stretching.
- Arbitration.

### 32.2. Tryby i parametry

- Standard mode.
- Fast mode.
- Fast mode Plus.
- High-speed mode.
- Czas narastania.
- Pojemność magistrali.
- Dobór rezystorów pull-up.
- Ograniczenia elektryczne.

### 32.3. Obsługa I²C

- Skanowanie adresów.
- Odczyt rejestru urządzenia.
- Zapis rejestru.
- Repeated start.
- Odczyt wielu bajtów.
- Timeout.
- Bus busy.
- Bus recovery.
- Obsługa błędów.
- DMA – jeśli wspierane.

## 33. CAN i CAN FD

### 33.1. Podstawy CAN

- Magistrala CAN.
- Węzły.
- CAN_H i CAN_L.
- Terminacja.
- Differential signaling.
- Arbitration.
- Identifier.
- Ramka danych.
- ACK.
- Bit stuffing.
- Error frame.

### 33.2. CAN w praktyce

- Standard ID.
- Extended ID.
- Filtry.
- Mailbox/FIFO.
- Transmisja.
- Odbiór.
- Bus-off.
- Error counters.
- Bit timing.
- Priorytety komunikatów.

### 33.3. CAN FD

- Różnice względem klasycznego CAN.
- Większy payload.
- Data phase bitrate.
- BRS.
- Zastosowania.
- Kompatybilność urządzeń.

## 34. Inne interfejsy i standardy komunikacji

### 34.1. USB

- Host i device.
- Endpoint.
- Descriptor.
- Enumeration.
- Control transfer.
- Bulk.
- Interrupt.
- Isochronous.
- CDC.
- HID.
- MSC.
- USB PHY i ograniczenia MCU.

### 34.2. Ethernet

- MAC.
- PHY.
- RMII/MII.
- Ramka Ethernet.
- ARP.
- IP.
- UDP.
- TCP.
- DHCP.
- DNS.
- Stos sieciowy.
- Wbudowany serwer.

### 34.3. Inne magistrale

- 1-Wire.
- LIN.
- RS-232.
- RS-485.
- Modbus RTU.
- Modbus TCP.
- SDIO.
- QSPI.
- I²S.
- PDM.
- MIPI – przegląd.
- SWD/JTAG jako interfejsy debugowania.

---

# CZĘŚĆ VI – Architektura firmware i projektowanie urządzeń

## 35. Architektura aplikacji embedded

### 35.1. Warstwy systemu

- Application.
- Service layer.
- Middleware.
- Driver.
- HAL.
- BSP.
- Hardware.
- Granice odpowiedzialności.
- Zależności między warstwami.

### 35.2. Organizacja projektu

- `main.c`.
- `app/`.
- `drivers/`.
- `bsp/`.
- `middleware/`.
- `platform/`.
- `config/`.
- `tests/`.
- Nagłówki publiczne i prywatne.
- Konwencje nazw.
- Moduły i interfejsy.

### 35.3. Wzorce architektoniczne

- Superloop.
- Event-driven architecture.
- State machine.
- Hierarchical state machine.
- Producer-consumer.
- Publish-subscribe.
- Active object – przegląd.
- Layered architecture.
- Dependency inversion w C.
- HAL abstraction.

### 35.4. Maszyny stanów

- Stany.
- Zdarzenia.
- Przejścia.
- Akcje wejścia/wyjścia.
- Guard conditions.
- Timeouty.
- Tabela przejść.
- Maszyna stanów sterownika.
- Maszyna stanów protokołu.
- Testowanie stanów.

## 36. Zarządzanie błędami i diagnostyka firmware

### 36.1. Kody błędów

- Status enum.
- Error code.
- `bool` vs kod statusu.
- Propagowanie błędów.
- Błędy sprzętowe.
- Błędy timeout.
- Błędy komunikacji.
- Błędy konfiguracji.

### 36.2. Logowanie

- UART logging.
- Log levels.
- Debug/info/warning/error.
- Logowanie w ISR – ograniczenia.
- Bufor logów.
- Timestamp.
- Trace ID – koncepcja.
- Wyłączanie logów w release.
- Koszt logowania.

### 36.3. Diagnostyka urządzenia

- Rejestr przyczyn resetu.
- Liczniki błędów.
- Status peryferiów.
- Watchdog reason.
- Crash dump.
- Fault handler.
- Diagnostyka komunikacji.
- Tryb serwisowy.

## 37. Watchdog, reset i odporność

### 37.1. Watchdog

- Independent watchdog.
- Window watchdog.
- Timeout.
- Refresh.
- Watchdog a blokada programu.
- Watchdog w RTOS.
- Karmienie watchdogów z wielu zadań.
- Diagnostyka resetu.

### 37.2. Odporność firmware

- Timeouty.
- Retry.
- Backoff.
- Recovery.
- Safe state.
- Failsafe.
- Brown-out.
- Niepoprawne dane wejściowe.
- Utrata komunikacji.
- Odzyskiwanie peryferiów.

### 37.3. Niezawodność

- Determinizm.
- Fault containment.
- Graceful degradation.
- Redundancja.
- Self-test.
- Startup checks.
- Runtime checks.
- Health monitoring.

## 38. Pamięć nieulotna i przechowywanie konfiguracji

### 38.1. Typy pamięci

- Flash.
- EEPROM.
- Emulated EEPROM.
- FRAM.
- SRAM podtrzymywana.
- QSPI Flash.
- Wear leveling.

### 38.2. Operacje na Flash

- Erase.
- Program.
- Page.
- Sector.
- Alignment.
- Write granularity.
- Ograniczona liczba cykli.
- Read-while-write.
- Blokady i ochrona.

### 38.3. Dane trwałe

- Konfiguracja.
- Wersjonowanie struktury danych.
- Magic number.
- CRC.
- Walidacja.
- Domyślna konfiguracja.
- Aktualizacja atomowa.
- Dwa sloty konfiguracji.
- Odporność na zanik zasilania.

## 39. Bootloader i aktualizacja firmware

### 39.1. Start urządzenia

- Boot ROM.
- Boot pins.
- Boot mode.
- Reset vector.
- Bootloader producenta.
- Aplikacja.
- Przekazanie sterowania.
- Ustawienie wektorów i stosu.

### 39.2. Własny bootloader

- Protokół aktualizacji.
- Odbiór obrazu.
- Walidacja rozmiaru.
- CRC.
- Podpis cyfrowy.
- Weryfikacja firmware.
- Zapis Flash.
- Obsługa przerwanej aktualizacji.
- Tryb recovery.

### 39.3. OTA

- Aktualizacja przez UART.
- Aktualizacja przez USB.
- Aktualizacja przez Ethernet/Wi-Fi.
- A/B slots.
- Rollback.
- Boot confirmation.
- Secure update.
- Zarządzanie wersją.

---

# CZĘŚĆ VII – RTOS i systemy czasu rzeczywistego

## 40. Wprowadzenie do RTOS

### 40.1. System czasu rzeczywistego

- Real-time system.
- Hard real-time.
- Firm real-time.
- Soft real-time.
- Deadline.
- Latency.
- Jitter.
- Determinism.
- Throughput a latency.

### 40.2. Bare-metal a RTOS

- Superloop.
- Cooperative scheduling.
- Preemptive scheduling.
- Kiedy RTOS jest potrzebny?
- Koszt pamięci RTOS.
- Złożoność współbieżności.
- Architektura aplikacji z RTOS.

### 40.3. Planista

- Scheduler.
- Tick.
- Tick rate.
- Context switch.
- Priorytet.
- Ready/blocked/suspended.
- Time slicing.
- Preemption.
- Idle task.

## 41. FreeRTOS

### 41.1. Podstawy FreeRTOS

- Kernel.
- Port.
- Konfiguracja `FreeRTOSConfig.h`.
- Heap schemes.
- Tick rate.
- Minimalny stack.
- Priorytety.
- Idle hook.
- Tick hook.

### 41.2. Zadania

- `xTaskCreate`.
- `vTaskDelete`.
- `vTaskDelay`.
- `vTaskDelayUntil`.
- Task handle.
- Stack size.
- Task priority.
- Task states.
- Task notification.
- Parametry zadania.
- Usuwanie zadań.

### 41.3. Komunikacja między zadaniami

- Queue.
- Queue send/receive.
- Queue from ISR.
- Task notification.
- Stream buffer.
- Message buffer.
- Event group.
- Wybór mechanizmu komunikacji.

### 41.4. Synchronizacja

- Mutex.
- Binary semaphore.
- Counting semaphore.
- Recursive mutex.
- Critical section.
- Scheduler suspension.
- Priority inheritance.
- Deadlock.
- Race condition.
- Starvation.

### 41.5. RTOS i przerwania

- API z ISR.
- Priorytety przerwań.
- `FromISR`.
- Yield from ISR.
- Krótka ISR.
- Przekazywanie zdarzeń do tasków.
- Synchronizacja DMA i tasków.

## 42. Zaawansowane zagadnienia RTOS

### 42.1. Problemy współbieżności

- Race condition.
- Deadlock.
- Livelock.
- Priority inversion.
- Starvation.
- Reentrancy.
- Thread safety.
- Data race.

### 42.2. Planowanie czasu rzeczywistego

- Rate Monotonic Scheduling.
- Deadline Monotonic.
- Earliest Deadline First.
- WCET.
- Response time.
- Utilization.
- Deadline miss.
- Analiza obciążenia CPU.

### 42.3. Projektowanie aplikacji RTOS

- Podział na taski.
- Priorytety.
- Rozmiar stosów.
- Kolejki.
- Synchronizacja.
- Monitoring tasków.
- Watchdog.
- Obsługa przeciążeń.
- Unikanie blokowania.
- Testowanie deterministyczności.

### 42.4. Inne systemy

- Zephyr.
- ThreadX / Azure RTOS.
- embOS.
- RT-Thread.
- NuttX.
- Porównanie RTOS.
- Portowanie aplikacji.
- POSIX w embedded.

---

# CZĘŚĆ VIII – ARM Cortex-M i platformy sprzętowe

## 43. ARM Cortex-M

### 43.1. Rodzina Cortex-M

- Cortex-M0/M0+.
- Cortex-M3.
- Cortex-M4.
- Cortex-M7.
- Cortex-M23/M33.
- Cortex-M55/M85 – przegląd.
- Różnice rdzeni.
- Thumb/Thumb-2.
- FPU.
- DSP instructions.

### 43.2. Rejestry i wyjątki

- R0–R12.
- SP.
- MSP.
- PSP.
- LR.
- PC.
- xPSR.
- CONTROL.
- PRIMASK.
- BASEPRI.
- FAULTMASK.
- Exception entry/return.
- Stacking.

### 43.3. CMSIS

- CMSIS-Core.
- CMSIS-Device.
- CMSIS-DSP.
- CMSIS-NN.
- Startup.
- Intrinsics.
- NVIC API.
- SysTick.
- DWT.
- Core peripherals.

### 43.4. Debugowanie Cortex-M

- SWD.
- JTAG.
- Breakpoint sprzętowy.
- Watchpoint.
- Core registers.
- Memory view.
- Fault registers.
- Semihosting.
- ITM.
- SWO.
- Trace.

## 44. Platforma STM32 – ścieżka przykładowa

### 44.1. Rodziny STM32

- STM32F0/F1/F3/F4.
- STM32G0/G4.
- STM32L0/L4/U5.
- STM32H7.
- Dobór układu.
- Różnice peryferiów.

### 44.2. Narzędzia ST

- STM32CubeIDE.
- STM32CubeMX.
- STM32CubeProgrammer.
- HAL.
- LL.
- CMSIS.
- ST-Link.
- Debugowanie i flashowanie.

### 44.3. Praktyka STM32

- GPIO.
- EXTI.
- RCC.
- TIM.
- PWM.
- ADC.
- DMA.
- UART.
- SPI.
- I²C.
- RTC.
- WDT.
- USB.
- CAN/FDCAN.
- Low-power.

## 45. Inne popularne platformy

### 45.1. AVR

- Architektura AVR.
- Rejestry.
- GPIO.
- Timery.
- ADC.
- UART/SPI/I²C.
- avr-gcc.
- avr-libc.
- Programowanie ISP.

### 45.2. PIC

- Rodziny PIC.
- Rejestry.
- MPLAB X.
- XC8.
- Konfiguracja fuse bits.
- Peryferia.
- Debugowanie.

### 45.3. RP2040 / RP2350

- Dual-core.
- PIO.
- DMA.
- GPIO.
- Timery.
- SDK C/C++.
- Pico SDK.
- Synchronizacja rdzeni.
- Bootrom i UF2.

### 45.4. ESP32

- Rodzina ESP32.
- Xtensa/RISC-V – zależnie od modelu.
- ESP-IDF.
- GPIO.
- UART/SPI/I²C.
- Wi-Fi.
- Bluetooth.
- FreeRTOS.
- NVS.
- OTA.
- Power management.

### 45.5. RISC-V

- ISA.
- Rejestry.
- ABI.
- Privilege modes.
- Interrupts.
- Toolchain.
- Embedded RISC-V MCU.
- Debugowanie.

---

# CZĘŚĆ IX – Komunikacja sieciowa i IoT

## 46. Podstawy sieci dla embedded

### 46.1. Warstwy komunikacji

- Model OSI.
- TCP/IP.
- Ethernet.
- MAC.
- IP.
- UDP.
- TCP.
- Porty.
- Adresowanie.

### 46.2. Adresowanie i protokoły

- IPv4.
- IPv6 – podstawy.
- Maska podsieci.
- Gateway.
- ARP.
- DHCP.
- DNS.
- ICMP.
- MTU.
- Broadcast i multicast.

### 46.3. Transport

- UDP.
- TCP.
- Nawiązanie połączenia.
- Retransmisja.
- Timeout.
- Flow control.
- Congestion control – przegląd.
- Gniazda i API sieciowe.

## 47. Stosy i protokoły IoT

### 47.1. lwIP

- Architektura lwIP.
- Raw API.
- Netconn API.
- Socket API.
- Pbuf.
- Memory pools.
- TCP/UDP.
- DHCP/DNS.
- Integracja z RTOS.
- Integracja z Ethernet MAC/DMA.

### 47.2. Protokoły aplikacyjne

- HTTP.
- HTTPS.
- MQTT.
- MQTT topics.
- QoS.
- Retained messages.
- Last Will.
- CoAP.
- WebSocket – przegląd.
- Modbus TCP.

### 47.3. Łączność bezprzewodowa

- Wi-Fi.
- Bluetooth Classic.
- BLE.
- Zigbee.
- Thread.
- Matter – przegląd.
- LoRa/LoRaWAN.
- NFC.
- Cellular IoT.
- Dobór technologii do zastosowania.

### 47.4. IoT security

- TLS.
- Certyfikaty.
- Klucze urządzenia.
- Provisioning.
- Secure storage.
- Bezpieczna aktualizacja.
- Uwierzytelnianie.
- Autoryzacja.
- Zarządzanie tożsamością urządzenia.

---

# CZĘŚĆ X – Bezpieczeństwo, niezawodność i jakość firmware

## 48. Bezpieczeństwo programowania w C

### 48.1. Błędy pamięci

- Buffer overflow.
- Out-of-bounds read/write.
- Use-after-free.
- Double free.
- Dangling pointer.
- Null pointer dereference.
- Uninitialized read.
- Integer overflow.
- Format string vulnerability.

### 48.2. Bezpieczne projektowanie

- Walidacja danych.
- Kontrola długości.
- Jawna własność pamięci.
- Bezpieczne API.
- Ograniczanie globalnego stanu.
- Minimalizacja uprawnień.
- Defensive programming.
- Fail-safe defaults.

### 48.3. Standardy i wytyczne

- CERT C.
- MISRA C.
- SEI CERT.
- ISO/IEC 9899.
- Coding standards.
- Static analysis.
- Code review.
- Deviations i uzasadnienia.
- Reguły projektu.

## 49. Bezpieczeństwo urządzeń embedded

### 49.1. Podstawy bezpieczeństwa

- Threat model.
- Attack surface.
- Secure boot.
- Chain of trust.
- Root of trust.
- Firmware integrity.
- Secure debug.
- Debug port protection.

### 49.2. Kryptografia w urządzeniu

- Hash.
- MAC/HMAC.
- Symmetric encryption.
- Asymmetric cryptography.
- Digital signature.
- Random number generator.
- Key storage.
- Key provisioning.
- Anti-rollback.
- Nieimplementowanie własnej kryptografii.

### 49.3. Ochrona urządzenia

- Readout protection.
- Flash protection.
- MPU.
- TrustZone – zależnie od MCU.
- Secure element.
- Tamper detection.
- Debug authentication.
- Bezpieczne logi.
- Ochrona aktualizacji.

## 50. Niezawodność i jakość

### 50.1. Jakość kodu

- Czytelność.
- Spójność stylu.
- Małe funkcje.
- Modułowość.
- Dokumentacja.
- Code review.
- Refactoring.
- Technical debt.

### 50.2. Testy sprzętowe

- Unit tests.
- Integration tests.
- Hardware-in-the-loop.
- System tests.
- Regression tests.
- Stress tests.
- Long-run tests.
- Fault injection.
- Power-cycle tests.
- Testy skrajnych temperatur – kontekst przemysłowy.

### 50.3. Analiza awarii

- Reprodukcja błędu.
- Logi.
- Trace.
- Fault dump.
- Root cause analysis.
- FMEA – wprowadzenie.
- Failure mode.
- Recovery strategy.
- Raportowanie defektów.

### 50.4. Normy branżowe – przegląd

- IEC 61508.
- ISO 26262.
- IEC 62304.
- EN 50128.
- DO-178C.
- Cyber Resilience Act – kontekst produktu.
- Kiedy normy są wymagane?
- Safety vs security.
- Traceability.

---

# CZĘŚĆ XI – Optymalizacja i wydajność

## 51. Optymalizacja kodu C

### 51.1. Optymalizacja kompilatora

- Poziomy optymalizacji.
- Inlining.
- Constant folding.
- Dead code elimination.
- Loop optimization.
- Link-time optimization.
- Optymalizacja rozmiaru.
- Różnice debug/release.
- Dlaczego nie optymalizować na ślepo?

### 51.2. Wydajność CPU

- Cykl instrukcji.
- Koszt funkcji.
- Koszt operacji.
- Branching.
- Cache locality.
- Pipeline.
- Branch prediction – jeśli dotyczy.
- Unaligned access.
- DSP instructions.
- Profilowanie.

### 51.3. Pamięć

- Rozmiar `.text`.
- Rozmiar `.data` i `.bss`.
- Zużycie stosu.
- Zużycie sterty.
- Padding struktur.
- Cache.
- DMA.
- Pamięć zewnętrzna.
- Kompromis RAM/Flash/CPU.

### 51.4. Energooszczędność

- Dynamic power.
- Static power.
- Clock gating.
- Sleep.
- Stop.
- Standby.
- Deep sleep.
- Wake-up source.
- Wake-up latency.
- Duty cycling.
- Pomiar poboru prądu.

## 52. Profilowanie i pomiary

### 52.1. Pomiar czasu

- Timer sprzętowy.
- Cycle counter.
- DWT CYCCNT.
- GPIO toggle.
- Oscyloskop.
- Analizator logiczny.
- Timestamp.
- Pomiar WCET.

### 52.2. Profilowanie pamięci

- Linker map.
- `size`.
- Stack usage.
- Stack watermark.
- Heap tracing.
- Memory leak.
- Fragmentacja.
- Sekcje i symbole.

### 52.3. Optymalizacja komunikacji

- Throughput.
- Latency.
- Jitter.
- DMA.
- Buforowanie.
- Batch transfer.
- Interrupt rate.
- Rozmiar ramki.
- Narzut protokołu.

---

# CZĘŚĆ XII – Narzędzia, workflow i profesjonalny proces wytwarzania

## 53. System budowania

### 53.1. Make

- Makefile.
- Target.
- Dependency.
- Variable.
- Pattern rules.
- Phony targets.
- Build directory.
- Clean.
- Cross-compilation.

### 53.2. CMake

- `project`.
- `add_executable`.
- `add_library`.
- `target_include_directories`.
- `target_compile_definitions`.
- `target_compile_options`.
- Toolchain file.
- Presets.
- CTest.
- Cross-compiling.

### 53.3. Build system embedded

- Startup files.
- Linker script.
- Compiler flags.
- Linker flags.
- SDK.
- HAL sources.
- Generated code.
- Reproducible build.
- Firmware artifacts.

## 54. Debuggery i sprzętowe narzędzia pracy

### 54.1. Debug probes

- ST-Link.
- J-Link.
- CMSIS-DAP.
- DAPLink.
- OpenOCD.
- pyOCD.
- GDB server.
- Debug adapter configuration.

### 54.2. Narzędzia pomiarowe

- Multimetr.
- Oscyloskop.
- Analizator logiczny.
- Zasilacz laboratoryjny.
- Elektroniczne obciążenie.
- Generator.
- Sonda prądowa.
- Pomiar poboru energii.

### 54.3. Analiza komunikacji

- UART terminal.
- Logic analyzer decoder.
- Wireshark.
- CAN analyzer.
- USB analyzer.
- I²C/SPI decode.
- Trace tools.

## 55. Git i współpraca

### 55.1. Git

- Repozytorium.
- Commit.
- Branch.
- Merge.
- Rebase.
- Tag.
- Stash.
- Diff.
- Blame.
- Bisect.
- `.gitignore`.
- Submodules – przegląd.

### 55.2. Organizacja pracy

- Issue.
- Pull request.
- Code review.
- Commit message.
- Release.
- Changelog.
- Versioning.
- Semantic versioning.
- Dokumentacja zmian.

## 56. CI/CD dla firmware

### 56.1. Continuous Integration

- Automatyczna kompilacja.
- Wiele konfiguracji.
- Warnings as errors.
- Static analysis.
- Unit tests.
- Test coverage.
- Artifact upload.
- Build matrix.

### 56.2. Continuous Delivery

- Wersjonowanie firmware.
- Pakowanie BIN/HEX/ELF.
- Manifest.
- Hash.
- Podpis.
- Release notes.
- Archiwizacja toolchaina.
- Reproducible builds.

### 56.3. Automatyzacja testów sprzętowych

- Test bench.
- Programator sterowany skryptem.
- UART test harness.
- HIL.
- Power cycling.
- Automatyczne pomiary.
- Raport z testów.

---

# CZĘŚĆ XIII – Projekty praktyczne i laboratoria

> Projekty powinny rosnąć stopniowo. Każdy projekt warto realizować w osobnym repozytorium lub katalogu, z README, schematem połączeń, opisem testów i listą znanych ograniczeń.

## 57. Projekty C bez mikrokontrolera

### 57.1. Poziom podstawowy

- Kalkulator konsolowy.
- Konwerter systemów liczbowych.
- Analizator bitów.
- Prosty rejestr pomiarów.
- Menu tekstowe.
- Parser komend.
- Konwerter jednostek.
- Program do analizy tablicy danych.

### 57.2. Poziom średni

- System zarządzania czujnikami.
- Symulator rejestrów GPIO.
- Symulator timera.
- Parser ramek binarnych.
- Ring buffer.
- Logger.
- Maszyna stanów.
- Biblioteka do operacji bitowych.

### 57.3. Poziom zaawansowany

- Biblioteka protokołu.
- System konfiguracji z walidacją.
- Scheduler kooperacyjny.
- Symulator urządzenia.
- Test harness.
- Parser strumienia bajtów.
- Moduł pamięci/puli obiektów.

## 58. Projekty na mikrokontrolerze

### 58.1. Pierwsze urządzenia

- Migająca LED.
- Przycisk i LED.
- Kilka LED i maski bitowe.
- Buzzer.
- Odczyt potencjometru przez ADC.
- Sterowanie PWM.
- Pomiar czasu timerem.
- UART echo.

### 58.2. Komunikacja i sensory

- Czujnik I²C.
- Pamięć SPI.
- Wyświetlacz.
- Odczyt temperatury.
- Rejestrator pomiarów.
- UART command interface.
- Parser protokołu.
- CAN node.

### 58.3. Projekty wielomodułowe

- Stacja pogodowa.
- Data logger.
- Sterownik silnika.
- System alarmowy.
- Kontroler oświetlenia.
- Monitor zasilania.
- Sterownik wentylatora.
- Urządzenie z konfiguracją w Flash.

### 58.4. Projekty RTOS

- Kilka zadań okresowych.
- Kolejka danych z UART.
- ADC + DMA + przetwarzanie.
- Logger wielozadaniowy.
- Monitor systemu.
- Sterownik z watchdogiem.
- Aplikacja z komunikacją sieciową.

### 58.5. Projekty zaawansowane

- Bootloader.
- Aktualizacja firmware.
- Bezpieczny logger.
- Gateway CAN-Ethernet.
- Urządzenie IoT MQTT.
- System pomiarowy z HIL.
- Firmware z A/B update.
- Urządzenie z secure boot – zależnie od platformy.

## 59. Laboratoria i ćwiczenia przekrojowe

- Odczytaj rejestr z datasheet i opisz każdy bit.
- Oblicz ustawienia timera dla zadanej częstotliwości.
- Wyznacz baud rate i błąd UART.
- Zinterpretuj przebieg SPI.
- Odczytaj transakcję I²C analizatorem logicznym.
- Zmierz czas ISR.
- Zmierz zużycie stosu.
- Zbadaj plik mapy linkera.
- Wymuś i zdiagnozuj HardFault.
- Zasymuluj przepełnienie bufora.
- Napisz parser odporny na niekompletne ramki.
- Zmierz pobór prądu w sleep i active.
- Przetestuj odzyskiwanie po błędzie komunikacji.
- Zbuduj firmware dla dwóch konfiguracji sprzętowych.

---

# CZĘŚĆ XIV – Tematy specjalistyczne i dalszy rozwój

## 60. DSP i przetwarzanie sygnałów

- Próbkowanie.
- Nyquist.
- Aliasing.
- Kwantyzacja.
- Filtry FIR.
- Filtry IIR.
- FFT.
- DFT.
- Okna.
- Fixed-point DSP.
- CMSIS-DSP.
- Filtracja danych z ADC.
- Analiza sygnałów czujników.

## 61. Sterowanie i automatyka

- Sprzężenie zwrotne.
- Układ otwarty i zamknięty.
- PID.
- Anti-windup.
- PWM a sterowanie.
- Enkoder.
- Pomiar prędkości.
- Sterowanie silnikiem DC.
- BLDC – przegląd.
- FOC – przegląd.
- Stabilność układu.
- Próbkowanie w sterowaniu.

## 62. Systemy wielordzeniowe i zaawansowane MCU

- Dual-core MCU.
- Komunikacja między rdzeniami.
- Shared memory.
- Mailbox.
- Hardware semaphore.
- Cache coherency.
- Memory barriers.
- Rozdział zadań.
- Synchronizacja.
- Debugowanie wielordzeniowe.

## 63. FPGA i logika programowalna – orientacyjnie

- MCU a FPGA.
- LUT.
- Flip-flop.
- HDL.
- Verilog/VHDL.
- Soft-core CPU.
- Interfejs MCU-FPGA.
- DMA i szybkie interfejsy.
- Kiedy FPGA ma sens?

## 64. Linux Embedded

- Linux a bare-metal.
- Boot ROM.
- Bootloader.
- U-Boot.
- Kernel.
- Device tree.
- Root filesystem.
- BusyBox.
- Cross toolchain.
- Kernel modules.
- Device drivers.
- GPIO/I²C/SPI w Linux.
- Buildroot.
- Yocto.
- Aktualizacja systemu.
- Diagnostyka urządzenia.

## 65. Standardy, proces i specjalizacje branżowe

- Automotive embedded.
- Industrial automation.
- Medical devices.
- Aerospace.
- Consumer electronics.
- Functional safety.
- Cybersecurity.
- Secure lifecycle.
- Traceability.
- Requirements engineering.
- Verification and validation.
- Dokumentacja techniczna.
- Zarządzanie konfiguracją.

---

# CZĘŚĆ XV – Słownik, ściągi i materiały referencyjne

## 66. Słownik pojęć C

- Typ.
- Obiekt.
- Wartość.
- Adres.
- Wskaźnik.
- Dereferencja.
- Zakres.
- Czas życia.
- Linkage.
- Deklaracja.
- Definicja.
- UB.
- ABI.
- Alignment.
- Padding.
- Translation unit.

## 67. Słownik embedded

- MCU.
- MPU.
- SoC.
- Firmware.
- Bare-metal.
- HAL.
- BSP.
- ISR.
- NVIC.
- DMA.
- GPIO.
- ADC.
- DAC.
- PWM.
- UART.
- SPI.
- I²C.
- CAN.
- RTOS.
- WCET.
- Jitter.
- Watchdog.
- Bootloader.

## 68. Ściągi praktyczne

- Typy całkowite i zakresy.
- Specyfikatory `printf`.
- Operatory bitowe.
- Priorytety operatorów.
- Deklaracje wskaźników.
- Makra i preprocesor.
- GCC flags.
- GDB commands.
- Sekcje pamięci.
- Rejestry i maski.
- UART/SPI/I²C.
- Timer/PWM.
- ADC/DMA.
- FreeRTOS API.
- Kody błędów i statusy.

## 69. Dokumentacja i źródła wiedzy

- Standard języka C.
- Dokumentacja GCC.
- Dokumentacja Clang.
- Dokumentacja GDB.
- Dokumentacja ARM.
- CMSIS.
- Datasheet producenta.
- Reference manual.
- Errata.
- Application notes.
- Dokumentacja RTOS.
- CERT C.
- MISRA C.
- Dokumentacja narzędzi debug.

---

# **1.1. Czym jest język C?**

## **1. C — język, który pozwala rozmawiać z komputerem bliżej sprzętu**

Język C jest językiem programowania ogólnego przeznaczenia, który pozwala tworzyć zarówno niewielkie programy użytkowe, jak i bardzo rozbudowane systemy operacyjne, sterowniki urządzeń, biblioteki systemowe czy oprogramowanie działające bezpośrednio na mikrokontrolerach.

Jego wyjątkowość polega na tym, że łączy dwa światy:

- **Świat programowania** — zmienne, funkcje, warunki, pętle, struktury danych i algorytmy.
- **Świat sprzętu komputerowego** — pamięć, adresy, rejestry procesora, operacje bitowe, stos, magistrale i urządzenia peryferyjne.

W wielu współczesnych językach programowania programista może tworzyć aplikacje, nie zastanawiając się szczególnie nad tym, gdzie dokładnie znajdują się dane w pamięci, jak są reprezentowane ani w jaki sposób procesor wykonuje poszczególne instrukcje.

C daje znacznie większą możliwość kontrolowania tych zagadnień.

Przykładowo, w C możesz samodzielnie zdecydować:

- ile pamięci przeznaczyć na określone dane;
- kiedy pamięć zaalokować i kiedy ją zwolnić;
- w jaki sposób przekazywać dane pomiędzy funkcjami;
- jak pracować z konkretnym adresem pamięci;
- jak manipulować pojedynczymi bitami;
- jak komunikować się z urządzeniami sprzętowymi.

To nie oznacza, że każdy program w C musi być skomplikowany lub operować bezpośrednio na sprzęcie. Możesz napisać zwykły kalkulator, program tekstowy czy prostą aplikację konsolową.

Różnica polega na tym, że C daje Ci możliwość zejścia znacznie niżej, kiedy rzeczywiście tego potrzebujesz.

**Ważna myśl:** C nie ukrywa przed programistą tak wielu szczegółów działania komputera jak języki korzystające z rozbudowanych środowisk wykonawczych. Dzięki temu jest doskonałym narzędziem do nauki tego, co dzieje się pomiędzy napisanym kodem a fizycznym procesorem.

## **2. Historia języka C — dlaczego w ogóle powstał?**

Historia języka C jest mocno związana z rozwojem systemów operacyjnych i komputerów w latach 60. oraz 70. XX wieku.

W tamtym okresie programowanie wyglądało inaczej niż dzisiaj. Komputery miały znacznie bardziej ograniczone zasoby, pamięć była droga, procesory oferowały ograniczone możliwości, a programiści często musieli pracować bardzo blisko architektury konkretnej maszyny.

Jednym z najważniejszych języków wykorzystywanych w tamtym czasie był asembler (Assembly).

Asembler pozwalał programiście wydawać procesorowi bardzo konkretne polecenia. Można było kontrolować jego pracę na niskim poziomie, ale miało to swoją cenę.

Kod asemblerowy był:

- mocno związany z konkretną architekturą procesora;
- trudniejszy w utrzymaniu przy dużych projektach;
- bardziej czasochłonny w tworzeniu;
- mniej wygodny do przenoszenia pomiędzy różnymi komputerami.

Potrzebny był język, który zachowałby możliwość kontrolowania sprzętu, ale jednocześnie pozwalał pisać programy w bardziej uporządkowany i czytelny sposób.

### **2.1. Powstanie języka C**

Język C został opracowany przez **Dennisa Ritchiego** w Bell Laboratories, w pierwszej połowie lat 70. XX wieku. Prace nad nim były związane z rozwojem systemu operacyjnego UNIX.

C nie powstał jako kolejny język do pisania prostych aplikacji biurowych. Jego istotnym celem było tworzenie oprogramowania systemowego.

Ważnym poprzednikiem C był język B, opracowany przez Kena Thompsona. C rozwinął tę koncepcję, dodając między innymi bogatszy system typów danych i konstrukcje pozwalające wygodniej opisywać złożone operacje.

Jednym z najważniejszych wydarzeń w historii C było przepisanie dużej części systemu UNIX z asemblera na C.

Dlaczego było to tak istotne?

Wcześniej system operacyjny był mocno związany z konkretnym sprzętem. Przeniesienie go na inną architekturę wymagało dużej ilości pracy.

Dzięki C znacznie większa część systemu mogła być opisana w języku niezależnym od konkretnego procesora. Wystarczyło przygotować odpowiednie elementy zależne od sprzętu i kompilator dla nowej platformy.

To był jeden z fundamentów sukcesu języka C.

### **2.2. Standaryzacja języka**

Wraz z rosnącą popularnością C pojawił się problem: różne kompilatory zaczęły implementować język w nieco odmienny sposób.

Program napisany dla jednego środowiska nie zawsze zachowywał się identycznie w innym.

Dlatego potrzebny był wspólny standard.

Najważniejsze etapy rozwoju:

| Standard     | Rok  | Znaczenie                                                     |
| ------------ | ---- | ------------------------------------------------------------- |
| K&R C        | 1978 | Opis języka przedstawiony przez Kernighana i Ritchiego        |
| ANSI C / C89 | 1989 | Pierwsza szeroko przyjęta standaryzacja                       |
| C90          | 1990 | Międzynarodowy standard ISO                                   |
| C99          | 1999 | Między innymi nowe typy całkowite, deklaracje w pętlach i VLA |
| C11          | 2011 | Między innymi atomiki i obsługa wątków w standardzie          |
| C17          | 2018 | Głównie poprawki i doprecyzowania C11                         |
| C23          | 2024 | Kolejny duży etap rozwoju języka                              |

Standard określa, jakie konstrukcje języka powinien obsługiwać zgodny kompilator oraz jakie zachowanie powinien zapewniać program.

To ważne, ponieważ kiedy uczysz się C, nie uczysz się wyłącznie składni jednego kompilatora. Uczysz się języka posiadającego formalną specyfikację.

## **3. C jako język kompilowany — co dzieje się z kodem?**

C jest językiem kompilowanym.

Co to oznacza w praktyce?

Kiedy piszesz program, tworzysz plik źródłowy, na przykład:

`main.c`

Komputer nie wykonuje bezpośrednio tekstu, który widzisz w edytorze. Kod źródłowy musi zostać przetworzony do postaci zrozumiałej dla procesora.

Tym zajmuje się narzędzie zwane kompilatorem.

### **3.1. Przykład kodu źródłowego**

Załóżmy, że tworzysz bardzo prosty program:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

Dla człowieka kod jest stosunkowo łatwy do zrozumienia.

Widzimy funkcję `main`, wywołanie `printf` i zwrócenie wartości `0`.

Procesor nie rozumie jednak bezpośrednio takich konstrukcji jak:

- `int`;
- `return`;
- `printf`;
- `main`;
- nawiasy klamrowe;
- instrukcje warunkowe.

Są to elementy języka programowania, które muszą zostać przetłumaczone na instrukcje odpowiednie dla danej architektury.

### **3.2. Etapy kompilacji**

Proces tworzenia programu w C można podzielić na kilka etapów.

**Etap 1 — Preprocessing**

Preprocesor analizuje dyrektywy rozpoczynające się znakiem `#`.

Przykładowo:

```c
#include <stdio.h>
#define MAX_VALUE 100
```

Dyrektywa `#include` powoduje włączenie zawartości odpowiedniego nagłówka na etapie preprocessingu, a `#define` definiuje makro.

Preprocesor przygotowuje kod do dalszego przetwarzania.

**Etap 2 — Kompilacja**

Kompilator analizuje kod źródłowy, sprawdza jego poprawność i przekształca go do postaci pośredniej, a następnie zwykle do kodu asemblerowego.

Na tym etapie mogą wystąpić błędy składniowe, błędy typów czy inne problemy wykrywane przez kompilator.

**Etap 3 — Asemblacja**

Assembler przekształca kod asemblerowy w kod maszynowy zapisany w pliku obiektowym.

Przykładowe rozszerzenia plików obiektowych:

- `.o` — popularne w systemach Linux i Unix;
- `.obj` — popularne w środowisku Windows.

**Etap 4 — Linkowanie**

Linker łączy pliki obiektowe oraz potrzebne biblioteki.

Dlaczego jest to konieczne?

Wyobraź sobie, że Twój program wywołuje funkcję `printf`. Jej implementacja nie znajduje się w napisanym przez Ciebie pliku `main.c`.

Linker pomaga połączyć Twój kod z odpowiednią implementacją funkcji pochodzącą z biblioteki.

W rezultacie powstaje program wykonywalny.

**Etap 5 — Uruchomienie**

System operacyjny ładuje program do pamięci i rozpoczyna jego wykonywanie.

W przypadku typowego programu desktopowego odbywa się to pod kontrolą systemu operacyjnego. W przypadku firmware uruchomienie wygląda inaczej — program może zostać zapisany w pamięci Flash mikrokontrolera i wykonywać się bez tradycyjnego systemu operacyjnego.

### **3.3. Schemat całego procesu**

**Kod źródłowy**

main.c

**Preprocessing**

Rozwijanie dyrektyw i makr

**Kompilacja**

Analiza i generowanie kodu

**Asemblacja**

Pliki obiektowe .o / .obj

**Linkowanie**

Łączenie kodu i bibliotek

Wynik

**Program wykonywalny**

Warto wiedzieć, że w rzeczywistych narzędziach część tych etapów może być połączona i wykonywana automatycznie. Przykładowo GCC potrafi przeprowadzić cały proces jednym poleceniem.

```bash
gcc main.c -o program
```

Nie musisz więc ręcznie uruchamiać każdego narzędzia.

Ale zrozumienie tych etapów będzie później bardzo ważne. Kiedy zaczniesz pracować z wieloma plikami `.c`, plikami nagłówkowymi, bibliotekami i linkerem w projektach embedded, wiedza o tym, co dokładnie dzieje się podczas budowania programu, przestanie być teorią.

## **4. C a C++ — podobieństwo nie oznacza tego samego języka**

C i C++ są często wrzucane do jednego worka. Nie bez powodu: C++ wywodzi się historycznie z C, a oba języki mają wiele wspólnych elementów składniowych.

Jeżeli znasz podstawy jednego z nich, niektóre konstrukcje drugiego będą wyglądały znajomo.

Jednak C i C++ to dwa odrębne języki, posiadające różne modele programowania, funkcje językowe i standardowe biblioteki.

### **4.1. C — prostszy model języka**

C skupia się przede wszystkim na:

- funkcjach;
- typach podstawowych;
- strukturach;
- wskaźnikach;
- tablicach;
- operacjach na pamięci;
- modułowym organizowaniu kodu.

Nie ma w nim natywnego systemu klas i dziedziczenia znanego z C++.

Nie oznacza to, że w C nie można projektować dużych i dobrze zorganizowanych systemów. Można. Wykorzystuje się do tego między innymi struktury, funkcje, wskaźniki i odpowiednio zaprojektowane interfejsy modułów.

### **4.2. C++ — więcej mechanizmów abstrakcji**

C++ oferuje znacznie szerszy zestaw możliwości.

Przykładowo:

- klasy i obiekty;
- dziedziczenie;
- polimorfizm;
- przeciążanie funkcji;
- szablony;
- przeciążanie operatorów;
- wyjątki;
- mechanizmy zarządzania zasobami, takie jak RAII;
- rozbudowaną bibliotekę standardową.

Dzięki temu można budować bardzo zaawansowane abstrakcje i organizować duże systemy na wiele sposobów.

### **4.3. Przykład różnicy**

W C możesz zdefiniować strukturę:

```c
struct Player
{
    int health;
    int score;
};
```

Następnie możesz utworzyć zmienną i przypisać jej wartości:

```c
struct Player player;

player.health = 100;
player.score = 50;
```

W C++ możesz zrobić coś podobnego, ale dodatkowo możesz zdefiniować klasę zawierającą dane oraz funkcje operujące na tych danych:

```cpp
class Player
{
public:
    int health;
    int score;

    void takeDamage(int damage)
    {
        health -= damage;
    }
};
```

W C++ można więc bezpośrednio powiązać dane i operacje w ramach klasy.

W C podobny efekt można osiągnąć poprzez strukturę i osobne funkcje:

```c
struct Player
{
    int health;
    int score;
};

void player_take_damage(struct Player *player, int damage)
{
    player->health -= damage;
}
```

Zwróć uwagę na wskaźnik `struct Player *player`.

Funkcja otrzymuje adres struktury i może zmieniać jej zawartość. To przykład sposobu organizowania kodu w C bez klas.

### **4.4. Najważniejsze różnice**

| Cecha                       | C                         | C++                |
| --------------------------- | ------------------------- | ------------------ |
| Główny model                | Proceduralny              | Wieloparadygmatowy |
| Funkcje                     | Tak                       | Tak                |
| Struktury                   | Tak                       | Tak                |
| Klasy                       | Nie                       | Tak                |
| Dziedziczenie               | Nie                       | Tak                |
| Polimorfizm obiektowy       | Nie jako mechanizm języka | Tak                |
| Szablony                    | Nie                       | Tak                |
| Wskaźniki                   | Tak                       | Tak                |
| Ręczne zarządzanie pamięcią | Tak                       | Tak                |
| RAII                        | Nie jako mechanizm języka | Tak                |
| Biblioteka standardowa      | Biblioteka C              | Biblioteka C++     |

Ważna uwaga: C++ nie jest po prostu „C z dodatkowymi funkcjami”. Współczesny C++ ma własne zasady, których nie można automatycznie przenosić na C. Nie każdy poprawny program w C jest poprawnym programem w C++ i odwrotnie.

### **4.5. Dlaczego uczymy się C zamiast od razu C++?**

Ponieważ naszym celem jest również zrozumienie tego, co dzieje się pod warstwą abstrakcji.

C pozwoli nam dokładnie przepracować:

- reprezentację danych w pamięci;
- wskaźniki i adresy;
- alokację i zwalnianie pamięci;
- operacje bitowe;
- kompilację i linkowanie;
- współpracę kodu z architekturą procesora.

To fundamenty, które przydadzą się później również w C++.

Nie chodzi o to, że C jest zawsze lepszy od C++. Chodzi o to, że na potrzeby tej ścieżki nauki C daje nam bardzo dobry punkt wyjścia do poznawania systemów komputerowych od środka.

## **5. C a języki wysokiego poziomu**

Żeby dobrze zrozumieć miejsce języka C, warto porównać go z językami, które częściej spotyka się przy tworzeniu aplikacji internetowych, mobilnych czy biznesowych.

Przykładowo:

- Python;
- JavaScript;
- Java;
- C#;
- PHP.

Nie oznacza to, że wszystkie te języki działają identycznie. Różnią się sposobem wykonywania kodu, zarządzania pamięcią i organizacji środowiska uruchomieniowego.

Łączy je jednak to, że często zapewniają programiście więcej gotowych mechanizmów i abstrakcji niż C.

### **5.1. Co oznacza wysoki poziom abstrakcji?**

Wyobraź sobie, że chcesz przechować pewną wartość liczbową.

W Pythonie możesz napisać:

```python
value = 100
```

Nie musisz określać typu zmiennej w deklaracji. Python sam zarządza obiektem reprezentującym tę wartość.

W C musisz jawnie określić typ:

```c
int value = 100;
```

Tutaj deklarujesz zmienną typu `int`.

To istotna różnica.

W C typ danych jest częścią deklaracji i wpływa na sposób, w jaki kompilator interpretuje operacje na tej zmiennej.

Dodatkowo programista musi znacznie bardziej świadomie podchodzić do rozmiaru danych, ich reprezentacji i czasu życia.

### **5.2. Zarządzanie pamięcią**

W wielu językach wysokiego poziomu pamięć jest zarządzana automatycznie.

Przykładowo Python wykorzystuje mechanizmy zarządzania obiektami i automatycznego odzyskiwania pamięci.

W C masz znacznie większą kontrolę nad alokacją pamięci.

Możesz wykorzystać między innymi:

```c
malloc()
```

do dynamicznego przydzielenia pamięci oraz:

```c
free()
```

do jej zwolnienia.

Przykład:

```c
#include <stdlib.h>

int main(void)
{
    int *number = malloc(sizeof(int));

    if (number == NULL)
    {
        return 1;
    }

    *number = 100;

    free(number);

    return 0;
}
```

Nie musisz jeszcze rozumieć wszystkich szczegółów tego kodu. Do wskaźników i dynamicznej alokacji pamięci dojdziemy w kolejnych rozdziałach.

Na tym etapie ważne jest zrozumienie jednej rzeczy:

**W C programista bierze znacznie większą odpowiedzialność za poprawne zarządzanie pamięcią.**

Jeżeli przydzielisz pamięć i jej nie zwolnisz, możesz doprowadzić do wycieku pamięci.

Jeżeli zwolnisz ją dwa razy, możesz doprowadzić do poważnego błędu.

Jeżeli spróbujesz korzystać z pamięci po jej zwolnieniu, program może zachowywać się nieprzewidywalnie.

To właśnie dlatego nauka C wymaga zrozumienia nie tylko składni, ale również działania pamięci komputera.

### **5.3. Czy języki wysokiego poziomu są gorsze?**

Absolutnie nie.

Wysoki poziom abstrakcji jest ogromną zaletą, kiedy tworzysz aplikację internetową, system biznesowy, interfejs użytkownika czy usługę backendową.

Nie zawsze potrzebujesz wiedzieć, pod jakim adresem pamięci znajduje się dany obiekt.

Nie zawsze chcesz ręcznie zarządzać pamięcią.

Nie zawsze chcesz zajmować się szczegółami działania procesora.

Często ważniejsze jest szybkie dostarczenie funkcjonalności, czytelność kodu i bezpieczeństwo.

C jest przydatny wtedy, kiedy potrzebujesz większej kontroli nad sposobem działania programu i jego współpracą ze sprzętem.

## **6. Gdzie wykorzystuje się język C?**

Tutaj dochodzimy do jednej z najważniejszych części całej lekcji.

C nie jest językiem, który istnieje wyłącznie w podręcznikach, starych projektach czy przykładach akademickich.

Jest wykorzystywany w wielu obszarach współczesnej informatyki.

### **6.1. Systemy operacyjne**

Jednym z najbardziej znanych zastosowań C jest tworzenie systemów operacyjnych.

Przykładem jest jądro systemu Linux.

Jądro odpowiada między innymi za:

- zarządzanie procesami;
- zarządzanie pamięcią;
- komunikację ze sprzętem;
- obsługę urządzeń;
- system plików;
- mechanizmy bezpieczeństwa;
- udostępnianie interfejsów systemowych aplikacjom.

To oprogramowanie musi bardzo precyzyjnie współpracować z procesorem i pozostałymi elementami komputera.

C pozwala tworzyć takie mechanizmy z dużą kontrolą nad reprezentacją danych i sposobem wykonywania operacji.

Warto jednak wiedzieć, że współczesne systemy operacyjne mogą wykorzystywać również inne języki. Linux zawiera także kod asemblerowy, a jego rozwój obejmuje między innymi Rust.

### **6.2. Firmware i mikrokontrolery**

To obszar szczególnie istotny dla naszej dalszej nauki.

Firmware to oprogramowanie przeznaczone do działania w urządzeniach elektronicznych.

Może znajdować się między innymi w:

- sterownikach urządzeń;
- routerach;
- urządzeniach przemysłowych;
- sprzęcie medycznym;
- systemach samochodowych;
- urządzeniach IoT;
- mikrokontrolerach;
- urządzeniach pomiarowych.

Przykładowo mikrokontroler może sterować silnikiem, odczytywać temperaturę, obsługiwać przyciski i komunikować się z innymi układami.

Program napisany w C może odpowiadać za wszystkie te zadania.

Wyobraź sobie prosty system kontroli temperatury.

Mikrokontroler:

1. Odczytuje wartość z czujnika.
2. Przetwarza otrzymane dane.
3. Porównuje temperaturę z wartością zadaną.
4. Podejmuje decyzję o uruchomieniu wentylatora.
5. Steruje wyjściem PWM.
6. Przesyła informacje diagnostyczne przez UART.

To już nie jest zwykły program konsolowy. Kod musi współpracować z fizycznym urządzeniem.

I właśnie tutaj C odgrywa bardzo ważną rolę.

### **6.3. Sterowniki urządzeń**

Sterownik urządzenia, czyli _device driver_, to oprogramowanie umożliwiające systemowi operacyjnemu komunikację z określonym sprzętem.

Przykładowo sterownik może obsługiwać:

- kartę sieciową;
- kontroler USB;
- urządzenie audio;
- kontroler dysku;
- urządzenie PCIe;
- określony układ elektroniczny.

Sterowniki często wymagają pracy na niskim poziomie, dostępu do rejestrów urządzenia, obsługi przerwań i synchronizacji.

C jest tutaj bardzo często wykorzystywany.

### **6.4. Biblioteki systemowe**

Biblioteki są gotowymi zbiorami funkcji i mechanizmów, które można wykorzystać w innych programach.

Przykłady obszarów, w których C odgrywa ważną rolę:

- operacje na plikach;
- obsługa pamięci;
- komunikacja sieciowa;
- przetwarzanie danych;
- kryptografia;
- kompresja;
- obsługa formatów plików.

Jednym z najbardziej znanych przykładów jest biblioteka standardowa C.

To dzięki niej możesz korzystać między innymi z funkcji:

```c
printf()
strlen()
malloc()
free()
fopen()
fclose()
```

Nie musisz samodzielnie implementować wszystkiego od zera.

### **6.5. Narzędzia systemowe**

C jest wykorzystywany również przy tworzeniu programów, które stanowią część infrastruktury informatycznej.

Przykłady:

- kompilatory;
- interpretery;
- narzędzia diagnostyczne;
- narzędzia do analizy pamięci;
- narzędzia sieciowe;
- systemy monitorowania;
- narzędzia do przetwarzania danych.

Warto pamiętać, że wiele popularnych narzędzi systemowych ma długą historię związaną z językiem C.

## **7. Zalety języka C**

C przetrwał dziesięciolecia nie bez powodu.

Mimo rozwoju wielu nowoczesnych języków nadal ma zastosowania, w których jego charakterystyka jest szczególnie cenna.

### **7.1. Wydajność**

C pozwala tworzyć programy, które mogą działać bardzo wydajnie.

Kompilator przekształca kod źródłowy do instrukcji odpowiednich dla konkretnej architektury procesora.

Nie ma konieczności uruchamiania całego programu w typowym interpreterze języka wysokiego poziomu.

Oczywiście sam fakt użycia C nie gwarantuje wysokiej wydajności. Źle napisany program w C może działać wolno, a dobrze zoptymalizowany program w innym języku może być bardzo szybki.

C daje jednak narzędzia pozwalające precyzyjnie kontrolować wiele aspektów działania programu.

### **7.2. Kontrola nad pamięcią**

Możesz decydować, jak i kiedy przydzielana jest pamięć.

Masz możliwość pracy z adresami, wskaźnikami, strukturami danych oraz ręcznego zarządzania dynamiczną alokacją.

W systemach embedded jest to szczególnie ważne, ponieważ urządzenia często mają ograniczoną ilość RAM.

Jeżeli mikrokontroler dysponuje zaledwie kilkudziesięcioma kilobajtami pamięci, każda decyzja dotycząca jej wykorzystania może mieć znaczenie.

### **7.3. Bliskość sprzętu**

C pozwala wykonywać operacje, które mają bezpośredni związek z architekturą urządzenia.

Przykładowo można:

- manipulować pojedynczymi bitami;
- pracować na rejestrach sprzętowych;
- odczytywać i zapisywać wartości pod określonymi adresami;
- implementować obsługę urządzeń;
- tworzyć niskopoziomowe mechanizmy komunikacyjne.

To jedna z najważniejszych cech C w kontekście embedded.

### **7.4. Dostępność kompilatorów**

C jest obsługiwany przez wiele kompilatorów i platform.

Przykładowe narzędzia:

- GCC;
- Clang;
- Microsoft Visual C (MSVC);
- arm-none-eabi-gcc;
- kompilatory dostarczane przez producentów mikrokontrolerów.

Dzięki temu możesz pisać kod dla różnych architektur i środowisk.

### **7.5. Rozbudowany ekosystem**

C ma ogromną bazę istniejącego kodu, bibliotek, narzędzi i dokumentacji.

Wiele systemów, urządzeń i projektów rozwijanych przez lata nadal wykorzystuje C.

To oznacza, że ucząc się tego języka, zdobywasz wiedzę przydatną nie tylko do tworzenia nowych projektów, ale również do rozumienia i utrzymywania istniejącego oprogramowania.

## **8. Ograniczenia języka C — kontrola oznacza odpowiedzialność**

Nie można jednak przedstawiać C jako języka idealnego.

Jego największe zalety wiążą się jednocześnie z pewnymi zagrożeniami.

### **8.1. Brak automatycznego zarządzania pamięcią**

C nie zapewnia automatycznego garbage collectora.

Programista musi odpowiedzialnie zarządzać pamięcią dynamiczną.

Błędy mogą prowadzić do:

- wycieków pamięci;
- używania zwolnionej pamięci;
- podwójnego zwalniania pamięci;
- uszkodzenia danych;
- trudnych do odtworzenia awarii.

W systemach embedded takie błędy mogą być szczególnie problematyczne, ponieważ urządzenie może pracować przez wiele dni, miesięcy, a nawet lat bez restartu.

### **8.2. Wskaźniki mogą być niebezpieczne**

Wskaźniki są jednym z najważniejszych mechanizmów języka C.

Pozwalają pracować z adresami pamięci i przekazywać dane bez konieczności ich kopiowania.

Jednocześnie błędne użycie wskaźników może prowadzić do poważnych problemów.

Przykładowo:

- odwołanie do nieprawidłowego adresu;
- odczyt poza granicami tablicy;
- dereferencja nieprawidłowego wskaźnika;
- wykorzystanie wskaźnika do obiektu, którego czas życia już się zakończył.

Nie oznacza to, że wskaźniki są złe. Oznacza to, że musimy dokładnie rozumieć, jak działają.

### **8.3. Brak wielu wysokopoziomowych mechanizmów**

C nie posiada natywnych klas, wyjątków, szablonów ani automatycznego zarządzania pamięcią w stylu języków oferujących garbage collection.

Wiele mechanizmów, które w innych językach dostajesz jako gotowe rozwiązania, musisz tutaj zorganizować samodzielnie.

Wymaga to większej dyscypliny projektowej.

### **8.4. Łatwo popełnić błędy trudne do wykrycia**

C daje dużą swobodę, ale nie chroni programisty przed wszystkimi niebezpiecznymi operacjami.

Niektóre błędy nie muszą zostać wykryte podczas kompilacji.

Program może się skompilować, uruchomić, a następnie zachowywać nieprawidłowo.

Co więcej, część niepoprawnych operacji prowadzi do tak zwanego _undefined behavior_, czyli niezdefiniowanego zachowania.

Oznacza to, że standard C nie określa, jaki rezultat musi wystąpić. Program nie może polegać na tym, że na danej maszynie błąd zawsze da ten sam wynik.

Dlatego w dalszej nauce będziemy zwracać szczególną uwagę na poprawność operacji na pamięci, typach i wskaźnikach.

## **9. Co oznacza przenośność kodu C?**

To jedno z najważniejszych pojęć w całej lekcji.

Przenośność, czyli _portability_, oznacza możliwość wykorzystania tego samego kodu źródłowego w różnych środowiskach, platformach lub architekturach bez konieczności przepisywania całego programu.

Wyobraź sobie, że napisałeś program w C na komputerze z procesorem x86-64 i systemem Linux.

Następnie chcesz uruchomić podobny program na komputerze z systemem Windows albo na urządzeniu z procesorem ARM.

Jeżeli kod został napisany zgodnie ze standardem C i nie wykorzystuje elementów zależnych od konkretnej platformy, często można go ponownie skompilować dla nowego środowiska.

To właśnie jest jedna z największych zalet C.

### **9.1. Kod źródłowy a kod maszynowy**

Musisz jednak rozróżnić dwie rzeczy:

**Kod źródłowy** — tekst programu napisany przez programistę.

**Kod maszynowy** — instrukcje przeznaczone dla konkretnej architektury procesora.

Kod źródłowy może być przenośny, ale gotowy plik wykonywalny zazwyczaj nie jest uniwersalny.

Przykładowo program skompilowany dla procesora x86-64 nie staje się automatycznie programem dla ARM.

Dlaczego?

Ponieważ różne architektury mają inne zestawy instrukcji, konwencje wywołań i często inne formaty plików wykonywalnych.

Dlatego dla nowej platformy potrzebujesz odpowiedniego kompilatora i procesu budowania.

### **9.2. Przenośność nie oznacza identycznego zachowania na każdym sprzęcie**

To bardzo ważne.

Standard C nie gwarantuje, że każdy typ danych będzie miał identyczny rozmiar na każdej platformie.

Przykładowo typ `int` może mieć różny rozmiar w zależności od implementacji.

Dlatego nie powinieneś zakładać, że:

```c
sizeof(int) == 4
```

zawsze będzie prawdą.

W wielu popularnych środowiskach `int` ma 4 bajty, ale język nie wymaga tego bezwzględnie.

Jeżeli potrzebujesz dokładnie określonego rozmiaru, możesz wykorzystać typy z nagłówka:

```c
#include <stdint.h>
```

Na przykład:

```c
uint8_t
uint16_t
uint32_t
uint64_t
```

Typy te są szczególnie przydatne w programowaniu systemowym i embedded, gdzie precyzyjna szerokość danych często ma bezpośrednie znaczenie.

Oczywiście typy o dokładnej szerokości są dostępne wtedy, gdy implementacja platformy je zapewnia.

### **9.3. Co może ograniczyć przenośność?**

Kod może być zgodny ze składnią C, ale nadal zależny od konkretnej platformy.

Przykłady:

- korzystanie z funkcji dostępnych wyłącznie w jednym systemie operacyjnym;
- bezpośredni dostęp do rejestrów określonego mikrokontrolera;
- założenie, że określony typ ma konkretny rozmiar;
- wykorzystanie specyficznych rozszerzeń kompilatora;
- zależność od konkretnego formatu pliku;
- założenie dotyczące kolejności bajtów w pamięci, czyli endianowości.

Przykładowo kod korzystający z rejestrów mikrokontrolera STM32 nie będzie automatycznie działał na mikrokontrolerze AVR.

Oba urządzenia mogą obsługiwać język C, ale mają zupełnie inną architekturę sprzętową.

### **9.4. Przykład przenośnego kodu**

Rozważmy prostą funkcję:

```c
int add(int a, int b)
{
    return a + b;
}
```

Nie korzysta ona z systemu operacyjnego, konkretnego procesora ani specjalnego sprzętu.

Możesz wykorzystać ją w wielu projektach i skompilować dla różnych platform.

To przykład kodu, który jest bardzo łatwy do przeniesienia.

Teraz wyobraź sobie kod, który zapisuje wartość do konkretnego rejestru mikrokontrolera.

Taki kod będzie zależny od architektury urządzenia i jego dokumentacji technicznej.

**Wniosek:** przenośność C nie oznacza, że każdy program napisany w tym języku będzie działał wszędzie. Oznacza, że język i jego standard dają możliwość tworzenia kodu, który można stosunkowo łatwo przenosić między różnymi platformami.

## **10. Dlaczego C jest tak ważny w Embedded Systems?**

Na koniec połączmy wszystkie informacje z głównym kierunkiem naszej nauki.

W przyszłości będziemy pracować z mikrokontrolerami, pamięcią, magistralami komunikacyjnymi, rejestrami, przerwaniami i systemami czasu rzeczywistego.

Dlaczego C pasuje do tego świata?

Ponieważ pozwala opisywać operacje wykonywane przez sprzęt bez konieczności korzystania z bardzo rozbudowanego środowiska uruchomieniowego.

W przypadku wielu mikrokontrolerów program może być skompilowany do postaci firmware, zapisany w pamięci Flash i wykonywany bezpośrednio przez procesor.

Nie potrzebujesz do tego tradycyjnego systemu operacyjnego ani interpretera.

### **Przykład: sterowanie diodą LED**

Wyobraź sobie mikrokontroler, do którego podłączona jest dioda LED.

Chcesz napisać program, który ją włącza.

Z perspektywy użytkownika zadanie jest banalne: dioda ma świecić.

Ale z perspektywy mikrokontrolera trzeba:

1. Znać port GPIO, do którego podłączono diodę.
2. Skonfigurować odpowiedni pin jako wyjście.
3. Ustawić odpowiedni rejestr sprzętowy.
4. Zmienić stan wyjścia cyfrowego.
5. Doprowadzić do pojawienia się odpowiedniego poziomu napięcia na pinie.

Właśnie w tym miejscu zaczyna się prawdziwe programowanie embedded.

Nie wystarczy już napisać funkcji, która wyświetla tekst na ekranie. Musisz zrozumieć, jak program komunikuje się z konkretnym elementem elektroniki.

I to jest kierunek, w którym będziemy stopniowo zmierzać.

# **11. Podsumowanie lekcji**

Język C to język programowania ogólnego przeznaczenia, który powstał z myślą o tworzeniu wydajnego i stosunkowo przenośnego oprogramowania systemowego.

Jego najważniejsze cechy to:

- kompilowany model wykonywania;
- możliwość bezpośredniej pracy z pamięcią;
- wskaźniki i operacje niskopoziomowe;
- niewielka liczba obowiązkowych abstrakcji;
- duża kontrola nad sposobem działania programu;
- szeroka dostępność kompilatorów;
- możliwość wykorzystania w wielu architekturach sprzętowych.

C jest wykorzystywany w systemach operacyjnych, sterownikach, firmware, bibliotekach, narzędziach systemowych i urządzeniach embedded.

Nie jest językiem idealnym. Wymaga od programisty odpowiedzialności za pamięć, poprawność operacji i organizację kodu.

Właśnie dlatego jego nauka jest tak wartościowa.

Jeżeli dobrze opanujesz C, zaczniesz rozumieć nie tylko to, jak pisać programy, ale również to, jak komputer wykonuje instrukcje, przechowuje dane i komunikuje się ze sprzętem.

To wiedza, która będzie nam potrzebna w kolejnych etapach.

# **12. Sprawdź, czy rozumiesz materiał**

Nie chcę, żebyś tylko przeczytał ten rozdział i przeszedł dalej. Ważne jest, żebyś potrafił własnymi słowami wyjaśnić najważniejsze zagadnienia.

**Mini-test — 6 pytań**

0/6 odpowiedzi

**1. Kto opracował język C i z jakim systemem operacyjnym jego rozwój był mocno związany?**

Dennis Ritchie — UNIX

Linus Torvalds — Linux

James Gosling — Java

**2. Co oznacza, że C jest językiem kompilowanym?**

Kod jest wykonywany bezpośrednio jako tekst

Kod źródłowy jest przekształcany przez narzędzia do postaci wykonywalnej

Każda instrukcja wymaga połączenia z internetem

**3. Jaka jest podstawowa różnica między C a C++?**

To dokładnie ten sam język

C++ nie obsługuje wskaźników

C++ oferuje dodatkowe mechanizmy, takie jak klasy, dziedziczenie i szablony

**4. Dlaczego C jest popularny w embedded?**

Pozwala kontrolować pamięć i współpracować ze sprzętem

Zawsze automatycznie zarządza pamięcią

Nie wymaga kompilatora

**5. Czy plik wykonywalny skompilowany dla x86-64 będzie automatycznie działał na ARM?**

Tak, każdy plik C działa wszędzie

Nie, zwykle trzeba go ponownie skompilować dla docelowej architektury

Tak, jeśli ma rozszerzenie .exe

**6. Co oznacza przenośność kodu C?**

Możliwość łatwego wykorzystania kodu na różnych platformach

Możliwość uruchamiania programu bez pamięci

Automatyczne tłumaczenie programu na dowolny język

## **13. Zadanie do samodzielnego przemyślenia**

Wyobraź sobie, że masz stworzyć program działający na mikrokontrolerze, który odczytuje temperaturę, steruje wentylatorem i przesyła dane do komputera.

Odpowiedz własnymi słowami:

1. Dlaczego C może być dobrym wyborem do stworzenia takiego programu?
2. Dlaczego zwykły program napisany dla Windows nie będzie automatycznie działał na mikrokontrolerze?
3. Dlaczego w takim urządzeniu ważne jest świadome zarządzanie pamięcią?
4. Co musiałbyś poznać oprócz samego języka C, aby napisać taki firmware?

Nie musisz jeszcze znać wszystkich odpowiedzi technicznych. Chodzi o to, żebyś zaczął myśleć o programowaniu jako o czymś więcej niż pisaniu instrukcji w edytorze.

# 1.2. Narzędzia — środowisko pracy programisty C

### **Co zawiera lekcja?**

- GCC — działanie, opcje kompilacji i ostrzeżenia.
- Clang i LLVM — różnice oraz narzędzia ekosystemu.
- Kompilatory producentów mikrokontrolerów: STM32, Microchip, NXP, Texas Instruments.
- Toolchain, host, target i cross-compilation.
- Edytory, IDE, VS Code i language server.
- Terminal — podstawowe polecenia Windows i Linux.
- Instalacja GCC na Windows (MSYS2), Linux i macOS.
- Zmienne środowiskowe oraz `PATH`.
- Pierwsza kompilacja programu z terminala.
- Debug build i Release build.
- Wprowadzenie do systemów budowania, ELF, HEX, BIN i linker script.
- Ćwiczenia praktyczne, słownik pojęć i mini-test z odpowiedziami.

# 1.2. Narzędzia — środowisko pracy programisty C

> **Cel lekcji:** po przeczytaniu tego rozdziału powinieneś rozumieć, z jakich narzędzi korzysta programista C, czym różnią się GCC, Clang i kompilatory producentów mikrokontrolerów, jak przygotować środowisko pracy oraz jak zbudować program w konfiguracji Debug i Release.

---

## Spis treści

1. [Dlaczego narzędzia są ważne?](#1-dlaczego-narzędzia-są-ważne)
2. [Czym jest toolchain?](#2-czym-jest-toolchain)
3. [GCC — GNU Compiler Collection](#3-gcc--gnu-compiler-collection)
4. [Clang i LLVM](#4-clang-i-llvm)
5. [GCC a Clang — porównanie](#5-gcc-a-clang--porównanie)
6. [Kompilatory producentów mikrokontrolerów](#6-kompilatory-producentów-mikrokontrolerów)
7. [Edytor tekstu a IDE](#7-edytor-tekstu-a-ide)
8. [Terminal — podstawowe pojęcia i polecenia](#8-terminal--podstawowe-pojęcia-i-polecenia)
9. [Instalacja toolchaina](#9-instalacja-toolchaina)
10. [Zmienne środowiskowe i PATH](#10-zmienne-środowiskowe-i-path)
11. [Pierwszy program C z terminala](#11-pierwszy-program-c-z-terminala)
12. [Debug build i Release build](#12-debug-build-i-release-build)
13. [Typowy przepływ pracy](#13-typowy-przepływ-pracy)
14. [Najczęstsze problemy początkujących](#14-najczęstsze-problemy-początkujących)
15. [Co warto zapamiętać?](#15-co-warto-zapamiętać)
16. [Słownik pojęć](#16-słownik-pojęć)
17. [Ćwiczenia praktyczne](#17-ćwiczenia-praktyczne)
18. [Mini-test](#18-mini-test)

---

## 1. Dlaczego narzędzia są ważne?

W poprzednim rozdziale poznaliśmy język C: jego przeznaczenie, historię, właściwości i zastosowania. Teraz przechodzimy od samego języka do środowiska, w którym będziemy pisać, kompilować, uruchamiać i diagnozować programy.

Sam język C nie jest aplikacją, którą można po prostu uruchomić. Plik zawierający kod źródłowy, na przykład `main.c`, jest tekstem zapisanym zgodnie ze składnią C. Procesor nie wykonuje bezpośrednio takiego tekstu. Potrzebujemy narzędzi, które przekształcą kod źródłowy w program możliwy do uruchomienia na konkretnej platformie.

Do pracy będziemy potrzebować między innymi:

- **edytora** — miejsca, w którym piszemy kod;
- **kompilatora** — programu tłumaczącego kod C na kod odpowiedni dla docelowej platformy;
- **linkera** — narzędzia łączącego pliki obiektowe i biblioteki;
- **debuggera** — narzędzia pozwalającego wykonywać program krok po kroku i badać jego stan;
- **terminala** — sposobu uruchamiania narzędzi za pomocą poleceń;
- **systemu budowania** — narzędzia automatyzującego kompilację większych projektów.

Na początku nie musisz znać wszystkich tych narzędzi na pamięć. Ważne jest, żeby rozumieć, do czego służą i jak współpracują.

### 1.1. Kod źródłowy to nie gotowy program

Wyobraź sobie plik:

```c
#include <stdio.h>

int main(void)
{
    printf("Witaj w C!\n");
    return 0;
}
```

To kod źródłowy. Zapisujemy go zwykle w pliku z rozszerzeniem `.c`, na przykład `main.c`.

Kompilator i pozostałe elementy toolchaina przetwarzają ten plik. Wynikiem może być plik wykonywalny, taki jak `program.exe` w Windows albo `program` w systemach Linux.

Schemat wygląda w uproszczeniu tak:

```text
main.c
  |
  v
preprocesor
  |
  v
kompilator
  |
  v
assembler
  |
  v
plik obiektowy
  |
  v
linker + biblioteki
  |
  v
program wykonywalny
```

W praktyce kompilator często uruchamia poszczególne etapy za nas. Nie musimy ręcznie wywoływać preprocesora, assemblera i linkera przy każdym małym programie.

Szczegółowy przebieg kompilacji omówimy dokładniej w dalszych lekcjach. Na tym etapie wystarczy rozumieć, że **kompilator jest częścią większego procesu budowania programu**.

### 1.2. Dlaczego nie wystarczy sam edytor?

Edytor może kolorować składnię, podpowiadać nazwy funkcji i pomagać w porządkowaniu kodu. Nie oznacza to jednak, że potrafi samodzielnie zamienić kod C na program wykonywalny.

Przykładowo możesz napisać poprawny plik `main.c` w zwykłym Notatniku. Jeżeli nie masz zainstalowanego kompilatora, nie zbudujesz z niego programu.

Z drugiej strony możesz mieć zainstalowany GCC, ale nie mieć wygodnego edytora. Wtedy nadal da się pisać kod, choć praca będzie mniej komfortowa.

**Edytor i kompilator rozwiązują różne problemy.** IDE może integrować wiele narzędzi w jednym środowisku, ale pod spodem nadal korzysta z kompilatora, linkera i debuggera.

---

## 2. Czym jest toolchain?

Słowo _toolchain_ oznacza zestaw współpracujących narzędzi wykorzystywanych do tworzenia programu.

W przypadku C typowy toolchain może zawierać:

| Element              | Do czego służy?                                                                |
| -------------------- | ------------------------------------------------------------------------------ |
| Preprocesor          | Obsługuje dyrektywy takie jak `#include` i `#define`.                          |
| Kompilator           | Analizuje kod C i tłumaczy go na kod pośredni lub asembler.                    |
| Assembler            | Zamienia kod asemblera na kod obiektowy.                                       |
| Linker               | Łączy pliki obiektowe i biblioteki w wynikowy program.                         |
| Biblioteki           | Udostępniają gotowe funkcje i elementy środowiska uruchomieniowego.            |
| Debugger             | Pozwala kontrolować wykonanie programu i badać jego stan.                      |
| Narzędzia pomocnicze | Mogą obejmować analizatory, narzędzia do archiwizacji bibliotek i diagnostyki. |

Nie każdy pakiet nazywa te elementy identycznie i nie każdy instaluje je w ten sam sposób.

### 2.1. Kompilator a toolchain

To ważne rozróżnienie:

- **Kompilator** jest konkretnym narzędziem tłumaczącym kod.
- **Toolchain** jest zestawem narzędzi potrzebnych do zbudowania programu dla określonej platformy.

GCC może być częścią toolchaina dla komputera x86-64, ale może też występować w wersji przeznaczonej do kompilowania programów dla procesorów ARM.

W embedded ta różnica jest szczególnie istotna. Możesz pisać program na komputerze z Windows, ale kompilować go dla mikrokontrolera, który ma zupełnie inną architekturę procesora.

### 2.2. Host i target

W dokumentacji narzędzi często spotkasz dwa pojęcia:

- **Host** — komputer, na którym uruchamiasz kompilator.
- **Target** — platforma, dla której powstaje program.

Przykład:

```text
Host:
  komputer z Windows 11, procesor x86-64

Target:
  mikrokontroler ARM Cortex-M4
```

Kompilator uruchamia się na komputerze, ale generuje kod przeznaczony dla mikrokontrolera.

Taki kompilator nazywamy często **cross-compilerem**, czyli kompilatorem skrośnym.

### 2.3. Natywny kompilator i cross-compiler

Kompilator natywny zwykle tworzy program dla platformy, na której sam działa.

Przykład:

```text
Windows x86-64
    |
    v
kompilator GCC dla Windows
    |
    v
program dla Windows x86-64
```

Cross-compiler działa na jednej platformie, a generuje kod dla innej:

```text
Windows x86-64
    |
    v
arm-none-eabi-gcc
    |
    v
program dla mikrokontrolera ARM Cortex-M
```

Nazwa `arm-none-eabi-gcc` jest przykładem często spotykanego kompilatora z rodziny GNU Arm Embedded Toolchain. Konkretna konfiguracja zależy od architektury i środowiska uruchomieniowego.

### 2.4. Dlaczego w embedded potrzebujemy specjalnego toolchaina?

Zwykły program komputerowy korzysta z usług systemu operacyjnego. Może na przykład poprosić system o otwarcie pliku, utworzenie procesu lub dostęp do urządzenia.

Mikrokontroler często uruchamia firmware bez klasycznego systemu operacyjnego. Program może zaczynać działanie po resecie układu, konfigurować zegary, pamięć i peryferia, a następnie sterować urządzeniem.

Toolchain dla mikrokontrolera musi więc uwzględniać między innymi:

- architekturę procesora;
- zestaw instrukcji;
- model pamięci;
- format pliku wynikowego;
- sposób uruchomienia programu;
- pliki startowe i skrypt linkera;
- biblioteki odpowiednie dla danej platformy.

To jeden z powodów, dla których kompilowanie firmware'u jest bardziej zależne od konkretnego sprzętu niż budowanie prostego programu konsolowego.

---

## 3. GCC — GNU Compiler Collection

<https://gcc.gnu.org/>

> **GCC** oznacza _GNU Compiler Collection_. Jest to rozbudowany zestaw kompilatorów rozwijany w ramach projektu **GNU** (_GNU's Not Unix_) – inicjatywy tworzącej wolne oprogramowanie, w tym narzędzia programistyczne i komponenty systemu operacyjnego.

GCC obsługuje wiele języków, między innymi:

- C;
- C++;
- Objective-C;
- Fortran;
- Ada;
- Go;
- D.

W naszej nauce najważniejszy będzie kompilator języka C, uruchamiany zwykle poleceniem `gcc`.

### 3.1. Dlaczego GCC jest tak popularny?

GCC jest jednym z najważniejszych kompilatorów w świecie systemów operacyjnych, narzędzi programistycznych i embedded.

Jego istotne cechy:

1. Jest dostępny na wiele platform.
2. Obsługuje liczne architektury procesorów.
3. Ma rozbudowane możliwości optymalizacji.
4. Jest używany w wielu projektach open source.
5. Może być wykorzystywany do tworzenia oprogramowania dla mikrokontrolerów.
6. Udostępnia wiele opcji diagnostycznych i kontrolujących proces kompilacji.

GCC nie jest ograniczony do tworzenia programów na komputer, na którym go uruchomiono. Odpowiednio skonfigurowane wersje pozwalają budować programy dla innych architektur.

### 3.2. Polecenie gcc

Najprostsze użycie:

```bash
gcc main.c -o program
```

Znaczenie:

- `gcc` — uruchom kompilator;
- `main.c` — plik źródłowy;
- `-o program` — nazwij wynikowy plik `program`.

W systemie Windows wynik może mieć nazwę `program.exe`. W systemach Linux zwykle będzie to plik `program`.

Uruchomienie w Linux:

```bash
./program
```

Uruchomienie w PowerShell:

```powershell
.\program.exe
```

### 3.3. Przydatne opcje GCC

Nie musisz od razu zapamiętywać wszystkich opcji. Warto jednak rozumieć najczęściej używane.

| Opcja        | Znaczenie                                                                    |
| ------------ | ---------------------------------------------------------------------------- |
| `-o nazwa`   | Określa nazwę pliku wynikowego.                                              |
| `-Wall`      | Włącza wiele przydatnych ostrzeżeń.                                          |
| `-Wextra`    | Włącza dodatkowe ostrzeżenia.                                                |
| `-Wpedantic` | Zgłasza wybrane problemy związane ze zgodnością ze standardem.               |
| `-std=c17`   | Wybiera standard języka C17.                                                 |
| `-g`         | Dodaje informacje debugowania do wyniku.                                     |
| `-O0`        | Wyłącza optymalizację kodu.                                                  |
| `-O1`        | Włącza podstawowy poziom optymalizacji.                                      |
| `-O2`        | Włącza szerszy zestaw optymalizacji.                                         |
| `-O3`        | Włącza agresywniejszy zestaw optymalizacji.                                  |
| `-c`         | Kompiluje plik do pliku obiektowego bez linkowania programu.                 |
| `-Iścieżka`  | Dodaje katalog do wyszukiwania plików nagłówkowych.                          |
| `-Lścieżka`  | Dodaje katalog do wyszukiwania bibliotek.                                    |
| `-l nazwa`   | Wskazuje bibliotekę do połączenia; w praktyce zapisuje się zwykle np. `-lm`. |

Przykładowa kompilacja z ostrzeżeniami i standardem C17:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

Dlaczego włączamy ostrzeżenia?

Kompilator może zaakceptować kod, który jest formalnie poprawny składniowo, ale prawdopodobnie zawiera błąd logiczny lub niebezpieczną konstrukcję.

Przykład:

```c
#include <stdio.h>

int main(void)
{
    int temperature = 25;

    if (temperature = 30)
    {
        printf("Temperatura wynosi 30.\n");
    }

    return 0;
}
```

W warunku użyto przypisania `=`, a nie porównania `==`. Kompilator może zgłosić ostrzeżenie, że wynik przypisania został użyty jako warunek.

Ostrzeżenia nie zastępują myślenia programisty, ale pomagają wcześniej wykrywać problemy.

### 3.4. GCC nie oznacza jednego konkretnego środowiska

GCC może być dostarczany w różnych pakietach i konfiguracjach.

Przykładowo:

- na Linuxie może pochodzić z menedżera pakietów dystrybucji;
- na Windows może być częścią środowiska MSYS2/MinGW-w64;
- dla mikrokontrolerów może być częścią toolchaina ARM lub pakietu producenta.

Samo polecenie `gcc` nie mówi jeszcze, dla jakiej platformy powstanie program. Znaczenie ma konkretna kompilacja GCC i jej konfiguracja.

### 3.5. Sprawdzanie wersji i konfiguracji

W terminalu:

```bash
gcc --version
```

Aby sprawdzić, dla jakiej platformy skonfigurowano kompilator:

```bash
gcc -dumpmachine
```

Wynik zależy od instalacji. Może zawierać oznaczenie architektury, systemu i środowiska ABI.

Warto również sprawdzić, skąd system uruchamia kompilator.

Linux:

```bash
which gcc
```

Windows PowerShell:

```powershell
Get-Command gcc
```

Jeżeli polecenie nie zostanie znalezione, prawdopodobnie kompilator nie jest zainstalowany albo jego katalog nie znajduje się w `PATH`.

---

## 4. Clang i LLVM

<https://clang.llvm.org/>  
<https://llvm.org/>

**Clang** jest kompilatorem obsługującym między innymi języki C, C++ i Objective-C. Jest częścią ekosystemu **LLVM**.

Warto od razu rozdzielić te nazwy:

- **Clang** — kompilator, z którego korzystamy między innymi poleceniem `clang`;
- **LLVM** — szersza infrastruktura kompilatorowa i zestaw narzędzi, na których opiera się Clang oraz inne projekty.

LLVM dostarcza między innymi reprezentację pośrednią kodu, narzędzia optymalizacyjne i komponenty do generowania kodu dla różnych architektur.

### 4.1. Czym Clang różni się od GCC?

Clang i GCC potrafią kompilować język C, ale nie są tym samym programem.

Clang jest często ceniony za:

- czytelne komunikaty o błędach;
- dobrą integrację z narzędziami LLVM;
- obsługę wielu platform;
- narzędzia do analizy kodu;
- wygodną integrację z edytorami i IDE.

GCC ma bardzo szerokie zastosowanie, dojrzały ekosystem i silną pozycję w wielu środowiskach systemowych oraz embedded.

Nie należy zakładać, że jeden kompilator zawsze generuje szybszy kod. Wynik zależy od programu, architektury, opcji, wersji kompilatora i bibliotek.

### 4.2. Podstawowe użycie Clang

Przykład:

```bash
clang main.c -o program
```

Z ostrzeżeniami i wybranym standardem:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

Sprawdzenie wersji:

```bash
clang --version
```

Warto zauważyć, że podstawowe polecenia Clang są bardzo podobne do poleceń GCC. Dzięki temu łatwiej przełączać się między tymi kompilatorami.

### 4.3. LLVM to nie tylko kompilator

Ekosystem LLVM obejmuje więcej narzędzi niż sam Clang. Możesz spotkać między innymi:

- `clang` — kompilator C/C++;
- `clang++` — kompilator C++;
- `lld` — linker;
- `llvm-ar` — narzędzie do obsługi archiwów bibliotek;
- `llvm-objdump` — narzędzie do analizy plików obiektowych i kodu maszynowego;
- `llvm-readobj` — narzędzie do odczytu informacji o plikach obiektowych;
- `clang-format` — narzędzie do automatycznego formatowania kodu;
- `clang-tidy` — narzędzie do statycznej analizy kodu.

Nie wszystkie będą potrzebne na początku. Warto jednak wiedzieć, że współczesny ekosystem kompilatorów to znacznie więcej niż jedno polecenie.

### 4.4. Analiza kodu a kompilowanie

Kompilator sprawdza kod podczas budowania programu, ale istnieją również narzędzia, które analizują go pod kątem potencjalnych błędów i problemów jakościowych.

Przykładowo:

- `clang-tidy` może wskazywać podejrzane konstrukcje i sugerować poprawki;
- analizatory statyczne mogą wykrywać wybrane błędy bez uruchamiania programu;
- `clang-format` może ujednolicić formatowanie kodu.

Analiza statyczna nie gwarantuje braku błędów. Jest dodatkową warstwą kontroli.

---

## 5. GCC a Clang — porównanie

| Cecha               | GCC                          | Clang                                       |
| ------------------- | ---------------------------- | ------------------------------------------- |
| Główna rola         | Kompilator z rodziny GNU     | Kompilator z ekosystemu LLVM                |
| Język C             | Tak                          | Tak                                         |
| Wiele architektur   | Tak                          | Tak                                         |
| Ostrzeżenia         | Rozbudowane                  | Rozbudowane, często bardzo czytelne         |
| Optymalizacja       | Tak                          | Tak                                         |
| Narzędzia dodatkowe | Ekosystem GNU                | Ekosystem LLVM                              |
| Embedded            | Bardzo szerokie zastosowanie | Zależnie od targetu i dostępnego toolchaina |
| Typowe polecenie    | `gcc`                        | `clang`                                     |

### 5.1. Czy musisz wybrać jeden kompilator?

Na początku wybierz jeden podstawowy kompilator, żeby nie komplikować sobie nauki. GCC jest dobrym wyborem do rozpoczęcia nauki C i późniejszego przejścia do embedded.

Clang warto poznać jako alternatywę. Możliwość zbudowania tego samego programu dwoma kompilatorami jest przydatna, ponieważ pozwala sprawdzić, czy kod nie zależy przypadkiem od zachowania specyficznego dla jednego narzędzia.

### 5.2. Ten sam kod, dwa kompilatory

Przykładowo:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o program-gcc
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program-clang
```

Jeżeli oba kompilatory przyjmą program, jest to dodatkowa informacja o jego przenośności, ale nie dowód pełnej zgodności ze standardem ani braku błędów.

---

## 6. Kompilatory producentów mikrokontrolerów

W zwykłych programach konsolowych często wystarczy ogólny kompilator dla komputera. W embedded musimy uwzględnić konkretny mikrokontroler lub rodzinę procesorów.

Producenci układów dostarczają własne środowiska, pakiety narzędziowe albo konfiguracje oparte na popularnych kompilatorach.

### 6.1. Dlaczego producent dostarcza własne narzędzia?

Mikrokontrolery różnych producentów mogą mieć inne:

- rdzenie procesorów;
- rejestry;
- mapy pamięci;
- peryferia;
- procedury startowe;
- biblioteki sprzętowe;
- konfiguracje zegarów;
- sposoby programowania pamięci Flash.

Sam kompilator nie wystarczy, żeby wygodnie rozpocząć pracę z konkretną płytką. Potrzebne są także pliki i narzędzia opisujące sprzęt.

### 6.2. Przykładowe ekosystemy

#### STMicroelectronics — STM32

<https://www.st.com/>

Dla mikrokontrolerów STM32 często spotkasz:

- STM32CubeIDE;
- STM32CubeMX;
- biblioteki HAL i LL;
- narzędzia do programowania i debugowania;
- toolchain oparty na GCC lub innym obsługiwanym kompilatorze.

STM32CubeIDE integruje edytor, budowanie projektu i debugowanie. STM32CubeMX pomaga konfigurować mikrokontroler oraz generować kod inicjalizacyjny.

#### Microchip — AVR i PIC

<https://www.microchip.com/>

W ekosystemie Microchip możesz spotkać:

- MPLAB X IDE;
- kompilatory XC;
- narzędzia do programowania i debugowania;
- biblioteki oraz konfiguracje dla określonych rodzin układów.

Nie każdy kompilator XC obsługuje każdą rodzinę układów. Przed rozpoczęciem projektu trzeba sprawdzić obsługę konkretnego mikrokontrolera.

#### NXP

<https://www.nxp.com/>

W zależności od rodziny układów można spotkać między innymi:

- MCUXpresso IDE;
- MCUXpresso SDK;
- narzędzia oparte na GCC;
- konfiguratory i debugery dla obsługiwanych mikrokontrolerów.

#### Texas Instruments

<https://www.ti.com/>

W ekosystemie TI można spotkać:

- Code Composer Studio;
- kompilatory TI;
- zestawy SDK;
- narzędzia do debugowania i konfiguracji układów.

### 6.3. Czy kompilator producenta to zawsze autorski kompilator?

Nie. Producent może:

1. rozwijać własny kompilator;
2. dostarczać kompilator oparty na GCC;
3. wykorzystywać LLVM/Clang;
4. dostarczać własne biblioteki, pliki startowe i konfigurację linkera wokół istniejącego kompilatora.

Dlatego nazwa IDE nie zawsze mówi, jaki kompilator faktycznie buduje kod.

W projekcie trzeba umieć sprawdzić:

- jakiego kompilatora używa konfiguracja;
- dla jakiej architektury buduje;
- jaki standard C jest ustawiony;
- jakie biblioteki są dołączane;
- jakie opcje kompilacji i linkowania są przekazywane.

### 6.4. Ważne pojęcie: plik linker script

W projektach embedded możesz spotkać plik skryptu linkera, na przykład z rozszerzeniem `.ld`.

Opisuje on między innymi rozmieszczenie sekcji programu w pamięci docelowego układu.

Mikrokontroler może mieć:

- Flash — pamięć nieulotną, w której przechowywany jest firmware;
- SRAM — pamięć operacyjną używaną podczas działania programu;
- obszary zarezerwowane dla wektora przerwań lub innych elementów.

Linker musi wiedzieć, gdzie umieścić kod i dane. Skrypt linkera dostarcza mu informacji o układzie pamięci.

Nie musisz jeszcze pisać takich skryptów. Zapamiętaj, że w embedded wynik kompilacji musi zostać prawidłowo rozmieszczony w pamięci konkretnego urządzenia.

### 6.5. Plik ELF, HEX i BIN

W pracy z mikrokontrolerami możesz spotkać kilka formatów:

- **ELF** — format pliku wykonywalnego i obiektowego, który może zawierać symbole oraz informacje debugowania;
- **HEX** — tekstowy format zapisu danych przeznaczonych do programowania pamięci;
- **BIN** — surowy zapis bajtów, bez takiej struktury metadanych jak w ELF.

Projekt może generować kilka z tych plików. ELF jest często używany przez debugger, a HEX lub BIN przez narzędzia programujące.

To nie są trzy różne języki ani trzy różne programy. To różne formaty reprezentacji wyniku budowania.

---

## 7. Edytor tekstu a IDE

Do pisania C możesz używać prostego edytora tekstu, edytora programistycznego albo pełnego IDE.

### 7.1. Edytor tekstu

Edytor tekstu służy przede wszystkim do tworzenia i edytowania plików.

Zwykły edytor może nie oferować żadnych funkcji programistycznych. Edytor programistyczny zapewnia zwykle:

- kolorowanie składni;
- automatyczne wcięcia;
- wyszukiwanie i zamianę;
- pracę na wielu plikach;
- podpowiedzi;
- integrację z terminalem;
- obsługę systemu kontroli wersji.

Przykłady:

- Visual Studio Code;
- Vim;
- Neovim;
- Sublime Text.

### 7.2. IDE — Integrated Development Environment

IDE to zintegrowane środowisko programistyczne. Łączy wiele funkcji w jednej aplikacji.

Może zawierać:

- edytor kodu;
- konfigurację projektu;
- integrację z kompilatorem;
- system budowania;
- debugger;
- podgląd zmiennych;
- zarządzanie konfiguracjami Debug/Release;
- narzędzia producenta sprzętu.

Przykłady:

- Visual Studio;
- STM32CubeIDE;
- MPLAB X IDE;
- MCUXpresso IDE;
- Code Composer Studio.

### 7.3. Visual Studio Code — co to właściwie jest?

<https://code.visualstudio.com/>

Visual Studio Code jest edytorem kodu z rozbudowanym systemem rozszerzeń. Samo zainstalowanie VS Code nie oznacza, że masz zainstalowany kompilator C.

Do wygodnej pracy z C możesz potrzebować:

- kompilatora, np. GCC lub Clang;
- rozszerzenia C/C++;
- narzędzi do debugowania;
- konfiguracji budowania projektu;
- opcjonalnie CMake i narzędzia `ninja` lub `make`.

Rozszerzenie edytora może zapewniać podpowiedzi, nawigację po kodzie i integrację z debuggerem. Nie zastępuje jednak samego toolchaina.

### 7.4. Czym jest IntelliSense i language server?

Edytor może analizować kod na bieżąco, zanim uruchomisz kompilację.

Takie funkcje pomagają między innymi:

- podpowiadać nazwy funkcji i zmiennych;
- przechodzić do definicji;
- wskazywać błędy składniowe;
- wyświetlać informacje o typach;
- znajdować użycia symbolu.

W ekosystemie C/C++ często spotkasz `clangd` lub mechanizmy udostępniane przez rozszerzenia Microsoft C/C++.

Aby analiza była poprawna, narzędzie musi znać konfigurację projektu: ścieżki do nagłówków, makra, standard języka i opcje kompilacji. Bez tego może pokazywać fałszywe błędy.

### 7.5. Co wybrać na początek?

Nie potrzebujesz pięciu IDE i trzech kompilatorów.

Rozsądny zestaw do nauki:

1. Jeden edytor, np. Visual Studio Code.
2. Jeden kompilator, np. GCC.
3. Terminal.
4. Debugger, gdy dojdziesz do debugowania.
5. System budowania dopiero wtedy, gdy projekt zacznie mieć więcej plików.

W embedded wybór IDE może później zależeć od rodziny mikrokontrolera. Nie warto instalować wszystkich środowisk producentów na zapas.

---

## 8. Terminal — podstawowe pojęcia i polecenia

Terminal pozwala komunikować się z systemem i uruchamiać narzędzia za pomocą tekstowych poleceń.

W pracy z C będziemy używać terminala do:

- przechodzenia między katalogami;
- tworzenia i przeglądania plików;
- uruchamiania kompilatora;
- uruchamiania programów;
- sprawdzania wersji narzędzi;
- analizowania komunikatów błędów.

Nie musisz być administratorem systemu, żeby korzystać z terminala. Wystarczy opanować kilka podstawowych poleceń.

### 8.1. Katalog bieżący

Terminal wykonuje polecenia w określonym katalogu roboczym.

Sprawdzenie bieżącego katalogu:

Linux / macOS / Git Bash:

```bash
pwd
```

PowerShell:

```powershell
Get-Location
```

Przykładowy wynik:

```text
C:\Users\User\Projects\c-learning
```

### 8.2. Wyświetlanie zawartości katalogu

Linux / macOS / Git Bash:

```bash
ls
```

PowerShell:

```powershell
Get-ChildItem
```

W PowerShell działa również alias:

```powershell
ls
```

### 8.3. Zmiana katalogu

Polecenie `cd` służy do przechodzenia między katalogami.

```bash
cd projekty
```

Przejście do katalogu nadrzędnego:

```bash
cd ..
```

Przejście do katalogu domowego w wielu powłokach:

```bash
cd ~
```

Ścieżki mogą być względne albo bezwzględne.

- Ścieżka względna jest interpretowana względem aktualnego katalogu.
- Ścieżka bezwzględna wskazuje pełną lokalizację.

### 8.4. Tworzenie katalogów

Linux / macOS / Git Bash:

```bash
mkdir c-learning
```

PowerShell:

```powershell
New-Item -ItemType Directory -Name c-learning
```

W PowerShell działa również:

```powershell
mkdir c-learning
```

### 8.5. Tworzenie pliku

PowerShell:

```powershell
New-Item main.c -ItemType File
```

Linux:

```bash
touch main.c
```

Możesz również utworzyć plik bezpośrednio w edytorze.

### 8.6. Czyszczenie terminala

Linux / macOS / Git Bash:

```bash
clear
```

PowerShell:

```powershell
Clear-Host
```

Polecenie `cls` jest również dostępne w PowerShell.

### 8.7. Sprawdzanie dostępności narzędzia

Linux:

```bash
command -v gcc
```

Windows PowerShell:

```powershell
Get-Command gcc
```

Jeśli narzędzie nie zostanie znalezione, sprawdź instalację oraz zmienną `PATH`.

### 8.8. Uruchamianie programu

Linux:

```bash
./program
```

PowerShell:

```powershell
.\program.exe
```

W systemach uniksowych zapis `./` oznacza uruchomienie pliku znajdującego się w bieżącym katalogu. Bieżący katalog nie musi być automatycznie przeszukiwany przy wpisywaniu nazwy programu.

### 8.9. Uwaga na różnice między powłokami

W dokumentacji możesz spotkać polecenia dla:

- Bash;
- Zsh;
- PowerShell;
- CMD;
- Git Bash.

Nie wszystkie polecenia i sposoby zapisu zmiennych są identyczne.

Przykładowo:

Bash:

```bash
echo "$PATH"
```

PowerShell:

```powershell
$env:PATH
```

W tej lekcji podajemy przykłady dla obu środowisk tam, gdzie różnice mają znaczenie.

---

## 9. Instalacja toolchaina

Sposób instalacji zależy od systemu operacyjnego i platformy, dla której chcesz budować program.

Nie istnieje jedna uniwersalna instalacja GCC, która automatycznie rozwiąże wszystkie potrzeby na Windows, Linux i każdym mikrokontrolerze.

### 9.1. Windows — MSYS2 i MinGW-w64

<https://www.msys2.org/>

Jedną z popularnych metod instalacji GCC na Windows jest MSYS2.

MSYS2 dostarcza środowisko terminalowe oraz menedżer pakietów `pacman`. W jego ramach dostępne są między innymi kompilatory MinGW-w64.

Ważne: MSYS2 udostępnia kilka środowisk. Dla typowego natywnego programu 64-bitowego Windows często wybiera się środowisko **UCRT64**.

Ogólny przebieg:

1. Pobierz MSYS2 z oficjalnej strony.
2. Zainstaluj je zgodnie z instrukcją.
3. Uruchom terminal MSYS2 UCRT64.
4. Zaktualizuj pakiety zgodnie z instrukcją MSYS2.
5. Zainstaluj kompilator GCC.
6. Sprawdź, czy kompilator działa.

Przykładowe polecenie instalacji pakietu w terminalu UCRT64:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

Możesz również zainstalować narzędzia pomocnicze, na przykład `make` lub debugger GDB, jeśli będą potrzebne.

Po instalacji sprawdź:

```bash
gcc --version
```

Następnie:

```bash
gcc -dumpmachine
```

Wynik powinien wskazywać target zgodny z instalacją Windows x86-64.

**Ważne:** uruchamiaj kompilator w odpowiednim terminalu MSYS2 albo skonfiguruj `PATH` tak, aby wskazywał katalog właściwego środowiska. Nie mieszaj bez potrzeby plików wykonywalnych z różnych środowisk MSYS2.

### 9.2. Linux — GCC z menedżera pakietów

Na wielu dystrybucjach Linuxa GCC można zainstalować z repozytoriów systemowych.

Przykład dla Ubuntu/Debiana:

```bash
sudo apt update
sudo apt install build-essential
```

Pakiet `build-essential` instaluje podstawowy zestaw narzędzi do budowania oprogramowania, w tym GCC i narzędzia GNU.

Sprawdzenie:

```bash
gcc --version
```

W innych dystrybucjach używa się innych menedżerów pakietów, na przykład `dnf`, `pacman` lub `zypper`.

Nie kopiuj polecenia instalacji z Ubuntu do każdej dystrybucji Linuxa. Najpierw sprawdź, z jakiego systemu korzystasz.

### 9.3. macOS — narzędzia Apple

Na macOS możesz zainstalować narzędzia programistyczne Apple:

```bash
xcode-select --install
```

Dostarczają one między innymi kompilator Clang i podstawowe narzędzia programistyczne.

Uwaga: polecenie `gcc` na macOS może wskazywać na kompilator Apple Clang, a nie na GNU GCC. Dlatego warto sprawdzić:

```bash
gcc --version
clang --version
```

Nazwa polecenia nie zawsze oznacza, że uruchamiasz dokładnie ten projekt kompilatora, którego się spodziewasz.

### 9.4. Instalacja toolchaina dla mikrokontrolera

W embedded instalacja zależy od konkretnej rodziny układów.

Przykładowo, dla ARM Cortex-M możesz korzystać z toolchaina zawierającego kompilator:

```text
arm-none-eabi-gcc
```

Do pracy mogą być potrzebne również:

- assembler;
- linker;
- biblioteki;
- debugger GDB;
- narzędzia do analizy plików;
- narzędzia do programowania mikrokontrolera;
- pliki startowe i konfiguracja linkera.

Często najprościej zacząć od oficjalnego IDE producenta, ponieważ instaluje lub konfiguruje ono wiele elementów za użytkownika.

### 9.5. Jak sprawdzić, czy instalacja jest poprawna?

Nie kończ instalacji na komunikacie „instalacja zakończona”.

Sprawdź kilka rzeczy:

```bash
gcc --version
```

```bash
gcc -dumpmachine
```

```bash
gdb --version
```

Ostatnie polecenie ma sens, jeśli GDB został zainstalowany.

Następnie zbuduj i uruchom mały program. Dopiero wtedy wiesz, że nie tylko zainstalowałeś pakiet, ale faktycznie możesz z niego korzystać.

---

## 10. Zmienne środowiskowe i PATH

Jednym z najczęstszych problemów początkujących jest komunikat, że system nie rozpoznaje polecenia `gcc`.

Możesz mieć zainstalowany kompilator, a mimo to terminal nie potrafi go uruchomić.

Jedną z przyczyn jest nieprawidłowa konfiguracja zmiennej środowiskowej `PATH`.

### 10.1. Czym jest zmienna środowiskowa?

Zmienna środowiskowa to wartość udostępniana programom uruchamianym przez system lub powłokę.

Może przechowywać na przykład:

- ścieżki do katalogów z narzędziami;
- informacje o konfiguracji;
- ustawienia środowiska;
- lokalizacje bibliotek lub danych.

Przykłady nazw:

- `PATH`;
- `HOME`;
- `TEMP`;
- `USERPROFILE`.

Nie wszystkie zmienne występują w identycznej postaci w każdym systemie.

### 10.2. Czym jest PATH?

`PATH` jest zmienną zawierającą listę katalogów, w których system lub powłoka szuka programów uruchamianych po nazwie.

Załóżmy, że kompilator znajduje się tutaj:

```text
C:\msys64\ucrt64\bin\gcc.exe
```

Jeśli katalog:

```text
C:\msys64\ucrt64\bin
```

znajduje się w `PATH`, możesz zwykle wpisać:

```powershell
gcc --version
```

zamiast podawać pełną ścieżkę:

```powershell
C:\msys64\ucrt64\bin\gcc.exe --version
```

`PATH` zawiera katalogi, a nie listę konkretnych plików wykonywalnych.

### 10.3. Sprawdzanie PATH w Windows PowerShell

```powershell
$env:PATH
```

Aby zobaczyć, skąd pochodzi znaleziony program:

```powershell
Get-Command gcc
```

Możesz również użyć:

```powershell
where.exe gcc
```

### 10.4. Sprawdzanie PATH w Linuxie

```bash
echo "$PATH"
```

Lokalizacja programu:

```bash
which gcc
```

Dokładniejsza alternatywa:

```bash
command -v gcc
```

### 10.5. Dodawanie katalogu do PATH w Windows

W Windows możesz edytować zmienne środowiskowe z poziomu ustawień systemu:

1. Otwórz wyszukiwanie Windows.
2. Wpisz `zmienne środowiskowe`.
3. Otwórz opcję edycji zmiennych środowiskowych systemu.
4. Wybierz zmienną `Path` dla użytkownika lub systemu.
5. Dodaj katalog zawierający plik wykonywalny kompilatora.
6. Zapisz zmiany.
7. Otwórz nowy terminal.

Nie dodawaj do `PATH` przypadkowego katalogu. Musi to być katalog zawierający właściwy program, na przykład `gcc.exe`.

**Dlaczego nowy terminal?** Uruchomiony już proces terminala może mieć starą kopię zmiennych środowiskowych. Nowe okno pobierze zaktualizowane wartości.

### 10.6. Tymczasowa zmiana PATH

W PowerShell możesz tymczasowo dodać katalog do `PATH` w bieżącej sesji:

```powershell
$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"
```

W Bash:

```bash
export PATH="/ścieżka/do/bin:$PATH"
```

To przykłady zmian działających w bieżącej sesji powłoki. Nie są tym samym co trwała konfiguracja systemowa.

### 10.7. Dlaczego kolejność katalogów ma znaczenie?

Jeśli w kilku katalogach znajdują się programy o tej samej nazwie, system może uruchomić ten, który znajdzie jako pierwszy.

Możesz mieć zainstalowane dwie wersje GCC. Wtedy samo polecenie:

```bash
gcc --version
```

może nie uruchamiać tej wersji, której się spodziewasz.

Dlatego przy diagnozowaniu problemów sprawdzaj nie tylko wersję, ale również ścieżkę do uruchamianego programu.

---

## 11. Pierwszy program C z terminala

Teraz połączymy teorię z praktyką.

Celem nie jest jeszcze nauka składni C. Chcemy sprawdzić, czy potrafisz:

1. utworzyć katalog projektu;
2. utworzyć plik źródłowy;
3. uruchomić kompilator;
4. odczytać komunikat kompilacji;
5. uruchomić wynikowy program.

### 11.1. Przygotowanie katalogu

W terminalu:

```bash
mkdir c-learning
cd c-learning
```

Utwórz plik `main.c` w edytorze i wpisz:

```c
#include <stdio.h>

int main(void)
{
    printf("Moje pierwsze srodowisko C dziala!\n");
    return 0;
}
```

Zapisz plik.

### 11.2. Kompilacja przez GCC

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

Jeżeli kompilacja zakończy się poprawnie, powinien powstać plik wykonywalny.

Uruchom go:

Linux / macOS:

```bash
./program
```

Windows PowerShell:

```powershell
.\program.exe
```

Oczekiwany tekst:

```text
Moje pierwsze srodowisko C dziala!
```

### 11.3. Kompilacja przez Clang

Jeśli masz zainstalowany Clang, możesz zbudować ten sam program:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program-clang
```

Uruchomienie:

Linux / macOS:

```bash
./program-clang
```

Windows PowerShell:

```powershell
.\program-clang.exe
```

### 11.4. Co, jeśli kompilator zgłosi błąd?

Przykładowe komunikaty:

```text
gcc: command not found
```

albo w PowerShell:

```text
gcc : The term 'gcc' is not recognized...
```

Najczęściej oznacza to, że:

- GCC nie jest zainstalowany;
- katalog z GCC nie znajduje się w `PATH`;
- terminal nie został ponownie uruchomiony po zmianie `PATH`;
- używasz niewłaściwego terminala danego środowiska.

Inny typ problemu:

```text
main.c: error: expected ';' before ...
```

To oznacza, że kompilator znalazł problem w kodzie źródłowym. W takim przypadku trzeba przeczytać komunikat i sprawdzić wskazany fragment programu.

Warto odróżniać **problem środowiska** od **błędu w kodzie**.

---

## 12. Debug build i Release build

W trakcie tworzenia programu często korzystamy z dwóch podstawowych konfiguracji:

- **Debug** — konfiguracja ułatwiająca diagnozowanie i rozwijanie programu;
- **Release** — konfiguracja przeznaczona do budowania wersji produkcyjnej lub testowania zachowania programu po optymalizacji.

Nie są to dwa różne języki ani dwa różne kompilatory. To różne zestawy opcji kompilacji i linkowania.

### 12.1. Debug build

Konfiguracja Debug zwykle:

- zawiera informacje debugowania;
- ogranicza lub wyłącza optymalizację;
- ułatwia śledzenie wykonania programu;
- pozwala debuggerowi powiązać kod maszynowy z kodem źródłowym;
- może zawierać dodatkowe kontrole i diagnostykę.

Przykład GCC:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -g -O0 main.c -o program-debug
```

Najważniejsze opcje:

- `-g` — dodaje informacje debugowania;
- `-O0` — wyłącza optymalizację.

Dlaczego wyłączamy optymalizację?

Optymalizator może zmieniać kolejność, łączyć lub usuwać operacje, jeśli zachowuje wymagane zachowanie programu. W efekcie wykonywany kod maszynowy nie musi odpowiadać linijka po linijce temu, co widzisz w źródłach.

Przy `-O0` śledzenie programu jest zwykle prostsze.

Nie oznacza to, że Debug gwarantuje idealne odwzorowanie każdej linijki. Nawet bez optymalizacji debugger może czasem pokazywać ograniczenia wynikające z kompilacji.

### 12.2. Release build

Konfiguracja Release zwykle:

- włącza optymalizację;
- ogranicza część informacji debugowania;
- może zmniejszać rozmiar programu;
- ma na celu uzyskanie wydajnego wyniku.

Przykład:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -O2 main.c -o program-release
```

`-O2` włącza zestaw optymalizacji, który często jest rozsądnym punktem wyjścia dla wersji produkcyjnych.

Nie oznacza to, że Release zawsze będzie szybszy w każdej sytuacji. Warto mierzyć rzeczywiste zachowanie programu.

### 12.3. Czy Release musi być bez debug symbols?

Nie. Informacje debugowania i optymalizacja to osobne kwestie.

Możesz zbudować program z optymalizacją i informacjami debugowania:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -g -O2 main.c -o program-release-debug
```

Takie połączenie bywa przydatne podczas diagnozowania problemów występujących tylko w zoptymalizowanej wersji.

Debug symbols nie oznaczają automatycznie, że program nie jest zoptymalizowany.

### 12.4. Czy `-O3` zawsze jest lepsze niż `-O2`?

Nie.

Wyższy numer nie oznacza automatycznie lepszego programu.

Optymalizacja może:

- zmniejszyć czas wykonania;
- zwiększyć rozmiar kodu;
- zmienić zużycie pamięci;
- utrudnić debugowanie;
- nie przynieść poprawy dla danego programu.

W embedded szczególnie ważne mogą być ograniczenia pamięci Flash, RAM, poboru energii i czasu wykonania.

W praktyce trzeba mierzyć wynik na docelowej platformie.

### 12.5. Debug i Release w projektach embedded

W firmware konfiguracje mogą różnić się nie tylko poziomem optymalizacji.

Mogą mieć inne:

- makra preprocesora;
- ustawienia bibliotek;
- poziomy logowania;
- konfiguracje diagnostyczne;
- opcje linkera;
- ustawienia zabezpieczeń.

Przykładowo w wersji Debug możesz włączyć dodatkowe logowanie, a w Release ograniczyć je ze względu na rozmiar i wydajność.

Nie należy jednak polegać wyłącznie na tym, że Debug działa. Firmware powinien być również testowany w konfiguracji zbliżonej do tej, która trafi na urządzenie.

### 12.6. Porównanie

| Właściwość             | Debug                                                  | Release                                        |
| ---------------------- | ------------------------------------------------------ | ---------------------------------------------- |
| Główny cel             | Diagnozowanie i rozwój                                 | Wydanie i optymalizacja                        |
| Optymalizacja          | Zwykle niska lub wyłączona                             | Zwykle włączona                                |
| Informacje debugowania | Zwykle dostępne                                        | Mogą być dostępne lub ograniczone              |
| Śledzenie kodu         | Zwykle łatwiejsze                                      | Może być trudniejsze                           |
| Wydajność              | Nie jest głównym priorytetem                           | Zwykle ważny priorytet                         |
| Zachowanie programu    | Może różnić się od Release pod względem czasu i układu | Może ujawnić problemy zależne od optymalizacji |

### 12.7. Ważne: błąd widoczny tylko w Release

Jeśli program działa w Debug, ale zawodzi w Release, nie zakładaj od razu, że kompilator jest wadliwy.

Możliwe przyczyny obejmują:

- niezainicjalizowaną zmienną;
- błędne założenia dotyczące kolejności operacji;
- wyścigi między wątkami;
- niepoprawne użycie pamięci;
- undefined behavior;
- zależność od przypadkowego układu pamięci.

Optymalizator może ujawnić błąd, który wcześniej pozostawał ukryty. Do tego zagadnienia wrócimy podczas nauki pamięci, wskaźników i undefined behavior.

---

## 13. Typowy przepływ pracy

Zobaczmy, jak wygląda zwykła praca z małym projektem C.

```text
1. Otwierasz projekt w edytorze
            |
            v
2. Piszesz lub modyfikujesz pliki .c i .h
            |
            v
3. Uruchamiasz kompilację
            |
            v
4. Czytasz błędy i ostrzeżenia
            |
            v
5. Poprawiasz kod
            |
            v
6. Uruchamiasz program lub debugger
            |
            v
7. Testujesz zachowanie
            |
            v
8. Budujesz wersję Release
```

W większych projektach nie będziemy ręcznie wpisywać długiego polecenia kompilatora za każdym razem. Do tego służą systemy budowania.

### 13.1. Czym jest system budowania?

System budowania automatyzuje proces kompilowania i łączenia plików.

Możesz spotkać:

- Make;
- CMake;
- Ninja;
- Meson.

CMake nie jest kompilatorem. Opisuje i generuje konfigurację budowania, która następnie korzysta z kompilatora oraz narzędzi wykonawczych, np. Make lub Ninja.

Przykładowy podział:

```text
CMake
  |
  v
generuje konfigurację budowania
  |
  v
Ninja lub Make
  |
  v
uruchamia kompilator i linker
  |
  v
powstaje program
```

Do pierwszych ćwiczeń wystarczy nam bezpośrednie uruchamianie GCC. Systemy budowania poznamy, gdy projekty będą składały się z większej liczby plików.

### 13.2. Dlaczego projekty mają wiele plików?

W małym ćwiczeniu możemy mieć tylko `main.c`. W prawdziwym projekcie kod jest zwykle dzielony na moduły.

Przykładowa struktura:

```text
project/
├── src/
│   ├── main.c
│   └── calculator.c
├── include/
│   └── calculator.h
└── build/
```

Kompilator może osobno tworzyć pliki obiektowe:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -c src/main.c -o main.o
gcc -std=c17 -Wall -Wextra -Wpedantic -c src/calculator.c -o calculator.o
```

Następnie linker łączy je w program:

```bash
gcc main.o calculator.o -o program
```

To tylko prosty przykład. W większych projektach takie polecenia zwykle generuje system budowania.

### 13.3. Pliki źródłowe i nagłówkowe

W C często spotkasz:

- `.c` — pliki implementacji;
- `.h` — pliki nagłówkowe zawierające deklaracje, definicje makr i inne informacje udostępniane modułom.

Nie są to jedyne możliwe rozszerzenia, ale są standardową konwencją.

W kolejnych rozdziałach nauczymy się dokładnie, jak dzielić program na pliki i jak działa preprocesor.

---

## 14. Najczęstsze problemy początkujących

### Problem 1: `gcc` nie jest rozpoznawany

Przyczyna:

- kompilator nie został zainstalowany;
- `PATH` nie wskazuje właściwego katalogu;
- terminal nie został uruchomiony ponownie;
- używasz niewłaściwego terminala.

Co zrobić:

1. Sprawdź, czy kompilator jest zainstalowany.
2. Sprawdź `PATH`.
3. Sprawdź lokalizację programu przez `Get-Command gcc` lub `command -v gcc`.
4. Otwórz nowy terminal.

### Problem 2: edytor pokazuje błędy, ale kompilacja działa

Możliwa przyczyna: edytor nie zna właściwej konfiguracji projektu.

Sprawdź:

- ścieżkę do kompilatora;
- ścieżki do nagłówków;
- standard C;
- makra preprocesora;
- konfigurację language servera.

Nie każdy czerwony podkreślony fragment oznacza rzeczywisty błąd kompilacji.

### Problem 3: kompilacja działa, ale program się nie uruchamia

Możliwe przyczyny:

- próbujesz uruchomić plik pod niewłaściwą nazwą;
- używasz niewłaściwego polecenia dla systemu;
- plik wynikowy nie został utworzony;
- program wymaga bibliotek lub środowiska, którego brakuje.

Najpierw sprawdź, czy plik wynikowy istnieje.

### Problem 4: kompilator zgłasza brak pliku nagłówkowego

Przykładowo:

```text
fatal error: example.h: No such file or directory
```

Możliwe przyczyny:

- plik rzeczywiście nie istnieje;
- ścieżka do katalogu nagłówkowego jest błędna;
- użyto niewłaściwego `#include`;
- konfiguracja budowania nie przekazuje wymaganej ścieżki `-I`.

### Problem 5: używasz niewłaściwego kompilatora

Możesz mieć zainstalowanych kilka kompilatorów, a terminal uruchamia inny niż oczekiwany.

Sprawdź:

```bash
gcc --version
gcc -dumpmachine
```

oraz lokalizację programu.

### Problem 6: Debug działa, Release nie

Może to wskazywać na błąd w kodzie, który ujawnia się po optymalizacji. Nie rozwiązuj problemu przez trwałe wyłączenie optymalizacji. Trzeba znaleźć przyczynę.

### Problem 7: kompilujesz dla złej platformy

Zwykły `gcc` może generować program dla komputera, a nie dla mikrokontrolera.

W embedded sprawdzaj nazwę cross-kompilatora i jego target. Nie zakładaj, że każdy GCC potrafi budować firmware dla dowolnego procesora.

---

## 15. Co warto zapamiętać?

Po tym rozdziale powinieneś rozumieć następujące kwestie:

1. Plik `.c` zawiera kod źródłowy, a nie gotowy program wykonywalny.
2. Kompilator tłumaczy kod, ale cały proces budowania obejmuje również inne narzędzia.
3. Toolchain to zestaw współpracujących narzędzi.
4. GCC jest kompilatorem z rodziny GNU.
5. Clang jest kompilatorem należącym do ekosystemu LLVM.
6. GCC i Clang obsługują język C, ale mają różne implementacje i ekosystemy.
7. Kompilator natywny i cross-compiler mogą generować kod dla różnych platform.
8. W embedded wybór toolchaina zależy od architektury i konkretnego mikrokontrolera.
9. Edytor kodu nie jest tym samym co kompilator.
10. IDE integruje wiele narzędzi w jednym środowisku.
11. Terminal pozwala uruchamiać kompilator i inne narzędzia.
12. `PATH` określa katalogi przeszukiwane podczas szukania programów.
13. Debug zwykle ułatwia diagnozowanie programu.
14. Release zwykle włącza optymalizację.
15. Optymalizacja nie gwarantuje automatycznie lepszej wydajności.
16. W embedded trzeba zwracać uwagę na target, pamięć i konfigurację linkera.

---

## 16. Słownik pojęć

| Pojęcie          | Znaczenie                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Kod źródłowy     | Tekst programu zapisany w języku programowania.                                                    |
| Kompilator       | Narzędzie tłumaczące kod źródłowy na inną reprezentację, zwykle kod maszynowy przez kolejne etapy. |
| Toolchain        | Zestaw narzędzi służących do budowania programu.                                                   |
| GCC              | GNU Compiler Collection — zestaw kompilatorów GNU.                                                 |
| Clang            | Kompilator C/C++ i innych języków z ekosystemu LLVM.                                               |
| LLVM             | Infrastruktura kompilatorowa i ekosystem narzędzi.                                                 |
| Assembler        | Narzędzie tłumaczące kod asemblera na kod obiektowy.                                               |
| Linker           | Narzędzie łączące pliki obiektowe i biblioteki.                                                    |
| Debugger         | Narzędzie do kontrolowania wykonania programu i badania jego stanu.                                |
| IDE              | Zintegrowane środowisko programistyczne.                                                           |
| Terminal         | Interfejs tekstowy służący do uruchamiania poleceń.                                                |
| Shell / powłoka  | Program interpretujący polecenia wpisywane w terminalu.                                            |
| PATH             | Zmienna środowiskowa zawierająca katalogi wyszukiwania programów.                                  |
| Host             | Platforma, na której uruchamiane jest narzędzie.                                                   |
| Target           | Platforma, dla której powstaje program.                                                            |
| Cross-compiler   | Kompilator generujący kod dla platformy innej niż platforma hosta.                                 |
| Plik obiektowy   | Wynik kompilacji pojedynczej jednostki, przeznaczony zwykle do późniejszego linkowania.            |
| ELF              | Format plików wykonywalnych i obiektowych używany na wielu platformach.                            |
| HEX              | Tekstowy format reprezentacji danych, często wykorzystywany do programowania pamięci urządzeń.     |
| BIN              | Surowy plik binarny.                                                                               |
| Debug build      | Konfiguracja budowania ułatwiająca debugowanie.                                                    |
| Release build    | Konfiguracja budowania zwykle nastawiona na optymalizację i wydanie programu.                      |
| Optymalizacja    | Przekształcenia kodu mające poprawić wybrane właściwości programu.                                 |
| Linker script    | Plik opisujący linkerowi między innymi rozmieszczenie sekcji programu w pamięci.                   |
| Language server  | Proces udostępniający edytorowi informacje o kodzie, np. podpowiedzi i nawigację.                  |
| System budowania | Narzędzie automatyzujące proces kompilacji i linkowania.                                           |

---

## 17. Ćwiczenia praktyczne

Nie ograniczaj się do przeczytania przykładów. Wykonaj je samodzielnie.

### Ćwiczenie 1 — sprawdzenie środowiska

Otwórz terminal i sprawdź:

```bash
gcc --version
```

```bash
gcc -dumpmachine
```

Ustal:

- czy GCC jest zainstalowany;
- jaką wersję uruchamiasz;
- dla jakiego targetu jest skonfigurowany.

Jeżeli GCC nie jest dostępny, zainstaluj go zgodnie z instrukcją dla swojego systemu.

### Ćwiczenie 2 — pierwszy program

Utwórz katalog `c-learning` i plik `main.c`.

Wpisz:

```c
#include <stdio.h>

int main(void)
{
    printf("Uczę się narzędzi C!\n");
    return 0;
}
```

Zbuduj program:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

Uruchom go i sprawdź wynik.

### Ćwiczenie 3 — celowo wywołaj ostrzeżenie

Zmień kod tak, aby zawierał podejrzane przypisanie w warunku:

```c
int value = 10;

if (value = 20)
{
    printf("Warunek zostal wykonany.\n");
}
```

Skompiluj program z ostrzeżeniami.

Zastanów się:

- dlaczego kompilator zgłosił ostrzeżenie;
- czym różni się `=` od `==`;
- dlaczego ostrzeżenia są przydatne.

Następnie popraw warunek.

### Ćwiczenie 4 — porównaj GCC i Clang

Jeśli masz oba kompilatory, zbuduj ten sam plik:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o program-gcc
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program-clang
```

Porównaj:

- czy oba programy się zbudowały;
- czy komunikaty są podobne;
- czy oba programy działają poprawnie.

### Ćwiczenie 5 — Debug i Release

Zbuduj dwie wersje:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -g -O0 main.c -o program-debug
```

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -O2 main.c -o program-release
```

Zapisz, jakie opcje różnią te polecenia i do czego służą.

### Ćwiczenie 6 — sprawdź PATH

Znajdź lokalizację kompilatora.

Windows PowerShell:

```powershell
Get-Command gcc
```

Linux:

```bash
command -v gcc
```

Odpowiedz sobie:

- w jakim katalogu znajduje się kompilator;
- czy ten katalog jest częścią `PATH`;
- czy rozumiesz, dlaczego możesz uruchomić `gcc` bez podawania pełnej ścieżki.

### Ćwiczenie 7 — rozpoznaj narzędzia

Wyszukaj oficjalne strony:

- GCC;
- Clang;
- LLVM;
- MSYS2;
- Visual Studio Code;
- STM32CubeIDE.

Nie musisz niczego dodatkowo instalować. Ustal, które narzędzie jest kompilatorem, które IDE, a które całym ekosystemem lub środowiskiem dystrybucji narzędzi.

---

## 18. Mini-test

Spróbuj odpowiedzieć bez zaglądania do wcześniejszych sekcji.

### Pytanie 1

Czym różni się kompilator od toolchaina?

### Pytanie 2

Czy zainstalowanie Visual Studio Code oznacza automatycznie, że możesz kompilować programy C?

### Pytanie 3

Czym jest GCC?

### Pytanie 4

Jaka jest relacja między Clang a LLVM?

### Pytanie 5

Co oznaczają pojęcia host i target?

### Pytanie 6

Czym różni się kompilator natywny od cross-kompilatora?

### Pytanie 7

Do czego służy zmienna `PATH`?

### Pytanie 8

Co może oznaczać komunikat, że polecenie `gcc` nie zostało znalezione?

### Pytanie 9

Dlaczego w konfiguracji Debug często używa się `-g -O0`?

### Pytanie 10

Czy `-O3` zawsze oznacza szybszy i lepszy program niż `-O2`?

### Pytanie 11

Dlaczego w projektach embedded może być potrzebny skrypt linkera?

### Pytanie 12

Czym różnią się pliki ELF, HEX i BIN?

---

## Odpowiedzi do mini-testu

Nie czytaj tej sekcji przed próbą samodzielnego rozwiązania pytań.

1. Kompilator jest jednym narzędziem tłumaczącym kod. Toolchain obejmuje kompilator oraz inne narzędzia potrzebne do zbudowania programu.
2. Nie. VS Code jest edytorem kodu. Kompilator trzeba zainstalować i skonfigurować osobno.
3. GNU Compiler Collection — zestaw kompilatorów rozwijany w ramach projektu GNU.
4. Clang jest kompilatorem, a LLVM jest szerszą infrastrukturą i ekosystemem narzędzi kompilatorowych.
5. Host to platforma uruchamiająca narzędzie, a target to platforma, dla której powstaje program.
6. Kompilator natywny zwykle tworzy program dla własnej platformy. Cross-compiler tworzy program dla innej platformy.
7. `PATH` zawiera katalogi, w których system lub powłoka szuka programów uruchamianych po nazwie.
8. Kompilator może nie być zainstalowany, katalog może nie być w `PATH` albo terminal może mieć nieaktualne zmienne środowiskowe.
9. `-g` dodaje informacje debugowania, a `-O0` wyłącza optymalizację, co zwykle ułatwia śledzenie programu.
10. Nie. Wyższy poziom optymalizacji nie gwarantuje lepszej wydajności. Wynik zależy od programu, platformy i pomiarów.
11. Skrypt linkera opisuje między innymi rozmieszczenie kodu i danych w pamięci mikrokontrolera.
12. ELF może zawierać strukturę pliku wykonywalnego i informacje debugowania; HEX jest tekstowym formatem danych; BIN jest surowym zapisem bajtów.

---

## Zakończenie

Narzędzia są podstawą codziennej pracy programisty C. Nie wystarczy znać składnię języka — trzeba umieć przygotować środowisko, uruchomić kompilator, odczytać ostrzeżenia i zbudować program dla właściwej platformy.

Na tym etapie najważniejsze jest, abyś potrafił samodzielnie skompilować prosty program z terminala i rozumiał, co robią użyte opcje.

Nie musisz jeszcze konfigurować zaawansowanego projektu embedded. Do tego dojdziemy stopniowo, kiedy poznamy podstawy języka, pamięci i architektury komputera.

**Następny rozdział: 1.3. Pierwszy program w C** — przejdziemy od przygotowanego środowiska do dokładnego zrozumienia struktury programu, funkcji `main`, instrukcji, komentarzy i podstawowego przepływu wykonania.

# 1.3. Pierwszy program w języku C

## Cel lekcji

Po ukończeniu tej lekcji powinieneś umieć:

- rozpoznać podstawową strukturę programu napisanego w C;
- wyjaśnić, czym jest funkcja `main` i dlaczego program rozpoczyna wykonywanie właśnie od niej;
- rozumieć rolę dyrektywy `#include`;
- wyświetlać tekst za pomocą `printf` i `puts`;
- odróżniać wypisanie tekstu od zwrócenia kodu zakończenia programu;
- rozumieć wartość zwracaną przez `main`;
- skompilować program, uruchomić go i odczytać wynik;
- odróżniać błędy kompilacji od ostrzeżeń;
- poprawnie stosować komentarze jedno- i wieloliniowe;
- rozpoznawać, które elementy przykładu wynikają ze standardu C, a które z systemu operacyjnego lub narzędzi.

To pierwsze spotkanie z kompletnym programem w C. Nie chodzi tylko o zapamiętanie kilku instrukcji. Celem jest zrozumienie, jak z tekstowego pliku źródłowego powstaje program, który komputer może uruchomić.

---

## 1. Program C — od pliku źródłowego do działania

Program w C zapisujemy zwykle w pliku z rozszerzeniem `.c`, na przykład `hello.c`.

Plik ten zawiera kod źródłowy, czyli tekst zapisany zgodnie ze składnią języka C. Sam plik `.c` nie jest jeszcze gotowym programem wykonywalnym. Musi zostać przetworzony przez toolchain, przede wszystkim przez kompilator i linker.

Przykładowy przepływ:

```text
hello.c
   |
   v
Preprocessing
   |
   v
Kompilacja
   |
   v
Asemblacja
   |
   v
Linkowanie
   |
   v
Program wykonywalny
   |
   v
Uruchomienie
```

GCC i Clang potrafią wykonać kilka lub wszystkie te etapy po jednym poleceniu. Na tym etapie wystarczy rozumieć, że piszesz kod źródłowy, kompilator go przetwarza, linker łączy potrzebne elementy, a system uruchamia wynikowy program.

### 1.1. Pierwszy plik

Utwórz plik `hello.c` i wpisz:

```c
#include <stdio.h>

int main(void)
{
    printf("Witaj, swiecie!\n");

    return 0;
}
```

To kompletny, poprawny program C. Za chwilę rozłożymy go na części.

---

## 2. Struktura programu C

| Element              | Rola                                                                                    |
| -------------------- | --------------------------------------------------------------------------------------- |
| `#include <stdio.h>` | Udostępnia deklaracje funkcji standardowego wejścia i wyjścia, m.in. `printf` i `puts`. |
| `int`                | Określa typ wartości zwracanej przez `main`.                                            |
| `main`               | Nazwa funkcji wejściowej typowego programu hostowanego.                                 |
| `(void)`             | Informuje, że funkcja nie przyjmuje argumentów.                                         |
| `{` i `}`            | Wyznaczają ciało funkcji.                                                               |
| `printf(...)`        | Wywołuje funkcję wypisującą sformatowany tekst.                                         |
| `return 0;`          | Kończy `main`, zwracając status sukcesu.                                                |
| `;`                  | Kończy instrukcję w języku C.                                                           |

### 2.1. Instrukcje i średnik

W C wiele instrukcji kończy się średnikiem:

```c
printf("Pierwsza linia\n");
return 0;
```

Średnik jest częścią składni. Nie jest ozdobnikiem ani znakiem końca wiersza.

Błędny przykład:

```c
int main(void)
{
    printf("Brakuje srednika\n")
    return 0;
}
```

Poprawnie:

```c
int main(void)
{
    printf("Teraz jest poprawnie\n");
    return 0;
}
```

Nie każda linia w C musi kończyć się średnikiem. Dyrektywa preprocesora `#include` nie ma średnika:

```c
#include <stdio.h>
```

### 2.2. Nawiasy klamrowe

Nawiasy `{` i `}` grupują instrukcje w blok:

```c
int main(void)
{
    printf("Pierwsza instrukcja\n");
    printf("Druga instrukcja\n");

    return 0;
}
```

Oba wywołania `printf` i instrukcja `return` znajdują się wewnątrz `main`.

### 2.3. Białe znaki i formatowanie

Kompilator w większości miejsc nie wymaga konkretnego układu wierszy. Poniższe przykłady mogą mieć takie samo znaczenie:

```c
int main(void)
{
    return 0;
}
```

```c
int main(void){return 0;}
```

Drugi zapis jest jednak trudniejszy do czytania. Stosuj czytelne wcięcia, puste linie między logicznymi częściami kodu i konsekwentny styl.

---

## 3. Funkcja `main`

### 3.1. Czym jest funkcja?

Funkcja to nazwany fragment programu, który wykonuje określone zadanie. Funkcje pozwalają dzielić program na mniejsze, zrozumiałe części.

W typowym programie uruchamianym w środowisku hostowanym wykonywanie rozpoczyna się od funkcji o nazwie `main`.

```c
int main(void)
{
    return 0;
}
```

- `int` — funkcja zwraca wartość typu `int`;
- `main` — nazwa funkcji;
- `void` w nawiasach — funkcja nie przyjmuje argumentów;
- `{ ... }` — ciało funkcji.

### 3.2. Dlaczego `main` zwraca `int`?

W typowym środowisku hostowanym wartość zwrócona przez `main` jest przekazywana środowisku uruchomieniowemu jako status zakończenia programu.

```c
int main(void)
{
    printf("Program zakonczyl sie poprawnie.\n");
    return 0;
}
```

Wartość `0` tradycyjnie oznacza sukces. Wartość niezerowa zwykle oznacza błąd lub inny status.

Znaczenie konkretnych niezerowych kodów, np. `1`, `2` czy `10`, ustala konwencja danego programu lub środowiska. Standard C nie narzuca uniwersalnego katalogu znaczeń dla wszystkich takich wartości.

### 3.3. Standardowe postacie `main`

W środowisku hostowanym standardowe postacie funkcji `main` to:

```c
int main(void)
{
    return 0;
}
```

oraz:

```c
int main(int argc, char *argv[])
{
    return 0;
}
```

Druga postać umożliwia odbieranie argumentów przekazanych programowi podczas uruchamiania. Do `argc` i `argv` wrócimy później.

Na razie używaj `int main(void)`.

Nie zapisuj:

```c
void main(void)
{
}
```

`void main` nie jest standardową postacią `main` w zwykłym programie hostowanym zgodnym ze standardem C. Niektóre środowiska mogą akceptować własne rozszerzenia, ale nie należy traktować ich jako uniwersalnej reguły.

### 3.4. Czy `return 0;` jest zawsze konieczne?

W funkcji `main` programu hostowanego osiągnięcie końcowej klamry `}` jest równoważne zwróceniu wartości `0`.

Dlatego ten program również jest poprawny:

```c
#include <stdio.h>

int main(void)
{
    printf("Koniec programu.\n");
}
```

Na początku nauki warto jednak jawnie pisać `return 0;`. Dzięki temu widać, że funkcja zwraca status zakończenia.

---

## 4. Dyrektywa `#include`

### 4.1. Po co jest `#include`?

W programie znajduje się linia:

```c
#include <stdio.h>
```

Jest to dyrektywa preprocesora. Informuje preprocesor, aby dołączył zawartość wskazanego nagłówka zgodnie z regułami wyszukiwania nagłówków.

Nagłówek `stdio.h` należy do standardowej biblioteki C i udostępnia deklaracje funkcji oraz typów związanych ze standardowym wejściem i wyjściem. Między innymi znajdują się tam deklaracje `printf` i `puts`.

Bez odpowiedniej deklaracji kompilator może nie znać poprawnego sposobu użycia funkcji. W nowoczesnym C nie należy polegać na dawnym mechanizmie niejawnych deklaracji funkcji — został on usunięty ze standardu.

### 4.2. Co oznacza `stdio.h`?

Nazwa pochodzi od angielskiego _standard input/output_, czyli standardowe wejście/wyjście.

```c
#include <stdio.h>
```

Nawiasy ostre oznaczają wyszukiwanie nagłówka zgodnie z regułami implementacji dla nagłówków standardowych.

Możesz spotkać również:

```c
#include "moj_modul.h"
```

Cudzysłowy są typowo używane dla nagłówków projektu. Szczegółowa kolejność wyszukiwania zależy od implementacji i opcji kompilatora.

### 4.3. `#include` nie jest zwykłą instrukcją C

```c
#include <stdio.h>
```

To dyrektywa preprocesora.

```c
printf("Czesc\n");
```

To wywołanie funkcji.

Dyrektywy preprocesora rozpoczynają się znakiem `#`. W kolejnych rozdziałach poznasz również makra i warunkową kompilację.

### 4.4. Czy `#include` wkleja cały kod biblioteki?

To popularne uproszczenie, które może prowadzić do błędnego wyobrażenia.

Nagłówek przede wszystkim udostępnia deklaracje potrzebne kompilatorowi. Implementacja funkcji bibliotecznych znajduje się zwykle w odpowiedniej bibliotece, z którą program jest łączony podczas linkowania lub która jest udostępniana przez środowisko uruchomieniowe.

W przypadku `stdio.h`:

- nagłówek udostępnia deklaracje interfejsu;
- biblioteka standardowa dostarcza implementacje;
- linker lub środowisko uruchomieniowe zapewnia odpowiednie powiązanie programu z tymi implementacjami.

Zapamiętaj rozróżnienie między deklaracją a implementacją — będzie ono ważne w dalszej nauce.

---

## 5. Wyświetlanie tekstu: `printf`

### 5.1. Pierwsze użycie

Funkcja `printf` służy do formatowanego wypisywania danych na standardowe wyjście:

```c
#include <stdio.h>

int main(void)
{
    printf("Witaj!\n");

    return 0;
}
```

Wynik:

```text
Witaj!
```

`printf` otrzymuje jako pierwszy argument tekst formatujący. Może on zawierać zwykłe znaki oraz specjalne sekwencje rozpoczynające się od `%`, które zostaną zastąpione wartościami kolejnych argumentów.

Na razie poznajemy prosty tekst. Formatowanie liczb i innych typów będzie rozwijane przy omawianiu typów danych i wyrażeń.

### 5.2. Co oznacza `\n`?

Sekwencja `\n` oznacza znak nowej linii.

```c
printf("Pierwsza linia\n");
printf("Druga linia\n");
printf("Trzecia linia\n");
```

Wynik:

```text
Pierwsza linia
Druga linia
Trzecia linia
```

Bez `\n` kolejne wywołania mogą wypisać tekst bezpośrednio obok siebie:

```c
printf("Ala ");
printf("ma ");
printf("kota.\n");
```

Wynik:

```text
Ala ma kota.
```

Znak nowej linii nie jest tym samym co przejście do następnego wiersza w pliku źródłowym. To znak zapisany w łańcuchu znaków, przekazywany funkcji `printf`.

### 5.3. Kilka wywołań `printf`

```c
#include <stdio.h>

int main(void)
{
    printf("Nazwa programu: ");
    printf("Pierwszy program C\n");

    printf("Status: ");
    printf("uruchomiony\n");

    return 0;
}
```

Wynik:

```text
Nazwa programu: Pierwszy program C
Status: uruchomiony
```

### 5.4. `printf` zwraca wartość

`printf` jest funkcją zwracającą wartość typu `int`.

W przypadku powodzenia zwraca liczbę wypisanych znaków. W przypadku błędu zwraca wartość ujemną.

```c
#include <stdio.h>

int main(void)
{
    int result = printf("C jest ciekawe!\n");

    printf("printf zwrocilo: %d\n", result);

    return 0;
}
```

Wartość liczbowa zależy od liczby znaków wypisanych przez pierwsze wywołanie. Sekwencja `\n` jest jednym znakiem w przekazywanym łańcuchu.

W tym przykładzie pojawia się `%d`, czyli specyfikator formatu dla wartości typu `int`. Nie musisz jeszcze uczyć się wszystkich specyfikatorów — ważne jest, że `printf` może przyjmować dodatkowe argumenty i formatować ich wartości.

### 5.5. Uważaj na tekst formatujący

Pierwszy argument `printf` jest tekstem formatującym. Nie należy bezrefleksyjnie przekazywać do niego dowolnego tekstu pochodzącego od użytkownika.

Niebezpieczny wzorzec:

```c
printf(user_text);
```

Jeśli `user_text` zawiera sekwencje formatujące, takie jak `%s` lub `%x`, funkcja może próbować odczytywać nieprzekazane argumenty. Może to prowadzić do błędów lub luk bezpieczeństwa.

Jeśli chcesz wypisać zawartość zmiennej jako zwykły tekst, użyj stałego formatu:

```c
printf("%s", user_text);
```

To zagadnienie będzie ważne w rozdziale dotyczącym bezpieczeństwa. Zapamiętaj zasadę: tekst dostarczony przez użytkownika nie powinien automatycznie stawać się formatem `printf`.

---

## 6. Wyświetlanie tekstu: `puts`

### 6.1. Prostsza alternatywa

Funkcja `puts` również wypisuje tekst na standardowe wyjście:

```c
#include <stdio.h>

int main(void)
{
    puts("Witaj z funkcji puts!");

    return 0;
}
```

Wynik:

```text
Witaj z funkcji puts!
```

`puts` automatycznie dopisuje znak nowej linii po wypisanym tekście.

### 6.2. `printf` a `puts`

| Cecha                                  | `printf`                                    | `puts`                                                 |
| -------------------------------------- | ------------------------------------------- | ------------------------------------------------------ |
| Wypisuje tekst                         | Tak                                         | Tak                                                    |
| Automatycznie dodaje nową linię        | Nie                                         | Tak                                                    |
| Obsługuje formatowanie `%d`, `%s` itd. | Tak                                         | Nie                                                    |
| Przyjmuje tekst                        | Tak                                         | Tak                                                    |
| Zwraca wynik                           | Liczbę wypisanych znaków lub wartość ujemną | Wartość nieujemną przy sukcesie lub `EOF` przy błędzie |

Przykład:

```c
#include <stdio.h>

int main(void)
{
    printf("Tekst wypisany przez printf");
    puts("Tekst wypisany przez puts");

    return 0;
}
```

Wynik:

```text
Tekst wypisany przez printfTekst wypisany przez puts
```

Pierwszy tekst nie zawierał `\n`, dlatego `puts` zaczyna wypisywać bezpośrednio po nim. Dopiero po wypisaniu własnego tekstu `puts` dodaje nową linię.

### 6.3. Kiedy używać której funkcji?

Używaj `puts`, gdy chcesz po prostu wypisać tekst zakończony nową linią:

```c
puts("Uruchamiam program.");
```

Używaj `printf`, gdy potrzebujesz kontrolować format, na przykład połączyć tekst z liczbą:

```c
int temperature = 24;
printf("Temperatura: %d stopnie\n", temperature);
```

Wartość `temperature` i format `%d` zostaną dokładniej omówione w lekcji o typach danych.

---

## 7. Zwracanie kodu zakończenia programu

### 7.1. Kod zakończenia to nie tekst na ekranie

To jedno z najważniejszych rozróżnień w tej lekcji.

```c
printf("0\n");
```

wypisuje znak `0` na standardowe wyjście.

Natomiast:

```c
return 0;
```

kończy funkcję `main` i przekazuje status zakończenia do środowiska uruchomieniowego.

```c
#include <stdio.h>

int main(void)
{
    printf("Program wykonal swoje zadanie.\n");

    return 0;
}
```

Użytkownik widzi tekst na ekranie, a środowisko otrzymuje status zakończenia równy zero.

### 7.2. Sukces i błąd

Przyjęta konwencja:

- `0` — powodzenie;
- wartość niezerowa — niepowodzenie lub inny status.

```c
int main(void)
{
    return 0;
}
```

```c
int main(void)
{
    return 1;
}
```

W realnym programie wartość zwracana powinna mieć sens dla użytkownika, skryptu lub procesu, który uruchomił program.

### 7.3. Odczytywanie statusu w terminalu

W systemach Linux i macOS powłoka udostępnia status ostatniego polecenia przez `$?`:

```sh
./hello
echo $?
```

Jeśli program zwrócił `0`, zobaczysz `0`. Jeśli zwrócił `1`, zobaczysz `1`.

W PowerShell status ostatniego uruchomionego programu natywnego jest dostępny przez:

```powershell
.\hello.exe
$LASTEXITCODE
```

W klasycznym `cmd.exe` można użyć:

```bat
hello.exe
echo %ERRORLEVEL%
```

**Zależność platformowa:** sposób odczytu statusu w terminalu zależy od powłoki i systemu operacyjnego. Sam mechanizm zwracania statusu z `main` należy do modelu programu hostowanego w C.

### 7.4. `EXIT_SUCCESS` i `EXIT_FAILURE`

Nagłówek `stdlib.h` definiuje makra `EXIT_SUCCESS` oraz `EXIT_FAILURE`.

```c
#include <stdlib.h>

int main(void)
{
    return EXIT_SUCCESS;
}
```

albo:

```c
#include <stdlib.h>

int main(void)
{
    return EXIT_FAILURE;
}
```

`EXIT_SUCCESS` oznacza powodzenie, a `EXIT_FAILURE` niepowodzenie. Są to czytelne nazwy standardowych statusów zakończenia.

---

## 8. Kompilacja i uruchamianie programu

### 8.1. Kompilacja przez GCC

Załóżmy, że plik nazywa się `hello.c`.

W terminalu przejdź do katalogu, w którym znajduje się plik, a następnie wykonaj:

```sh
gcc hello.c -o hello
```

Znaczenie polecenia:

- `gcc` — uruchamia sterownik kompilatora GCC;
- `hello.c` — wskazuje plik źródłowy;
- `-o hello` — określa nazwę pliku wynikowego.

W systemach Linux i macOS uruchomisz program poleceniem:

```sh
./hello
```

W Windows, jeśli używasz GCC z MSYS2 lub MinGW, wynik często będzie miał nazwę `hello.exe`.

PowerShell:

```powershell
.\hello.exe
```

Powłoka MSYS2:

```sh
./hello.exe
```

### 8.2. Kompilacja przez Clang

Jeśli masz zainstalowany Clang:

```sh
clang hello.c -o hello
```

Sposób uruchamiania zależy od systemu i formatu pliku wynikowego, tak samo jak przy GCC.

### 8.3. Wybór standardu C

Warto przyzwyczaić się do jawnego wskazywania standardu języka.

GCC:

```sh
gcc -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello
```

Clang:

```sh
clang -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello
```

| Opcja        | Znaczenie                                                                                                  |
| ------------ | ---------------------------------------------------------------------------------------------------------- |
| `-std=c17`   | Wybiera dialekt C17.                                                                                       |
| `-Wall`      | Włącza szeroki zestaw często przydatnych ostrzeżeń.                                                        |
| `-Wextra`    | Włącza dodatkowe ostrzeżenia.                                                                              |
| `-Wpedantic` | Zgłasza ostrzeżenia dotyczące niezgodności z wybranym standardem w zakresie obsługiwanym przez kompilator. |
| `-o hello`   | Ustawia nazwę pliku wynikowego.                                                                            |

`-Wall` nie oznacza dosłownie „wszystkie możliwe ostrzeżenia”. To nazwa zestawu ostrzeżeń wybranego przez GCC lub Clang.

Na potrzeby kursu używaj tych opcji podczas nauki, ponieważ pomagają zauważać problemy wcześniej.

### 8.4. Wybór standardu a dostępność kompilatora

Opcja `-std=c17` mówi kompilatorowi, według jakiego dialektu C ma analizować kod. Nie gwarantuje jednak, że każdy kompilator i każda biblioteka na każdej platformie implementują wszystkie możliwości standardu w identyczny sposób.

W dalszej nauce będziemy rozróżniać:

- wymagania standardu C;
- rozszerzenia konkretnego kompilatora;
- możliwości biblioteki standardowej;
- funkcje systemu operacyjnego;
- funkcje SDK producenta mikrokontrolera.

---

## 9. Ostrzeżenia i błędy kompilatora

### 9.1. Błąd kompilacji

Błąd oznacza, że kompilator nie może poprawnie przetworzyć programu lub wygenerować wymaganego wyniku.

```c
#include <stdio.h>

int main(void)
{
    printf("Hello\n")
    return 0;
}
```

Brakuje średnika po `printf`.

Kompilator może zgłosić komunikat podobny do:

```text
error: expected ';' before 'return'
```

Dokładna treść i wskazana linia zależą od kompilatora. Komunikat często pokazuje miejsce, w którym kompilator zauważył problem, a niekoniecznie dokładne miejsce, w którym problem powstał.

### 9.2. Ostrzeżenie

Ostrzeżenie informuje o podejrzanym lub potencjalnie błędnym kodzie. Program może mimo niego zostać skompilowany.

```c
#include <stdio.h>

int main(void)
{
    int value;

    printf("Program dziala.\n");

    return 0;
}
```

Niektóre konfiguracje kompilatora mogą zgłosić ostrzeżenie, jeśli zmienna `value` jest nieużywana.

- błąd zwykle blokuje wygenerowanie poprawnego pliku wynikowego;
- ostrzeżenie może pozwolić na kompilację, ale sygnalizuje coś, co należy sprawdzić.

Nie ignoruj ostrzeżeń tylko dlatego, że program się uruchamia.

### 9.3. Ostrzeżenie nie zawsze oznacza błąd

Kompilator nie zna wszystkich intencji autora. Może zgłosić ostrzeżenie dotyczące kodu, który jest celowy, albo nie zgłosić problemu, którego nie potrafi wykryć.

Dlatego:

1. przeczytaj komunikat;
2. ustal, której części kodu dotyczy;
3. zrozum przyczynę;
4. popraw kod albo świadomie uzasadnij wyjątek;
5. nie wyłączaj ostrzeżeń tylko po to, aby zniknęły z terminala.

### 9.4. Przykład nieużywanej zmiennej

```c
#include <stdio.h>

int main(void)
{
    int number = 42;

    puts("Witaj!");

    return 0;
}
```

Zmienna `number` nie jest używana. Kompilator może zwrócić uwagę na ten fakt.

Poprawienie przykładu może polegać na usunięciu niepotrzebnej zmiennej:

```c
#include <stdio.h>

int main(void)
{
    puts("Witaj!");

    return 0;
}
```

Kod powinien zawierać tylko elementy, które mają uzasadnioną rolę.

---

## 10. Komentarze w C

Komentarze są fragmentami kodu źródłowego przeznaczonymi dla ludzi. Kompilator nie traktuje ich jako wykonywalnych instrukcji programu.

### 10.1. Komentarz jednoliniowy `//`

```c
// To jest komentarz.
```

Wszystko od `//` do końca danego wiersza jest komentarzem.

```c
#include <stdio.h>

int main(void)
{
    // Wypisujemy powitanie.
    puts("Witaj!");

    return 0;
}
```

Komentarz może znajdować się również za instrukcją:

```c
return 0; // Program zakonczyl sie poprawnie.
```

### 10.2. Komentarz wieloliniowy `/* ... */`

```c
/*
    To jest komentarz,
    który zajmuje kilka linii.
*/
```

Przykład:

```c
#include <stdio.h>

/*
    Pierwszy program w C.
    Wypisuje komunikat i kończy działanie.
*/
int main(void)
{
    puts("Moj pierwszy program.");

    return 0;
}
```

### 10.3. Komentarze nie są zagnieżdżane

Nie próbuj umieszczać komentarza wieloliniowego wewnątrz drugiego komentarza tego samego rodzaju:

```c
/*
    Komentarz zewnetrzny

    /*
        To nie jest poprawny sposob zagniezdzania.
    */
*/
```

Komentarz `/* ... */` nie jest zagnieżdżany. Pierwsze napotkane `*/` kończy komentarz.

### 10.4. Komentarz powinien wyjaśniać „dlaczego”

Dobry komentarz:

```c
// Status 1 oznacza blad inicjalizacji w konwencji tego programu.
return 1;
```

Mniej przydatny komentarz:

```c
// Zwracamy 1.
return 1;
```

Drugi komentarz tylko powtarza kod. Dobry komentarz powinien wyjaśniać intencję, ograniczenie, powód nietypowego rozwiązania lub ważną zależność.

Nie komentuj każdej oczywistej instrukcji. Komentarze powinny poprawiać zrozumienie programu.

### 10.5. Komentarze a kod wykonywalny

```c
#include <stdio.h>

int main(void)
{
    // puts("Ten tekst nie zostanie wypisany.");

    puts("Ten tekst zostanie wypisany.");

    return 0;
}
```

Wywołanie `puts` zamienione w komentarz nie zostanie wykonane.

---

## 11. Kompletny przykład — kilka komunikatów

```c
#include <stdio.h>

int main(void)
{
    /*
        Program demonstracyjny:
        - wypisuje kilka komunikatow,
        - pokazuje roznice miedzy puts i printf,
        - konczy sie statusem sukcesu.
    */

    puts("================================");
    puts("       Moj pierwszy program");
    puts("================================");

    printf("Napis wypisany przez printf.\n");
    puts("Napis wypisany przez puts.");

    return 0;
}
```

Przykładowy wynik:

```text
================================
       Moj pierwszy program
================================
Napis wypisany przez printf.
Napis wypisany przez puts.
```

### 11.1. Co dzieje się po kolei?

1. `#include <stdio.h>` udostępnia deklaracje funkcji wejścia/wyjścia.
2. Środowisko uruchomieniowe rozpoczyna wykonanie programu od `main`.
3. Pierwsze `puts` wypisuje linię znaków i dodaje nową linię.
4. Kolejne `puts` wypisują następne linie.
5. `printf` wypisuje tekst zakończony `\n`.
6. Ostatnie `puts` wypisuje komunikat i dodaje nową linię.
7. `return 0` kończy `main` statusem sukcesu.

---

## 12. Pierwszy program a embedded

Na pierwszy rzut oka `printf` i `puts` mogą wydawać się mało związane z mikrokontrolerami. W rzeczywistości komunikaty tekstowe są przydatne podczas diagnostyki firmware.

Przykładowe komunikaty mogą informować o:

- rozpoczęciu inicjalizacji urządzenia;
- wykryciu błędu czujnika;
- zakończeniu testu pamięci;
- otrzymaniu danych przez UART;
- wykryciu niepoprawnej konfiguracji;
- uruchomieniu trybu diagnostycznego.

```c
#include <stdio.h>

int main(void)
{
    puts("Firmware start");
    puts("Initializing peripherals...");
    puts("System ready");

    return 0;
}
```

To nadal jest zwykły program hostowany. Sam fakt, że komunikaty przypominają logi firmware, nie czyni go programem dla mikrokontrolera.

### 12.1. Dlaczego `printf` nie zawsze działa na mikrokontrolerze?

W typowym programie komputerowym standardowe wyjście jest obsługiwane przez środowisko uruchomieniowe systemu operacyjnego. Może być powiązane z terminalem, konsolą lub przekierowanym strumieniem.

Mikrokontroler może nie mieć systemu operacyjnego ani terminala. Nie oznacza to, że `printf` jest niemożliwe. Oznacza to, że trzeba zapewnić odpowiednią implementację i sposób przekazywania danych.

Przykładowe rozwiązania zależne od platformy:

- przekierowanie wyjścia na UART;
- użycie semihostingu;
- wykorzystanie interfejsu debuggera;
- zapis komunikatów do bufora;
- użycie biblioteki diagnostycznej producenta.

W konkretnym SDK może istnieć gotowa konfiguracja. W innym projekcie trzeba przygotować własną obsługę wyjścia.

### 12.2. Koszt `printf` w firmware

W systemach embedded `printf` może mieć istotny koszt:

- zwiększać rozmiar firmware;
- wymagać dodatkowej pamięci;
- wykonywać kosztowne formatowanie;
- blokować wykonanie podczas przesyłania danych;
- utrudniać spełnienie ograniczeń czasowych.

Nie oznacza to, że należy zawsze unikać `printf`. Oznacza to, że trzeba świadomie zdecydować, czy jest odpowiednie dla konkretnego urządzenia.

Na małym mikrokontrolerze czasem lepiej użyć prostego, własnego mechanizmu diagnostycznego albo ograniczonej wersji funkcji formatowania.

### 12.3. Co jest standardem, a co zależy od platformy?

| Element                              | Źródło reguły                             |
| ------------------------------------ | ----------------------------------------- |
| Składnia `int main(void)`            | Standard C dla środowiska hostowanego     |
| Znaczenie `return 0` w `main`        | Standard C i model środowiska hostowanego |
| Deklaracje `printf` i `puts`         | Standardowa biblioteka C                  |
| Dostępność biblioteki na MCU         | Implementacja toolchaina i biblioteki     |
| To, gdzie trafia standardowe wyjście | Środowisko uruchomieniowe/platforma       |
| Przekierowanie `printf` na UART      | SDK, biblioteka lub kod platformowy       |
| Dostępność semihostingu              | Debugger, architektura i toolchain        |
| Fizyczne połączenie UART             | Schemat płytki i konfiguracja MCU         |

Nie zakładaj, że przykład działający na komputerze z Linuxem automatycznie zadziała na każdym mikrokontrolerze.

---

## 13. Najczęstsze błędy początkujących

### 13.1. Brak `stdio.h`

Błędny przykład:

```c
int main(void)
{
    printf("Witaj!\n");
    return 0;
}
```

Problem: brakuje nagłówka udostępniającego deklarację `printf`.

Poprawnie:

```c
#include <stdio.h>

int main(void)
{
    printf("Witaj!\n");
    return 0;
}
```

### 13.2. Brak średnika

Błędnie:

```c
puts("Witaj!")
return 0;
```

Poprawnie:

```c
puts("Witaj!");
return 0;
```

### 13.3. Brak nawiasów klamrowych

Błędnie:

```c
int main(void)
    puts("Witaj!");
    return 0;
```

Poprawnie:

```c
int main(void)
{
    puts("Witaj!");
    return 0;
}
```

### 13.4. Literówka w nazwie funkcji

Błędnie:

```c
pritnf("Witaj!\n");
```

Poprawnie:

```c
printf("Witaj!\n");
```

### 13.5. Mylenie `puts` z `printf`

`puts` nie obsługuje specyfikatorów formatujących tak jak `printf`.

```c
puts("Wynik: %d");
```

`puts` wypisze znaki `%d` dosłownie.

### 13.6. Mylenie kodu zakończenia z tekstem

```c
return 0;
```

nie wypisuje zera na ekranie.

Jeśli chcesz wypisać zero:

```c
printf("0\n");
```

Jeśli chcesz zakończyć program statusem sukcesu:

```c
return 0;
```

### 13.7. Uruchamianie pliku źródłowego zamiast programu wynikowego

Plik `hello.c` zawiera kod źródłowy. Nie jest zwykle bezpośrednio uruchamiany jak program wykonywalny.

Najpierw kompilujesz:

```sh
gcc hello.c -o hello
```

Dopiero potem uruchamiasz:

```sh
./hello
```

### 13.8. Nieczytanie komunikatu kompilatora

Jeżeli kompilacja się nie powiedzie, nie poprawiaj losowo kodu. Przeczytaj komunikat:

- jaki plik wskazano;
- jaki numer linii podano;
- jaki rodzaj problemu zgłoszono;
- czy problem dotyczy bieżącej linii, czy wcześniejszego fragmentu.

Kompilator jest narzędziem diagnostycznym. Naucz się czytać jego komunikaty.

---

## 14. Standard C a środowisko uruchomieniowe

W tej lekcji pojawiło się kilka pojęć, które trzeba od siebie oddzielić.

### 14.1. Standard C

Standard języka określa między innymi:

- składnię funkcji;
- zasady deklarowania i wywoływania funkcji;
- znaczenie instrukcji `return`;
- standardowe nagłówki i interfejsy biblioteki;
- reguły działania programu w określonym modelu środowiska.

### 14.2. Kompilator i toolchain

GCC, Clang lub kompilator producenta MCU odpowiadają za przetworzenie kodu zgodnie z wybranym dialektem C i możliwościami danego targetu.

Toolchain może obejmować:

- kompilator;
- asembler;
- linker;
- biblioteki;
- narzędzia do analizy plików wynikowych;
- debugger.

### 14.3. System operacyjny i środowisko hostowane

Na komputerze z systemem operacyjnym środowisko uruchomieniowe zapewnia między innymi mechanizm uruchamiania programu i obsługi standardowych strumieni.

Dlatego `printf` może wypisać tekst w terminalu, jeśli standardowe wyjście programu jest z nim połączone.

### 14.4. Środowisko freestanding

W embedded często spotkasz środowisko określane jako _freestanding_. Jest to model środowiska C, w którym nie zakłada się pełnego środowiska hostowanego.

W takim środowisku:

- sposób rozpoczęcia wykonywania programu może być zależny od platformy;
- dostępność biblioteki standardowej może być ograniczona;
- standardowe wejście/wyjście może nie być dostępne;
- start programu może być obsługiwany przez kod startowy toolchaina lub projektu;
- `main` może być wywoływane przez kod startowy, jeśli tak zaprojektowano środowisko.

Nie należy bezrefleksyjnie przenosić wszystkich zasad programu konsolowego na firmware. Szczegóły środowisk freestanding omówimy szerzej w części poświęconej kompilacji, pamięci i mikrokontrolerom.

---

## 15. Ćwiczenia praktyczne

Wykonuj ćwiczenia samodzielnie. Najpierw spróbuj rozwiązać zadanie bez patrzenia na przykładowe rozwiązanie.

### Ćwiczenie 1 — pierwszy komunikat

Utwórz plik `exercise_01.c`, który:

1. dołącza `stdio.h`;
2. zawiera funkcję `main`;
3. wypisuje tekst `Ucze sie jezyka C`;
4. kończy się statusem sukcesu.

Wymagania: użyj `puts`, zastosuj czytelne wcięcia i jawnie zwróć `0`.

### Ćwiczenie 2 — kilka linii

Napisz program wypisujący:

```text
Jestem na poczatku nauki C.
Poznaje strukture programu.
Ucze sie kompilowac kod.
```

Wykorzystaj co najmniej dwa wywołania `printf` i jedno `puts`.

### Ćwiczenie 3 — porównanie funkcji

Napisz program, w którym:

1. `printf` wypisze tekst bez `\n`;
2. `puts` wypisze kolejny tekst;
3. kolejne `printf` rozpocznie nową linię.

Przed uruchomieniem przewidź dokładny wynik. Następnie sprawdź, czy miałeś rację.

### Ćwiczenie 4 — status zakończenia

Przygotuj dwa programy:

```c
int main(void)
{
    return 0;
}
```

oraz:

```c
int main(void)
{
    return 7;
}
```

Uruchom każdy z nich i odczytaj status zakończenia w używanej powłoce.

Odpowiedz:

- Czy wartość zwrócona przez program jest automatycznie wypisywana na ekran?
- Co zobaczy proces lub skrypt, który uruchomił program?
- Czy `7` ma uniwersalne znaczenie błędu dla wszystkich programów?

### Ćwiczenie 5 — naprawianie błędów

Znajdź i popraw błędy w programie:

```c
#include <stdio.h>

void main()
{
    printf("Moj program")
    puts("Dziala")
    return 0;
}
```

Zapisz poprawioną wersję i wyjaśnij każdą wprowadzoną zmianę.

### Ćwiczenie 6 — komentarze

Dodaj do poniższego programu:

- jeden komentarz jednoliniowy;
- jeden komentarz wieloliniowy;
- komentarz wyjaśniający, dlaczego program zwraca `0`.

```c
#include <stdio.h>

int main(void)
{
    puts("Pierwszy etap nauki C");

    return 0;
}
```

Nie opisuj komentarzem każdej instrukcji. Skup się na intencji programu.

### Ćwiczenie 7 — ostrzeżenia

Skompiluj program:

```c
#include <stdio.h>

int main(void)
{
    int unused_value = 123;

    puts("Test ostrzezen");

    return 0;
}
```

Użyj:

```sh
gcc -std=c17 -Wall -Wextra -Wpedantic exercise_07.c -o exercise_07
```

Sprawdź, czy kompilator zgłosi ostrzeżenie o nieużywanej zmiennej. Następnie usuń zmienną i skompiluj program ponownie.

### Ćwiczenie 8 — własny komunikat diagnostyczny

Napisz program udający prosty etap uruchamiania urządzenia:

```text
Device startup
Checking configuration...
Initializing system...
System ready
```

Użyj `puts` i `printf`. Dodaj komentarz opisujący, że jest to symulacja komunikatów, a nie rzeczywista inicjalizacja mikrokontrolera.

### Ćwiczenie 9 — analiza kodu

Przeczytaj program:

```c
#include <stdio.h>

int main(void)
{
    printf("A");
    puts("B");
    printf("C\n");

    return 0;
}
```

Odpowiedz:

1. Ile razy wywoływana jest funkcja `printf`?
2. Ile razy wywoływana jest funkcja `puts`?
3. Która funkcja automatycznie dodaje znak nowej linii?
4. Jaki będzie dokładny wynik?
5. Jaki status zakończenia zwróci program?

### Ćwiczenie 10 — kompilacja dwoma kompilatorami

Jeśli masz dostęp do GCC i Clang:

1. skompiluj ten sam plik przez GCC;
2. skompiluj go przez Clang;
3. użyj `-std=c17 -Wall -Wextra -Wpedantic`;
4. porównaj komunikaty;
5. uruchom oba programy i porównaj ich zachowanie.

Nie zakładaj, że identyczne komunikaty oznaczają identyczne implementacje.

---

## 16. Mini-projekt — konsolowy ekran startowy urządzenia

### Cel

Stwórz niewielki program, który symuluje ekran startowy urządzenia embedded.

Program powinien:

- wyświetlić nazwę urządzenia;
- wypisać kilka etapów inicjalizacji;
- poinformować o gotowości systemu;
- zakończyć się statusem sukcesu.

### Wymagania

1. Plik powinien nazywać się `device_startup.c`.
2. Program ma używać `stdio.h`.
3. Funkcja wejściowa ma mieć postać `int main(void)`.
4. Użyj co najmniej trzech wywołań `puts`.
5. Użyj co najmniej jednego wywołania `printf`.
6. Dodaj komentarz opisujący cel programu.
7. Zwróć `0` po poprawnym wykonaniu.

### Przykładowy wynik

```text
========================
      DEVICE START
========================
Device: Sensor Node
Checking configuration...
Initializing communication...
Initializing sensors...
System ready.
```

### Przykładowe rozwiązanie

Najpierw wykonaj projekt samodzielnie. Dopiero potem porównaj go z przykładem:

```c
#include <stdio.h>

/*
    Symulacja komunikatow wyswietlanych
    podczas uruchamiania prostego urzadzenia.
*/

int main(void)
{
    puts("========================");
    puts("      DEVICE START");
    puts("========================");

    printf("Device: %s\n", "Sensor Node");

    puts("Checking configuration...");
    puts("Initializing communication...");
    puts("Initializing sensors...");
    puts("System ready.");

    return 0;
}
```

### Co ten projekt robi, a czego nie robi?

Program jedynie wypisuje komunikaty. Nie sprawdza rzeczywistej konfiguracji, nie inicjalizuje interfejsu komunikacyjnego i nie uruchamia czujników.

To celowa symulacja. W kolejnych częściach kursu zastąpimy takie komunikaty rzeczywistą obsługą sprzętu.

---

## 17. Pytania kontrolne

Spróbuj odpowiedzieć bez zaglądania do wcześniejszych sekcji.

1. Co zawiera plik `.c`?
2. Od jakiej funkcji rozpoczyna się typowy program hostowany w C?
3. Co oznacza `int` przed nazwą `main`?
4. Co oznacza `void` w `main(void)`?
5. Dlaczego dołączamy `stdio.h`?
6. Czym różni się dyrektywa `#include` od wywołania `printf`?
7. Do czego służy `printf`?
8. Do czego służy `puts`?
9. Która z tych funkcji automatycznie dodaje znak nowej linii?
10. Co oznacza `\n`?
11. Co robi `return 0` w funkcji `main`?
12. Czy `return 0` wypisuje zero na ekran?
13. Co oznacza niezerowy kod zakończenia?
14. Czym różni się błąd kompilacji od ostrzeżenia?
15. Co robi opcja `-Wall`?
16. Czy `-Wall` oznacza wszystkie możliwe ostrzeżenia?
17. Jak skompilować program przez GCC?
18. Jak uruchomić wynikowy program w PowerShell?
19. Czym różni się komentarz `//` od `/* ... */`?
20. Dlaczego nie należy traktować `printf` jako automatycznie dostępnego kanału diagnostycznego w każdym mikrokontrolerze?

### Odpowiedzi kontrolne

1. Kod źródłowy zapisany w języku C.
2. Od funkcji `main` w typowym środowisku hostowanym.
3. Funkcja zwraca wartość typu `int`.
4. Funkcja nie przyjmuje argumentów.
5. Aby udostępnić deklaracje funkcji standardowego wejścia/wyjścia.
6. `#include` jest dyrektywą preprocesora, a `printf` wywołaniem funkcji.
7. Do wypisywania formatowanego tekstu.
8. Do wypisywania tekstu zakończonego nową linią.
9. `puts`.
10. Znak nowej linii.
11. Kończy `main` i zwraca status sukcesu.
12. Nie. Status jest przekazywany środowisku uruchomieniowemu.
13. Zwykle oznacza niepowodzenie lub inny status ustalony przez program.
14. Błąd zwykle blokuje poprawne wygenerowanie programu, ostrzeżenie sygnalizuje potencjalny problem.
15. Włącza określony zestaw często przydatnych ostrzeżeń.
16. Nie.
17. Na przykład `gcc -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello`.
18. Na przykład `.\hello.exe`.
19. Pierwszy kończy się na końcu wiersza, drugi na `*/`.
20. Mikrokontroler może nie mieć standardowego wyjścia połączonego z terminalem; potrzebna jest implementacja i konfiguracja zależna od platformy.

---

## 18. Najważniejsze pojęcia do zapamiętania

| Pojęcie                 | Znaczenie                                                                |
| ----------------------- | ------------------------------------------------------------------------ |
| Kod źródłowy            | Tekst programu zapisany w języku C.                                      |
| Plik `.c`               | Typowy plik zawierający kod źródłowy C.                                  |
| `main`                  | Funkcja wejściowa typowego programu hostowanego.                         |
| `int`                   | Typ całkowity; w nagłówku `main` określa typ zwracanej wartości.         |
| `void`                  | W tym miejscu oznacza brak parametrów funkcji.                           |
| `#include`              | Dyrektywa preprocesora dołączająca nagłówek.                             |
| `stdio.h`               | Standardowy nagłówek wejścia/wyjścia.                                    |
| `printf`                | Funkcja formatowanego wyjścia.                                           |
| `puts`                  | Funkcja wypisująca tekst i dodająca nową linię.                          |
| `\n`                    | Znak nowej linii.                                                        |
| `return 0`              | Zakończenie `main` statusem sukcesu.                                     |
| Kod zakończenia         | Status przekazywany środowisku uruchomieniowemu.                         |
| Kompilator              | Narzędzie przetwarzające kod źródłowy.                                   |
| Linker                  | Narzędzie łączące pliki obiektowe i biblioteki.                          |
| Ostrzeżenie             | Informacja o potencjalnym problemie.                                     |
| Błąd                    | Problem uniemożliwiający poprawne przetworzenie programu.                |
| Komentarz               | Tekst dla człowieka, niebędący wykonywaną instrukcją.                    |
| Środowisko hostowane    | Środowisko z usługami wymaganymi przez pełny model programu hostowanego. |
| Środowisko freestanding | Ograniczony model środowiska C, często spotykany w systemach embedded.   |

---

## 19. Checklista ukończenia lekcji

Przed przejściem dalej sprawdź, czy potrafisz wykonać wszystkie czynności:

- [ ] Utworzyć plik `.c`.
- [ ] Napisać `int main(void)`.
- [ ] Poprawnie użyć nawiasów klamrowych.
- [ ] Dołączyć `stdio.h`.
- [ ] Wypisać tekst przez `printf`.
- [ ] Wypisać tekst przez `puts`.
- [ ] Wyjaśnić działanie `\n`.
- [ ] Zwrócić status sukcesu przez `return 0`.
- [ ] Zwrócić status niezerowy i odczytać go w terminalu.
- [ ] Skompilować program przez GCC.
- [ ] Skompilować program z opcjami ostrzeżeń.
- [ ] Rozpoznać prosty błąd składni.
- [ ] Odróżnić ostrzeżenie od błędu.
- [ ] Zastosować komentarz jednoliniowy.
- [ ] Zastosować komentarz wieloliniowy.
- [ ] Wyjaśnić, dlaczego `printf` nie musi działać na MCU bez dodatkowej konfiguracji.

Jeżeli nie potrafisz jeszcze wykonać któregoś punktu, wróć do odpowiedniej sekcji i powtórz przykład.

---

## 20. Co dalej?

W lekcji 1.3 poznałeś szkielet programu C, funkcję `main`, podstawowe wyjście tekstowe, status zakończenia, kompilację oraz komentarze.

Następny temat w kolejności kursu to:

**1.4. Struktura projektu C**

W kolejnej lekcji przejdziemy od pojedynczego pliku do organizacji małego projektu. Poznasz między innymi:

- pliki źródłowe `.c`;
- pliki nagłówkowe `.h`;
- deklaracje i definicje;
- podział programu na moduły;
- relacje między plikami;
- podstawową organizację katalogów;
- dlaczego nie warto umieszczać całego projektu w jednym pliku.

To naturalny następny krok: najpierw umiesz napisać i uruchomić jeden program, a następnie nauczysz się porządkować większy kod.

---

## 21. Końcowe podsumowanie

Najważniejszy szkielet programu, który powinieneś umieć napisać z pamięci, wygląda tak:

```c
#include <stdio.h>

int main(void)
{
    puts("Witaj, swiecie!");

    return 0;
}
```

Pamiętaj o pięciu zasadach:

1. `main` jest punktem wejścia typowego programu hostowanego w C.
2. Nagłówek `stdio.h` udostępnia deklaracje funkcji takich jak `printf` i `puts`.
3. `printf` pozwala formatować wyjście, a `puts` wypisuje tekst i dodaje nową linię.
4. `return 0` przekazuje status sukcesu — nie wypisuje zera na ekran.
5. Kod, który działa w programie konsolowym, nie musi działać identycznie w środowisku mikrokontrolera.

Nie ucz się tego przykładu wyłącznie na pamięć. Zrozum, co robi każda linia, skompiluj go samodzielnie, celowo wprowadź kilka błędów i sprawdź, jak reaguje kompilator.

**Lekcja 1.3 jest ukończona, gdy potrafisz samodzielnie utworzyć, skompilować, uruchomić i wyjaśnić prosty program C.**

# 1.4. Standardy języka C

## Cel lekcji

Po przeczytaniu tego rozdziału będziesz potrafił:

- wyjaśnić, czym jest standard języka C i dlaczego istnieje;
- odróżnić C90/C95, C99, C11, C17 i C23;
- rozpoznać, które konstrukcje pochodzą z konkretnej wersji języka;
- wybrać standard kompilacji odpowiedni do projektu;
- odróżnić wymagania standardu C od rozszerzeń GCC, Clang i
  kompilatorów producentów MCU;
- korzystać z dokumentacji standardu, kompilatora i biblioteki
  standardowej;
- świadomie oceniać przenośność kodu, szczególnie w projektach
  embedded.

---

## 1. Dlaczego język C ma standard?

Wyobraź sobie, że piszesz program w C na komputerze z systemem Linux, a
następnie chcesz skompilować go na Windowsie albo na mikrokontrolerze
ARM. Czy ten sam kod powinien zachowywać się tak samo?

Właśnie temu służy standard języka C.

C jest używany na wielu platformach, przez wiele kompilatorów i w bardzo
różnych środowiskach. Bez wspólnego zestawu reguł każdy producent mógłby
inaczej interpretować podstawowe elementy języka: typy danych,
wyrażenia, wskaźniki, funkcje czy preprocesor. Program napisany dla
jednego kompilatora mógłby wtedy nie działać na innym, nawet jeśli oba
narzędzia nazywałyby swój język „C".

**Standard C opisuje wspólny kontrakt między programistą a implementacją
języka.** Określa między innymi:

- składnię języka;
- znaczenie konstrukcji i wyrażeń;
- typy danych i reguły ich konwersji;
- sposób deklarowania i definiowania obiektów oraz funkcji;
- zasady działania preprocesora;
- wymagane elementy biblioteki standardowej;
- zachowanie programu w określonych sytuacjach;
- sytuacje, w których implementacja może wybrać własne rozwiązanie
  albo nie musi go obsługiwać.

Standard nie opisuje jednak całego komputera. Nie określa na przykład,
jak skonfigurować konkretny rejestr GPIO w mikrokontrolerze STM32, jak
uruchomić kontroler DMA ani jaki adres ma rejestr timera. To zależy od
architektury procesora, producenta układu, płytki i używanego SDK.

### 1.1. Standard a implementacja

W praktyce trzeba rozróżniać kilka pojęć:

| Pojęcie                  | Co oznacza?                                               | Przykład                                      |
| ------------------------ | --------------------------------------------------------- | --------------------------------------------- |
| Standard C               | Reguły języka i biblioteki określone przez ISO/IEC        | Reguły działania `sizeof`, typów i operatorów |
| Implementacja C          | Konkretna realizacja języka przez kompilator i bibliotekę | GCC wraz z biblioteką C na danej platformie   |
| Rozszerzenie kompilatora | Funkcja wykraczająca poza wymagania standardu             | Atrybut `__attribute__((...))` w GCC          |
| ABI                      | Umowa dotycząca współpracy kodu na poziomie binarnym      | Sposób przekazywania argumentów funkcji       |
| Architektura CPU         | Cechy procesora i jego zestawu instrukcji                 | ARM Cortex-M, x86-64                          |
| SDK/HAL/RTOS             | Biblioteki i środowisko dostarczane dla platformy         | STM32 HAL, CMSIS, FreeRTOS                    |
| Płytka                   | Konkretne połączenia i elementy sprzętowe                 | LED podłączona do określonego pinu            |

Kompilator może obsługiwać standard C11, a jednocześnie oferować wiele
rozszerzeń. Nie oznacza to, że rozszerzenia te są częścią C11.

Podobnie program może być poprawny składniowo według standardu C, ale
nie dać się uruchomić na danej płytce, ponieważ brakuje odpowiedniego
sterownika, pamięci albo sprzętowego peryferium.

### 1.2. Co standard gwarantuje, a czego nie?

Standard opisuje zachowanie programu w granicach swojej specyfikacji.
Nie obiecuje, że:

- każdy typ całkowity ma identyczny rozmiar na każdej platformie;
- `int` zawsze ma 32 bity;
- wskaźnik ma zawsze 64 bity;
- bajt ma zawsze osiem bitów;
- operacje na liczbach zmiennoprzecinkowych są identyczne na każdym
  CPU;
- program z błędem pamięci będzie zachowywał się w przewidywalny
  sposób;
- każda implementacja obsługuje wszystkie opcjonalne możliwości
  standardu.

Przykładowo standard C definiuje `sizeof(char)` jako `1`, ale nie mówi,
że ten jeden bajt musi mieć osiem bitów. Liczbę bitów w bajcie opisuje
makro `CHAR_BIT` z nagłówka `<limits.h>`.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("Liczba bitow w bajcie: %d\n", CHAR_BIT);
    printf("Rozmiar char: %zu\n", sizeof(char));
    printf("Rozmiar int: %zu\n", sizeof(int));

    return 0;
}
```

Na typowym komputerze wynik może wyglądać tak:

```text
Liczba bitow w bajcie: 8
Rozmiar char: 1
Rozmiar int: 4
```

To przykład wyniku konkretnej implementacji, a nie uniwersalna obietnica
dotycząca każdej platformy.

---

## 2. Krótka historia standardów C

Język C powstał na początku lat 70. XX wieku w Bell Labs. Przez pewien
czas jego rozwój był związany przede wszystkim z praktyką
programistyczną i dokumentacją konkretnych implementacji. Wraz z rosnącą
popularnością języka potrzebne stały się wspólne, formalne zasady.

Ważnym punktem odniesienia stała się książka _The C Programming
Language_ autorstwa Briana Kernighana i Dennisa Ritchiego. Opisywany w
niej dialekt jest często nazywany **K&R C**. Nie należy jednak mylić
książki z późniejszymi standardami ISO.

Najważniejsze etapy standaryzacji:

| Wersja    | Rok  | Znaczenie                                                                  |
| --------- | ---- | -------------------------------------------------------------------------- |
| C90       | 1990 | Pierwszy standard ISO języka C                                             |
| C95       | 1995 | Poprawka do C90, między innymi rozszerzenia dotyczące znaków i lokalizacji |
| C99       | 1999 | Duży rozwój języka i biblioteki                                            |
| C11       | 2011 | Wątki, atomiki, asercje statyczne i inne mechanizmy                        |
| C17 / C18 | 2018 | Głównie poprawki i doprecyzowania C11                                      |
| C23       | 2024 | Kolejna duża rewizja języka                                                |

**Przyczyna:** generator dokumentu prawdopodobnie używa innego dialektu Markdown niż ten, w którym później wyświetlasz plik.

Jeśli generujesz książkę przez Pandoc, ustaw generowanie tabel w formacie `pipe_tables`, a nie `grid_tables`. Wtedy tabele będą poprawnie wyświetlane również w VS Code i na GitHubie.

Nazwy bywają mylące. Standard nazywany potocznie **C17** został
opublikowany jako ISO/IEC 9899:2018, dlatego można spotkać również
określenie **C18**. W praktyce nazwy C17 i C18 odnoszą się do tej samej
rewizji.

C23 również jest nazwą powszechnie używaną, mimo że publikacja standardu
ISO/IEC 9899:2024 nastąpiła w 2024 roku.

---

## 3. C90 -- fundament klasycznego C

**C90** to pierwszy formalny standard ISO języka C. Jest znany również
jako ANSI C lub C89, zależnie od kontekstu i odniesienia do procesu
standaryzacji. To bardzo ważna wersja, ponieważ przez lata stanowiła
podstawę ogromnej liczby kompilatorów, bibliotek i systemów.

C90 uporządkował język, który wcześniej był rozwijany przez praktykę i
różne implementacje.

### 3.1. Charakterystyczne cechy C90

W C90 spotkasz między innymi:

- deklaracje zmiennych na początku bloku;
- komentarze w postaci `/* ... */`;
- klasyczne typy podstawowe, takie jak `char`, `int`, `long`, `float`
  i `double`;
- funkcje i wskaźniki;
- preprocesor z dyrektywami `#include` i `#define`;
- bibliotekę standardową w znanym dziś podstawowym kształcie.

Przykład zgodny ze stylem C90:

```c
#include <stdio.h>

int main(void)
{
    int counter;
    int limit;

    counter = 0;
    limit = 3;

    while (counter < limit) {
        printf("Licznik: %d\n", counter);
        counter++;
    }

    return 0;
}
```

Zwróć uwagę, że deklaracje `counter` i `limit` znajdują się na początku
bloku, przed instrukcjami wykonywalnymi.

### 3.2. Komentarze w C90

C90 używa komentarzy blokowych:

```c
/* To jest komentarz blokowy. */
```

Zapis z dwoma ukośnikami:

```c
// To jest komentarz liniowy.
```

został wprowadzony do standardowego C w C99. Wcześniej niektóre
kompilatory go obsługiwały jako rozszerzenie, ale nie był częścią C90.

### 3.3. Deklaracje zmiennych

W C90 deklaracje lokalnych zmiennych umieszcza się na początku bloku:

```c
void process(void)
{
    int value;
    int result;

    value = 10;
    result = value * 2;

    printf("%d\n", result);
}
```

W C99 można już deklarować zmienną w miejscu, w którym jest potrzebna:

```c
void process(void)
{
    int value = 10;

    printf("%d\n", value);

    int result = value * 2;
    printf("%d\n", result);
}
```

Ten drugi przykład nie jest zgodny z ograniczeniami składniowymi C90.

### 3.4. Kiedy spotkasz C90?

C90 ma dziś przede wszystkim znaczenie historyczne i kompatybilnościowe.
Możesz jednak natknąć się na starsze projekty, narzędzia lub środowiska,
które wymagają bardzo konserwatywnego podzbioru C.

W embedded starszy kompilator lub narzędzie producenta może mieć
ograniczone wsparcie dla nowszych wersji języka. W takim przypadku
znajomość C90 pomaga zrozumieć, dlaczego pewne konstrukcje nie są
akceptowane.

---

## 4. C95 -- poprawka do C90

**C95** nie jest zwykle traktowany jako zupełnie nowa generacja języka.
To poprawka do standardu C90, znana jako Amendment 1.

Rozszerzała między innymi możliwości obsługi znaków międzynarodowych i
lokalizacji. Wprowadzono lub rozwinięto mechanizmy związane z szerokimi
znakami oraz obsługą różnych zestawów znaków.

W praktyce programista początkujący rzadko wybiera osobny tryb „C95".
Większość współczesnych kompilatorów oferuje tryby C90/C89, C99 i
nowsze.

Warto jednak wiedzieć, że C95 istnieje, ponieważ dokumentacja
historyczna może używać tej nazwy, a niektóre funkcje biblioteki
związane z szerokimi znakami mają korzenie właśnie w tej poprawce.

---

## 5. C99 -- duży krok naprzód

**C99** wprowadził wiele funkcji, które dziś są normalną częścią
codziennego programowania w C.

To jedna z najważniejszych rewizji języka. Dodała między innymi nowe
typy całkowite, elastyczniejsze deklaracje, nowe możliwości składniowe i
rozszerzenia biblioteki standardowej.

### 5.1. Komentarze liniowe

Od C99 można używać komentarzy rozpoczynanych przez `//`:

```c
// To jest komentarz liniowy.
int temperature = 25;
```

Komentarz kończy się wraz z końcem wiersza.

### 5.2. Deklaracje w dowolnym miejscu bloku

C99 pozwala deklarować zmienne bliżej miejsca ich użycia:

```c
#include <stdio.h>

int main(void)
{
    int first = 10;

    printf("Pierwsza wartosc: %d\n", first);

    int second = 20;
    int sum = first + second;

    printf("Suma: %d\n", sum);

    return 0;
}
```

To poprawia czytelność kodu, ponieważ zmienna może być zadeklarowana
dopiero wtedy, gdy jest potrzebna.

### 5.3. Typy całkowite o określonej szerokości

C99 wprowadził nagłówek `<stdint.h>`, który udostępnia typy takie jak:

- `int8_t`, `int16_t`, `int32_t`, `int64_t`;
- `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`;
- `intptr_t` i `uintptr_t`, jeśli implementacja je udostępnia.

Przykład:

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint8_t status = 1U;
    uint32_t counter = 100000U;

    printf("Status: %u\n", (unsigned int)status);
    printf("Licznik: %lu\n", (unsigned long)counter);

    return 0;
}
```

Ważne: typy `intN_t` i `uintN_t` są dostępne, jeśli implementacja ma
odpowiedni typ o dokładnie wymaganej szerokości i bez bitów
dopełniających. Nie każda teoretycznie możliwa platforma musi
udostępniać wszystkie te typy.

W embedded typy o jawnej szerokości są bardzo przydatne, ponieważ często
pracujemy z rejestrami, protokołami i formatami danych, w których liczba
bitów ma znaczenie.

### 5.4. Typ `long long`

C99 wprowadził standardowe typy `long long` oraz `unsigned long long`,
zapewniające co najmniej 64 bity szerokości dla typu `long long`.

Nie oznacza to, że `long` ma zawsze 64 bity. Jego rozmiar zależy od
implementacji i modelu danych platformy.

### 5.5. Zmienne tablice o długości określanej w czasie wykonania

C99 wprowadził VLA (Variable Length Arrays), czyli tablice o długości
ustalanej w czasie wykonania:

```c
#include <stdio.h>

void print_values(int count)
{
    int values[count];

    for (int i = 0; i < count; ++i) {
        values[i] = i * 10;
    }

    for (int i = 0; i < count; ++i) {
        printf("%d\n", values[i]);
    }
}
```

Długość tablicy jest znana dopiero podczas działania funkcji.

**Uwaga:** obsługa VLA została w C11 pozostawiona jako możliwość
opcjonalna implementacji. Nie wszystkie kompilatory i środowiska muszą
je obsługiwać. VLA mogą też być ryzykowne w systemach embedded, jeśli
rozmiar tablicy jest duży lub niekontrolowany, ponieważ zwykle zajmują
pamięć automatyczną, często związaną ze stosem.

Nie należy zakładać, że VLA są zawsze dobrym zamiennikiem dynamicznej
alokacji pamięci.

### 5.6. Inicjalizatory oznaczone

C99 dodał inicjalizatory oznaczone, które ułatwiają inicjalizację
struktur i tablic:

```c
struct DeviceConfig {
    int baud_rate;
    int data_bits;
    int stop_bits;
};

int main(void)
{
    struct DeviceConfig config = {
        .baud_rate = 115200,
        .data_bits = 8,
        .stop_bits = 1
    };

    return config.baud_rate == 115200 ? 0 : 1;
}
```

Dzięki nazwom pól kod jest czytelniejszy. Nie trzeba pamiętać kolejności
wszystkich elementów struktury.

### 5.7. `inline`

C99 wprowadził standardowe użycie specyfikatora `inline`:

```c
static inline int square(int value)
{
    return value * value;
}
```

`inline` nie jest poleceniem, które bezwzględnie nakazuje kompilatorowi
wstawienie treści funkcji w miejsce wywołania. To wskazówka i element
reguł języka dotyczących definicji funkcji. Ostateczna decyzja o
optymalizacji należy do kompilatora.

### 5.8. Inne ważne elementy C99

Do istotnych zmian należą również:

- typ `_Bool` oraz nagłówek `<stdbool.h>` z makrami `bool`, `true` i
  `false`;
- typy zespolone;
- elastyczne tablice jako ostatni element struktury;
- deklaracje mieszane z instrukcjami;
- `restrict`, czyli kwalifikator związany z obietnicą dotyczącą
  aliasowania wskaźników;
- `long long`;
- ulepszenia biblioteki matematycznej i formatowania.

Nie musisz od razu znać wszystkich tych mechanizmów. Ważne jest, aby
rozpoznawać, że kod korzystający z nich wymaga co najmniej odpowiedniego
poziomu obsługi C99.

---

## 6. C11 -- współczesne mechanizmy języka

**C11** opublikowano w 2011 roku. Standard przyniósł między innymi
mechanizmy związane z wielowątkowością, atomikami, kontrolą wyrównania
pamięci i asercjami statycznymi.

C11 jest szczególnie interesujący dla programistów systemowych i
embedded, ale trzeba pamiętać, że część jego możliwości jest opcjonalna.

### 6.1. Asercje statyczne -- `_Static_assert`

Asercja statyczna pozwala sprawdzić warunek podczas kompilacji:

```c
#include <stdint.h>

_Static_assert(sizeof(uint32_t) == 4,
               "uint32_t musi zajmowac 4 bajty");

int main(void)
{
    return 0;
}
```

Jeżeli warunek nie jest spełniony, kompilator zgłosi błąd.

To bardzo użyteczne przy tworzeniu struktur danych, protokołów,
sterowników i kodu zależnego od rozmiarów typów.

W C23 słowo kluczowe `static_assert` jest dostępne bez podkreślenia. W
kodzie przeznaczonym dla starszych standardów używaj formy
`_Static_assert`.

### 6.2. Wyrażenie `_Generic`

C11 wprowadził `_Generic`, czyli mechanizm wyboru wyrażenia na podstawie
typu:

```c
#include <stdio.h>

#define type_name(value) \
    _Generic((value), \
        int: "int", \
        long: "long", \
        float: "float", \
        double: "double", \
        default: "inny typ")

int main(void)
{
    printf("%s\n", type_name(10));
    printf("%s\n", type_name(10.0));

    return 0;
}
```

`_Generic` jest rozstrzygany podczas kompilacji. Nie jest to dynamiczne
sprawdzanie typu w czasie działania programu.

Mechanizm bywa wykorzystywany do tworzenia makr, które dobierają
odpowiednią funkcję do typu argumentu.

### 6.3. Wyrównanie pamięci

C11 dodał standardowe mechanizmy kontroli wyrównania:

- `_Alignof` -- sprawdza wymagane wyrównanie typu;
- `_Alignas` -- określa wymagane wyrównanie obiektu.

Przykład:

```c
#include <stdalign.h>
#include <stdio.h>

int main(void)
{
    _Alignas(16) unsigned char buffer[32];

    printf("Wyrównanie int: %zu\n", _Alignof(int));
    printf("Adres bufora: %p\n", (void *)buffer);

    return 0;
}
```

Wyrównanie ma znaczenie dla wydajności i poprawności dostępu do pamięci.
Niektóre architektury mają ograniczenia dotyczące odczytu danych spod
niewyrównanych adresów.

Nie należy jednak utożsamiać wyrównania obiektu w C z pełną kontrolą nad
fizycznym rozmieszczeniem wszystkich danych w pamięci. Ostateczne
szczegóły zależą również od implementacji, ABI i platformy.

### 6.4. Atomiki i `<stdatomic.h>`

C11 wprowadził model operacji atomowych. Atomiki są ważne wtedy, gdy
wiele wątków lub kontekstów wykonania może uzyskiwać dostęp do wspólnych
danych.

Przykład prostego licznika atomowego:

```c
#include <stdatomic.h>
#include <stdio.h>

int main(void)
{
    atomic_int counter = ATOMIC_VAR_INIT(0);

    atomic_fetch_add(&counter, 1);
    atomic_fetch_add(&counter, 1);

    printf("Counter: %d\n", atomic_load(&counter));

    return 0;
}
```

Operacje atomowe pozwalają wykonywać określone odczyty i modyfikacje bez
rozdzielania ich na niebezpieczne, współbieżne kroki.

**Ważne:** atomowość nie oznacza automatycznie, że każda operacja jest
lock-free ani że jest dostępna na każdej platformie. Implementacja może
realizować atomiki przy użyciu mechanizmów programowych. W środowiskach
embedded wsparcie zależy od kompilatora, architektury i biblioteki.

Atomiki nie zastępują też zrozumienia synchronizacji, kolejności pamięci
i wyścigów danych. Do tego wrócimy w rozdziałach poświęconych
współbieżności i RTOS.

### 6.5. Wątki C11

C11 opisał opcjonalny interfejs wątków w nagłówku `<threads.h>`.
Udostępnia on między innymi typ `thrd_t`, funkcje tworzenia i kończenia
wątków oraz mechanizmy synchronizacji.

Nie każda implementacja C musi zapewniać pełną obsługę tego interfejsu.
W systemach embedded często korzysta się zamiast tego z RTOS, na
przykład FreeRTOS, albo z mechanizmów dostarczonych przez producenta.

Nie należy zakładać, że samo ustawienie `-std=c11` automatycznie zapewni
działający system wątków.

### 6.6. Anonimowe struktury i unie

C11 ustandaryzował między innymi anonimowe struktury i unie jako
elementy języka:

```c
struct Packet {
    unsigned int type;

    union {
        unsigned int number;
        float measurement;
    };
};

int main(void)
{
    struct Packet packet = {0};

    packet.type = 1;
    packet.number = 42;

    return packet.number == 42 ? 0 : 1;
}
```

Anonimowa unia pozwala odwoływać się bezpośrednio do `packet.number`,
bez dodatkowej nazwy pola pośredniego.

Przy używaniu unii trzeba rozumieć, który element jest aktualnie
zapisany i jakie reguły odczytu obowiązują. Nie jest to uniwersalny
sposób na bezpieczne reinterpretowanie dowolnych danych.

### 6.7. C11 a embedded

C11 może być bardzo przydatny w firmware, ale wsparcie poszczególnych
funkcji trzeba sprawdzić osobno.

Przykładowo:

- `_Static_assert` jest dobrym narzędziem do sprawdzania założeń o
  rozmiarach i konfiguracji;
- `_Alignas` może pomóc przy buforach DMA, jeśli wymagania platformy
  są znane;
- atomiki mogą być użyteczne w komunikacji między kontekstami
  wykonania;
- `<threads.h>` nie musi być dostępne w toolchainie dla MCU;
- obsługa atomików może zależeć od instrukcji CPU i biblioteki
  runtime.

Warto sprawdzać nie tylko deklarowaną wersję języka, ale też konkretne
możliwości implementacji.

---

## 7. C17 / C18 -- stabilizacja C11

C17, publikowany jako ISO/IEC 9899:2018 i często nazywany C18, nie
wprowadził rewolucji podobnej do C99 czy C11.

Jego głównym celem było poprawienie i doprecyzowanie wcześniejszego
standardu. Uwzględniono raporty o błędach i niejasnościach, które
pojawiły się po publikacji C11.

Można powiedzieć, że C17 to przede wszystkim bardziej dopracowana wersja
C11.

### 7.1. Czy kod C11 jest kodem C17?

W dużym uproszczeniu: kod poprawny w C11 zwykle pozostaje poprawny w
C17, ale standardy mogą doprecyzowywać zachowanie i usuwać problemy
specyfikacji. Nie należy traktować tego jako gwarancji dla każdego
programu, szczególnie jeśli korzysta z zachowań nieokreślonych,
niezdefiniowanych albo rozszerzeń kompilatora.

Najważniejsza zasada pozostaje taka sama: kod powinien opierać się na
zachowaniach gwarantowanych przez standard, a nie na przypadkowym
działaniu konkretnego kompilatora.

### 7.2. Dlaczego C17 jest często dobrym wyborem?

C17 jest rozsądnym standardem dla wielu nowych i istniejących projektów,
ponieważ:

- jest szeroko obsługiwany przez współczesne kompilatory;
- zawiera funkcje C11;
- nie wymaga przyjmowania wszystkich nowości C23;
- stanowi stabilny punkt odniesienia dla kodu przenośnego.

Jeśli projekt ma działać na wielu platformach albo korzysta z
konserwatywnego toolchaina, C17 może być praktycznym kompromisem.
Ostateczny wybór zależy jednak od wymagań projektu i wsparcia narzędzi.

---

## 8. C23 -- najnowsza duża rewizja języka

**C23** to nazwa kolejnej rewizji języka C, opublikowanej jako ISO/IEC
9899:2024. Wprowadza wiele zmian składniowych, typów i biblioteki
standardowej.

Nie oznacza to, że każdy kompilator dostępny na rynku obsługuje już
wszystkie elementy C23. Standard może być opublikowany, a implementacje
mogą wdrażać jego funkcje stopniowo.

### 8.1. `bool`, `true` i `false` jako elementy języka

W starszych standardach korzystanie z nazw `bool`, `true` i `false`
wiązało się z nagłówkiem `<stdbool.h>` i mechanizmem makr opartym na
`_Bool`.

W C23 `bool`, `true` i `false` są słowami kluczowymi języka. Prosty
przykład:

```c
#include <stdio.h>

int main(void)
{
    bool is_ready = true;

    if (is_ready) {
        puts("System gotowy");
    }

    return 0;
}
```

To jedna z widocznych zmian w codziennym kodzie.

### 8.2. `nullptr`

C23 wprowadza `nullptr` jako stałą wskaźnikową reprezentującą wskaźnik
pusty:

```c
#include <stdio.h>

int main(void)
{
    int *pointer = nullptr;

    if (pointer == nullptr) {
        puts("Wskaznik jest pusty");
    }

    return 0;
}
```

W starszym kodzie C powszechnie używa się `NULL` albo stałej całkowitej
`0` w odpowiednim kontekście wskaźnikowym. `nullptr` daje wyraźniejszą,
typowaną reprezentację pustego wskaźnika.

Nie należy mylić `nullptr` z adresem fizycznym o wartości zero ani
zakładać, że każdy sprzęt reprezentuje pusty wskaźnik identycznym
wzorcem bitów.

### 8.3. Separatory cyfr

C23 pozwala używać apostrofu jako separatora cyfr w literałach
liczbowych:

```c
#include <stdio.h>

int main(void)
{
    unsigned int buffer_size = 1'024;
    unsigned long long device_id = 12'345'678'901ULL;

    printf("%u\n", buffer_size);
    printf("%llu\n", device_id);

    return 0;
}
```

Separator poprawia czytelność dużych wartości. Nie zmienia wartości
liczby.

### 8.4. Literały binarne

C23 standaryzuje zapis literałów binarnych z prefiksem `0b` lub `0B`:

```c
unsigned int flags = 0b0000'0101;
```

Jest to wygodne w kodzie operującym na bitach, flagach i rejestrach. W
starszych standardach podobny zapis mógł być dostępny jako rozszerzenie
kompilatora, ale nie był standardowym zapisem C.

### 8.5. `#embed`

C23 wprowadza dyrektywę preprocesora `#embed`, która umożliwia włączanie
zasobów binarnych do programu na etapie przetwarzania źródła.

Może być użyteczna na przykład do osadzania małych tablic danych,
obrazów lub innych zasobów. Obsługa tej funkcji zależy od kompilatora i
jego wersji.

Nie należy zakładać, że każdy toolchain embedded obsługuje `#embed`. W
starszych środowiskach spotyka się inne rozwiązania, takie jak
generowanie pliku C z tablicą bajtów.

### 8.6. `typeof` i `typeof_unqual`

C23 standaryzuje mechanizmy `typeof` oraz `typeof_unqual`, znane
wcześniej z niektórych kompilatorów jako rozszerzenia.

Pozwalają one uzyskać typ na podstawie wyrażenia. Mogą ułatwiać
tworzenie generycznych makr i ograniczać powtarzanie nazw typów.

Przykład ideowy:

```c
int value = 10;
typeof(value) another_value = 20;
```

Dokładne reguły i ograniczenia należy sprawdzić w dokumentacji
implementacji oraz standardu. Nie należy zakładać, że kod używający
`typeof` będzie kompilował się w trybie C11 lub C17.

### 8.7. Atrybuty standardowe

C23 wprowadza standardową składnię atrybutów w podwójnych nawiasach
kwadratowych:

```c
[[deprecated("Uzyj new_function")]]
void old_function(void)
{
}
```

Atrybut `deprecated` informuje, że element jest przestarzały i nie
powinien być używany w nowym kodzie.

Wcześniej podobne możliwości były dostępne w postaci rozszerzeń
kompilatorów, na przykład atrybutów GCC lub Clang. Standardowa składnia
poprawia przenośność, o ile dana implementacja obsługuje konkretny
atrybut.

### 8.8. `constexpr`

C23 wprowadza słowo kluczowe `constexpr` dla obiektów, których wartości
mogą być wymagane jako stałe wyrażenia w odpowiednich kontekstach:

```c
constexpr int MAX_CHANNELS = 8;
```

Nie należy utożsamiać tego mechanizmu z `constexpr` w C++. To podobnie
nazwane rozwiązania w dwóch językach, ale ich reguły i zakres możliwości
są różne.

### 8.9. `_BitInt`

C23 wprowadza typy całkowite o określonej przez programistę liczbie
bitów, zapisywane z użyciem `_BitInt(N)`:

```c
_BitInt(12) sensor_value;
unsigned _BitInt(9) packed_field;
```

To zaawansowana funkcja, która może być interesująca w systemach o
ograniczonej szerokości danych, przetwarzaniu sygnałów i kodzie blisko
sprzętu.

Nie oznacza jednak, że każdy procesor ma natywne instrukcje dla dowolnej
szerokości. Implementacja może realizować takie typy w różny sposób, a
wsparcie kompilatorów jest zróżnicowane.

### 8.10. Inne zmiany C23

C23 zawiera także wiele innych zmian, między innymi:

- poprawki i rozszerzenia biblioteki standardowej;
- zmiany w regułach deklaracji i typów;
- uzupełnienia dotyczące atrybutów;
- nowe możliwości związane z typami i stałymi wyrażeniami;
- usunięcie lub zmianę niektórych przestarzałych elementów języka;
- doprecyzowania istniejących reguł.

Nie warto uczyć się C23 wyłącznie jako listy nowych słów kluczowych.
Najważniejsze jest zrozumienie, że standard rozwija język, ale nie
zmienia podstawowych zasad dobrego programowania: jawnych założeń,
kontroli pamięci, czytelności i testowania.

---

## 9. Jak wybrać standard kompilacji?

Nie ma jednej wersji C, która będzie najlepsza dla każdego projektu.

Wybór zależy od:

1.  wymagań projektu;
2.  kompilatora i jego wersji;
3.  biblioteki standardowej;
4.  platformy docelowej;
5.  zależności zewnętrznych;
6.  wymagań dotyczących przenośności i utrzymania kodu.

### 9.1. Przykładowe kryteria wyboru

---

Sytuacja Rozsądny punkt wyjścia

---

Nauka podstaw języka i szeroka C11 lub C17
kompatybilność

Nowy projekt na współczesnym C17 albo C23, zależnie od wymagań
GCC/Clang

Projekt korzystający z funkcji C11 C11 lub nowszy

Starszy toolchain embedded Standard faktycznie obsługiwany
przez narzędzie

Biblioteka przeznaczona dla wielu Konserwatywny standard i testy na
kompilatorów kilku implementacjach

Kod utrzymywany przez długi czas Standard obsługiwany przez cały
wymagany okres życia projektu

---

Dla nauki warto rozumieć C11 i C17, a następnie poznawać C23. Dzięki
temu łatwiej odróżnisz podstawowe mechanizmy języka od nowości
wprowadzonych później.

### 9.2. GCC -- wybór standardu

W GCC standard można wskazać opcją `-std`.

Przykłady:

```bash
gcc -std=c90 -Wall -Wextra -pedantic-errors main.c -o program
gcc -std=c99 -Wall -Wextra -pedantic-errors main.c -o program
gcc -std=c11 -Wall -Wextra -pedantic-errors main.c -o program
gcc -std=c17 -Wall -Wextra -pedantic-errors main.c -o program
gcc -std=c23 -Wall -Wextra -pedantic-errors main.c -o program
```

W zależności od wersji GCC dostępna nazwa trybu C23 może być inna lub
wsparcie może być niepełne. W starszych wersjach GCC spotyka się opcję
`-std=c2x`, która była używana w okresie rozwoju przyszłego C23.

Dlatego przed użyciem konkretnej opcji sprawdź wersję kompilatora i jego
dokumentację.

Warto również znać:

```bash
gcc --version
gcc -std=c17 -dM -E - < /dev/null
```

Druga komenda wypisuje predefiniowane makra preprocesora. Wśród nich
znajduje się `__STDC_VERSION__`, jeśli implementacja je definiuje.

### 9.3. Clang -- wybór standardu

Clang również korzysta z opcji `-std`:

```bash
clang -std=c17 -Wall -Wextra -pedantic-errors main.c -o program
```

Dla C23 można użyć trybu obsługiwanego przez konkretną wersję Clang. Tak
samo jak w GCC, sama możliwość podania opcji nie oznacza pełnej
implementacji wszystkich funkcji standardu.

### 9.4. Kompilatory producentów mikrokontrolerów

W projektach embedded możesz używać między innymi:

- Arm Compiler;
- IAR C/C++ Compiler;
- kompilatorów Microchip;
- kompilatorów dostarczanych z SDK producenta;
- GCC w wariantach cross-compilation.

Przykładowy toolchain może mieć nazwę w rodzaju `arm-none-eabi-gcc`.
Jest to kompilator GCC skonfigurowany do generowania kodu dla celu ARM
bare-metal.

W takim środowisku trzeba sprawdzić nie tylko obsługę `-std=c11`, ale
również:

- wersję kompilatora;
- dostępność nagłówków biblioteki standardowej;
- obsługę atomików;
- model pamięci i ABI;
- dostępność funkcji biblioteki C;
- ograniczenia wynikające z platformy.

Niektóre projekty używają bibliotek ograniczonych, na przykład wariantów
newlib-nano. To może wpływać na dostępne funkcje i rozmiar programu, ale
nie zmienia automatycznie samej składni języka C.

---

## 10. Standard a rozszerzenia kompilatora

To jedno z najważniejszych rozróżnień w całym kursie.

Kompilator może oferować funkcje, których nie ma w wybranym standardzie.
Takie funkcje nazywamy **rozszerzeniami kompilatora**.

Przykładem są atrybuty GCC:

```c
#include <stdint.h>

uint32_t read_register(void)
    __attribute__((noinline));
```

`__attribute__((noinline))` jest rozszerzeniem GCC, obsługiwanym także
przez niektóre inne kompilatory. Nie jest to składnia z C90, C99, C11
ani C17.

Inny przykład to niektóre wbudowane funkcje kompilatora, na przykład:

```c
unsigned int count_bits(unsigned int value)
{
    return (unsigned int)__builtin_popcount(value);
}
```

`__builtin_popcount` jest wbudowaną funkcją GCC/Clang, a nie funkcją
biblioteki standardowej C.

### 10.1. Dlaczego rozszerzenia są użyteczne?

Rozszerzenia często umożliwiają:

- dostęp do instrukcji procesora;
- optymalizację kodu;
- kontrolę rozmieszczenia danych;
- obsługę przerwań;
- definiowanie sekcji pamięci;
- integrację z linker script;
- korzystanie z funkcji specyficznych dla platformy.

W embedded rozszerzenia bywają niezbędne. Przykładowo atrybuty funkcji
mogą służyć do wskazania procedury obsługi przerwania albo umieszczenia
kodu w specjalnej sekcji.

### 10.2. Dlaczego rozszerzenia mogą być problemem?

Kod oparty na rozszerzeniach może być trudniejszy do przeniesienia.

Załóżmy, że używasz atrybutu GCC do umieszczenia funkcji w określonej
sekcji:

```c
void startup_handler(void)
    __attribute__((section(".startup")));
```

Inny kompilator może nie rozumieć tej składni albo wymagać innego
zapisu.

Dlatego w większych projektach warto izolować zależności od kompilatora:

```c
#if defined(__GNUC__)
    #define PROJECT_SECTION(name) __attribute__((section(name)))
#else
    #define PROJECT_SECTION(name)
#endif

void startup_handler(void) PROJECT_SECTION(".startup");
```

To tylko przykład. W rzeczywistym projekcie trzeba ustalić zachowanie
dla każdego wspieranego toolchaina. Pusta definicja makra nie zawsze
jest bezpiecznym zamiennikiem atrybutu, ponieważ może usunąć ważne
wymaganie dotyczące rozmieszczenia kodu.

**Dobra praktyka:** rozszerzenia powinny być świadomą decyzją
architektoniczną, a nie przypadkowym efektem kopiowania kodu z
internetu.

---

## 11. Makro `__STDC_VERSION__` -- sprawdzanie wersji standardu

Implementacje zgodne z odpowiednimi wersjami C definiują makro
`__STDC_VERSION__`, które pozwala sprawdzić wersję standardu w kodzie
preprocesora.

Typowe wartości:

Standard `__STDC_VERSION__`

---

C95 `199409L`
C99 `199901L`
C11 `201112L`
C17/C18 `201710L`
C23 `202311L`

Dla C90 makro to nie jest standardowo wymagane.

Przykład:

```c
#include <stdio.h>

int main(void)
{
#ifdef __STDC_VERSION__
    printf("Wersja standardu: %ld\n",
           (long)__STDC_VERSION__);
#else
    puts("Brak makra __STDC_VERSION__");
#endif

    return 0;
}
```

Można też używać tego makra do warunkowego włączania fragmentów kodu:

```c
#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 201112L

_Static_assert(sizeof(int) >= 2,
               "int jest zbyt maly");

#else

typedef char int_must_have_at_least_two_bytes[
    (sizeof(int) >= 2) ? 1 : -1
];

#endif
```

W praktyce nie należy jednak tworzyć skomplikowanego systemu warunków
bez potrzeby. Jeśli projekt wymaga C11, lepiej jawnie ustawić C11 w
konfiguracji kompilacji i zakończyć konfigurację błędem, gdy toolchain
nie spełnia wymagań.

### 11.1. Makro a rzeczywista obsługa funkcji

`__STDC_VERSION__` informuje o deklarowanej wersji języka, ale nie
odpowiada na wszystkie pytania o możliwości implementacji.

Przykładowo:

- część funkcji C11 jest opcjonalna;
- obsługa biblioteki może zależeć od platformy;
- kompilator może mieć błędy implementacyjne;
- rozszerzenia mogą być dostępne niezależnie od standardu.

Do sprawdzania konkretnych możliwości służą również inne makra,
dokumentacja kompilatora oraz testy kompilacyjne.

---

## 12. Dokumentacja standardu i dokumentacja kompilatora

Dobry programista C powinien umieć znaleźć odpowiedź w dokumentacji,
zamiast polegać wyłącznie na przypadkowych przykładach z internetu.

Warto rozróżniać trzy poziomy dokumentacji.

### 12.1. Dokumentacja standardu ISO C

Standard ISO opisuje formalne reguły języka. To źródło rozstrzygające,
gdy chcesz wiedzieć, co gwarantuje dana wersja C.

Oficjalne standardy ISO są publikacjami normatywnymi i zwykle są
dostępne odpłatnie. W praktyce można korzystać również z publicznych
materiałów WG14, projektów standardu i dokumentów dotyczących raportów o
błędach.

Przydatne miejsca:

- ISO -- katalog standardów: <https://www.iso.org/>
- WG14 -- komitet odpowiedzialny za język C:
  <https://www.open-std.org/jtc1/sc22/wg14/>
- projekty i dokumenty WG14:
  <https://www.open-std.org/jtc1/sc22/wg14/www/docs/>

Projekt standardu jest bardzo wartościowy, ale należy pamiętać, że
projekt roboczy nie zawsze jest identyczny z ostatecznie opublikowanym
dokumentem ISO.

### 12.2. Dokumentacja GCC

Dokumentacja GCC opisuje zachowanie konkretnego kompilatora, jego opcje,
rozszerzenia i ograniczenia.

Przydatne sekcje:

- <https://gcc.gnu.org/onlinedocs/>
- <https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html>

Szukaj tam informacji o:

- `-std`;
- `-Wall`, `-Wextra`, `-Wpedantic`;
- rozszerzeniach GNU C;
- predefiniowanych makrach;
- obsłudze konkretnych funkcji standardu.

### 12.3. Dokumentacja Clang

Dokumentacja Clang:

- <https://clang.llvm.org/docs/>
- <https://clang.llvm.org/docs/UsersManual.html>

Jest przydatna do sprawdzania opcji kompilacji, diagnostyki, obsługi
standardów i rozszerzeń.

### 12.4. Dokumentacja producenta MCU

W embedded dokumentacja kompilatora to dopiero początek. Potrzebujesz
również dokumentacji:

- architektury procesora;
- konkretnego mikrokontrolera;
- biblioteki producenta;
- płytki rozwojowej;
- debuggera i narzędzi programistycznych.

Przykładowo standard C może określać, jak działa operator `&`, ale nie
powie Ci, pod jakim adresem znajduje się rejestr GPIO konkretnego
mikrokontrolera.

---

## 13. Standard C w praktyce embedded

W systemach embedded wybór standardu ma znaczenie, ale nie powinien być
oderwany od całego toolchaina.

Wyobraź sobie projekt sterownika czujnika, który ma działać na dwóch
mikrokontrolerach. Kod zawiera:

- logikę przetwarzania pomiarów;
- struktury przechowujące konfigurację;
- bufor komunikacyjny;
- sterownik UART;
- obsługę przerwań;
- kod inicjalizacji sprzętu.

Nie wszystkie te części mają takie same wymagania.

### 13.1. Kod niezależny od sprzętu

Logika obliczeń może być napisana w standardowym C:

```c
#include <stdint.h>

uint16_t calculate_average(uint16_t first, uint16_t second)
{
    return (uint16_t)(((uint32_t)first + second) / 2U);
}
```

Ta funkcja nie odwołuje się do rejestrów ani funkcji konkretnego MCU.
Jej przenośność jest znacznie większa niż kodu sterownika sprzętowego.

### 13.2. Kod zależny od platformy

Dostęp do rejestru sprzętowego może wymagać nagłówka producenta:

```c
#include "device_registers.h"

void enable_peripheral_clock(void)
{
    PERIPHERAL_CLOCK_REG |= PERIPHERAL_CLOCK_ENABLE;
}
```

Nazwy w tym przykładzie są symboliczne i zależą od konkretnego SDK. Nie
jest to uniwersalny kod C dla dowolnego mikrokontrolera.

Sam operator `|=` jest standardowym elementem języka C. Znaczenie
`PERIPHERAL_CLOCK_REG` oraz wymagania dotyczące dostępu do rejestru
wynikają już z platformy.

### 13.3. `volatile` nie jest zamiennikiem atomików

W kodzie embedded często spotkasz:

```c
volatile unsigned int *status_register;
```

`volatile` informuje kompilator, że dostęp do obiektu ma szczególne
znaczenie i nie powinien być usuwany lub traktowany jak zwykły dostęp do
niezmiennej wartości.

Jest często używany przy rejestrach sprzętowych i danych zmienianych
poza normalnym przepływem programu.

Jednak `volatile`:

- nie gwarantuje atomowości operacji;
- nie zapewnia synchronizacji między wątkami;
- nie rozwiązuje automatycznie wyścigów danych;
- nie zastępuje barier pamięci wymaganych przez architekturę lub
  urządzenie.

To ważne rozróżnienie. Szczegóły omówimy w rozdziałach poświęconych
wskaźnikom, pamięci, przerwaniom i współbieżności.

### 13.4. Co jest przenośne?

Przy analizie kodu embedded zadaj sobie pytania:

1.  Czy ta konstrukcja jest częścią standardu C?
2.  Czy wymaga rozszerzenia kompilatora?
3.  Czy zależy od architektury CPU?
4.  Czy zależy od konkretnego MCU?
5.  Czy pochodzi z SDK, HAL albo RTOS?
6.  Czy wymaga określonego połączenia na płytce?

Takie rozdzielenie ułatwia przenoszenie kodu i diagnozowanie problemów.

---

## 14. Ostrzeżenia kompilatora i rygor standardu

Kompilator może zaakceptować kod, który nie jest w pełni zgodny z
wybranym standardem, szczególnie jeśli pozwalają na to jego
rozszerzenia.

Dlatego przy nauce warto korzystać z ostrzeżeń.

Dla GCC przykładowa komenda:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -pedantic-errors \
    -O0 -g main.c -o program
```

Znaczenie opcji:

---

Opcja Znaczenie

---

`-std=c17` Wybiera dialekt C17

`-Wall` Włącza wiele przydatnych ostrzeżeń

`-Wextra` Włącza dodatkowe ostrzeżenia

`-Wpedantic` Ostrzega o odstępstwach od
wybranego standardu w określonych
sytuacjach

`-pedantic-errors` Zamienia część diagnostyki
pedantycznej w błędy

`-O0` Wyłącza typowe optymalizacje

`-g` Dodaje informacje debugowania

---

`-Wall` nie oznacza dosłownie wszystkich możliwych ostrzeżeń. To zestaw
wybrany przez GCC.

Warto też pamiętać, że ostrzeżenia nie są dowodem poprawności programu.
Kompilator może nie wykryć błędu logicznego, wyścigu danych ani
wszystkich problemów z pamięcią.

### 14.1. Dlaczego warto testować kod na więcej niż jednym kompilatorze?

Jeśli kod kompiluje się w GCC, nie oznacza to automatycznie, że
skompiluje się w Clang lub kompilatorze producenta MCU.

Testowanie na różnych implementacjach może ujawnić:

- użycie rozszerzeń specyficznych dla kompilatora;
- niejawne założenia dotyczące rozmiarów typów;
- niepoprawne deklaracje;
- problemy z nagłówkami;
- różnice w diagnostyce;
- zależności od niegwarantowanego zachowania.

Ważne jest jednak, aby testować na kompilatorach, które rzeczywiście
wspierają docelową platformę. Sam fakt, że kod kompiluje się na
komputerze x86-64, nie dowodzi jego poprawności na mikrokontrolerze.

---

## 15. Zachowanie zdefiniowane, niezdefiniowane i zależne od implementacji

To rozróżnienie jest kluczowe dla bezpiecznego programowania w C.

### 15.1. Zachowanie zdefiniowane przez standard

Jeżeli standard określa zachowanie danej konstrukcji, poprawny program
może na nim polegać.

Przykładowo dodawanie dwóch wartości typu `int`, jeśli wynik mieści się
w zakresie tego typu, ma określone reguły.

### 15.2. Zachowanie niezdefiniowane (Undefined Behavior, UB)

Undefined Behavior oznacza, że standard nie nakłada wymagań na
zachowanie programu w danej sytuacji.

Przykład:

```c
int values[3] = {10, 20, 30};
int result = values[5];
```

Odczyt poza zakresem tablicy powoduje niezdefiniowane zachowanie.

Nie można zakładać, że program zwróci zero, odczyta „jakąś następną
zmienną" albo zawsze się zawiesi. Kompilator może optymalizować kod przy
założeniu, że program nie wykonuje operacji powodujących UB.

### 15.3. Zachowanie zależne od implementacji

W niektórych miejscach standard pozwala implementacji wybrać określony
sposób działania. Implementacja powinna taki wybór udokumentować.

Przykładem mogą być pewne właściwości typów całkowitych i reprezentacji
danych.

To nie jest to samo co UB. Zachowanie zależne od implementacji może być
przewidywalne dla konkretnego kompilatora i platformy, o ile znamy jego
dokumentację.

### 15.4. Zachowanie nieokreślone (Unspecified Behavior)

Standard może również dopuszczać kilka możliwości bez wymagania, aby
implementacja dokumentowała, którą wybierze.

Nie należy mylić tego pojęcia z zachowaniem niezdefiniowanym. To osobne
kategorie.

Te rozróżnienia będą wracać w kolejnych rozdziałach, zwłaszcza przy
wskaźnikach, konwersjach typów, kolejności ewaluacji i pamięci.

---

## 16. Czego nie należy mylić ze standardem C?

W praktyce łatwo pomieszać kilka warstw.

### Przykład: `uint32_t`

- `uint32_t` jest nazwą typu udostępnianą przez `<stdint.h>`, jeśli
  implementacja ma odpowiedni typ dokładnie 32-bitowy.
- Nagłówek i reguły tego typu są częścią standardu od C99.
- To, jak procesor wykonuje operacje na tym typie, zależy od
  architektury i kompilatora.
- To, czy typ jest wygodny do mapowania rejestru, zależy także od
  wymagań sprzętu.

### Przykład: obsługa przerwania

- Standard C nie definiuje uniwersalnego mechanizmu przerwań
  sprzętowych.
- Kompilator może udostępniać rozszerzenie do deklarowania funkcji
  obsługi przerwania.
- MCU określa wektory przerwań i sposób ich działania.
- SDK może dostarczać gotowe nazwy i funkcje.
- Płytka i schemat określają, jakie źródła przerwań są fizycznie
  podłączone.

### Przykład: `printf`

- Deklaracja i podstawowe zachowanie `printf` należą do biblioteki
  standardowej C.
- To, czy pełna obsługa formatowania jest dostępna w małym firmware,
  zależy od biblioteki i konfiguracji.
- To, dokąd trafiają znaki, zależy od środowiska: terminal, UART,
  semihosting albo własna implementacja.
- W małym MCU użycie `printf` może znacząco zwiększyć rozmiar
  programu.

To pokazuje, dlaczego znajomość standardu jest ważna, ale nie wystarcza
do zrozumienia całego systemu.

---

## 17. Ćwiczenia

Wykonuj ćwiczenia samodzielnie. Nie ograniczaj się do odczytania kodu
--- kompiluj go, zmieniaj i obserwuj komunikaty kompilatora.

### Ćwiczenie 1 -- sprawdź wersję kompilatora

1.  Uruchom `gcc --version`.
2.  Zapisz wersję GCC.
3.  Skompiluj prosty program z `-std=c90`, `-std=c99`, `-std=c11` i
    `-std=c17`.
4.  Sprawdź, czy kompilator obsługuje `-std=c23`.
5.  Zapisz różnice w komunikatach.

### Ćwiczenie 2 -- komentarze i deklaracje

Przygotuj program, który zawiera:

- komentarz `/* ... */`;
- komentarz `// ...`;
- deklarację zmiennej po instrukcji wykonywalnej.

Skompiluj go jako C90 i C99. Wyjaśnij, dlaczego wynik jest różny.

### Ćwiczenie 3 -- typy o określonej szerokości

Napisz program używający `uint8_t`, `uint16_t` i `uint32_t`.

Wyświetl ich rozmiary przez `sizeof`. Następnie sprawdź `CHAR_BIT`.

Odpowiedz: dlaczego `sizeof(uint32_t)` nie jest tym samym co liczba
bitów typu?

### Ćwiczenie 4 -- asercja statyczna

Napisz program z `_Static_assert`, który sprawdzi rozmiar wybranego
typu.

Następnie celowo zmień warunek tak, aby był fałszywy. Zaobserwuj, że
błąd pojawia się na etapie kompilacji, a nie uruchamiania programu.

### Ćwiczenie 5 -- rozszerzenie kompilatora

W GCC skompiluj program korzystający z `__builtin_popcount`.

Następnie sprawdź, czy inne środowisko kompilacyjne oferuje podobną
funkcję. Zapisz, dlaczego taki kod nie jest automatycznie przenośnym C.

### Ćwiczenie 6 -- sprawdzanie `__STDC_VERSION__`

Napisz program, który wyświetla wartość `__STDC_VERSION__`.

Skompiluj go w kilku trybach standardu. Porównaj wyniki.

### Ćwiczenie 7 -- analiza dokumentacji

Znajdź w dokumentacji GCC opis opcji `-std`.

Odpowiedz:

1.  Jakie tryby C obsługuje Twoja wersja GCC?
2.  Jaki tryb jest domyślny?
3.  Czym różni się tryb `-std=c17` od trybu GNU C17?
4.  Gdzie opisane są rozszerzenia GNU C?

### Ćwiczenie 8 -- perspektywa embedded

Znajdź dokumentację kompilatora używanego przez wybrany zestaw narzędzi
MCU.

Sprawdź:

- obsługiwane standardy C;
- dostępność `<stdint.h>`;
- dostępność `<stdatomic.h>`;
- obsługę VLA;
- sposób definiowania funkcji obsługi przerwań.

Nie zakładaj, że wszystkie te możliwości będą dostępne.

---

## 18. Mini-projekt -- program świadomy standardu

Zbuduj niewielki program, który wypisuje informacje o środowisku
kompilacji.

Program powinien:

1.  wyświetlić wartość `__STDC_VERSION__`, jeśli makro jest
    zdefiniowane;
2.  wyświetlić `CHAR_BIT`;
3.  wyświetlić rozmiary `char`, `short`, `int`, `long` i wskaźnika;
4.  użyć `_Static_assert`, jeśli kompilujesz w C11 lub nowszym;
5.  kompilować się bez błędów w C11 i C17.

Przykładowa implementacja:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    puts("Informacje o implementacji C");

#ifdef __STDC_VERSION__
    printf("__STDC_VERSION__: %ld\n",
           (long)__STDC_VERSION__);
#else
    puts("__STDC_VERSION__: brak");
#endif

    printf("CHAR_BIT: %d\n", CHAR_BIT);
    printf("sizeof(char): %zu\n", sizeof(char));
    printf("sizeof(short): %zu\n", sizeof(short));
    printf("sizeof(int): %zu\n", sizeof(int));
    printf("sizeof(long): %zu\n", sizeof(long));
    printf("sizeof(void *): %zu\n", sizeof(void *));

#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 201112L
    _Static_assert(CHAR_BIT >= 8,
                   "Implementacja musi miec co najmniej 8 bitow na bajt");
#endif

    return 0;
}
```

Skompiluj program:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -pedantic-errors \
    -O0 -g standard_info.c -o standard_info
```

Następnie uruchom go i zapisz wynik.

**Ważne:** wynik opisuje konkretną implementację, na której program
został skompilowany. Nie jest tabelą uniwersalnych rozmiarów typów dla
całego języka C.

---

## 19. Pytania kontrolne

1.  Po co powstał standard języka C?
2.  Czym różni się standard C od konkretnego kompilatora?
3.  Dlaczego C90 i C99 nie są identyczne?
4.  Jaką rolę pełni C95?
5.  Jakie istotne możliwości wprowadził C99?
6.  Co oznacza skrót VLA?
7.  Dlaczego nie każda implementacja C11 musi obsługiwać wszystkie
    funkcje opcjonalne?
8.  Do czego służy `_Static_assert`?
9.  Czym są atomiki i czy `volatile` może je zastąpić?
10. Dlaczego C17 bywa nazywany C18?
11. Jakie są przykładowe nowości C23?
12. Co oznacza opcja `-std=c17`?
13. Czy użycie GCC oznacza automatycznie, że kod jest zgodny ze
    standardem ISO C?
14. Czym różni się rozszerzenie kompilatora od funkcji standardowej?
15. Do czego służy `__STDC_VERSION__`?
16. Dlaczego `sizeof(int)` nie musi zwracać tej samej wartości na każdej
    platformie?
17. Czy standard C definiuje sposób obsługi przerwań sprzętowych?
18. Dlaczego kod kompilujący się na komputerze nie musi działać na
    mikrokontrolerze?
19. Czym różni się zachowanie niezdefiniowane od zależnego od
    implementacji?
20. Jakie dokumentacje powinieneś sprawdzić przed użyciem funkcji
    specyficznej dla MCU?

---

## 20. Najważniejsze wnioski

1.  **Standard C określa reguły języka**, ale nie opisuje całego sprzętu
    ani całego toolchaina.
2.  **C90** jest pierwszym standardem ISO i podstawą klasycznego C.
3.  **C95** to poprawka do C90, związana między innymi z obsługą znaków
    i lokalizacji.
4.  **C99** wprowadził wiele ważnych funkcji, takich jak `//`,
    deklaracje mieszane, `<stdint.h>`, VLA i `long long`.
5.  **C11** dodał między innymi `_Static_assert`, `_Generic`, atomiki i
    opcjonalne wątki.
6.  **C17/C18** przede wszystkim dopracował C11.
7.  **C23** wprowadza kolejne usprawnienia, między innymi `nullptr`,
    binarne literały, separatory cyfr, standardowe atrybuty i nowe
    możliwości typów.
8.  Opcja `-std` wybiera dialekt języka, ale nie gwarantuje dostępności
    każdej opcjonalnej funkcji.
9.  Rozszerzenia GCC, Clang i kompilatorów producentów MCU nie są
    automatycznie częścią standardu ISO C.
10. W embedded trzeba oddzielać standard C, kompilator, ABI,
    architekturę CPU, MCU, SDK/HAL/RTOS i konkretną płytkę.
11. `volatile` nie zastępuje atomików ani mechanizmów synchronizacji.
12. Dokumentacja standardu odpowiada na pytanie „co gwarantuje C?", a
    dokumentacja kompilatora i producenta odpowiada na pytanie „jak
    działa to konkretne środowisko?".

---

## 21. Co dalej?

W kolejnym rozdziale przejdziemy od informacji o standardzie do
praktycznego pisania kodu. Zaczniemy poznawać podstawowe elementy
języka: instrukcje, wyrażenia, zmienne i typy danych.

Warto zapamiętać jedną zasadę na dalszą naukę:

> **Nie pytaj wyłącznie, czy kompilator akceptuje dany kod. Pytaj
> również, dlaczego go akceptuje, jaki standard go opisuje i czy jego
> zachowanie jest gwarantowane na docelowej platformie.**

To podejście będzie szczególnie ważne, gdy przejdziemy do wskaźników,
pamięci, rejestrów sprzętowych i programowania mikrokontrolerów.


## 2. Typy danych i reprezentacja wartości

### 2.1. Podstawowe typy danych w języku C

Po ukończeniu tej lekcji powinieneś umieć:

- wyjaśnić, czym jest typ danych i dlaczego język C wymaga określania typów;
- rozróżniać typy całkowite, zmiennoprzecinkowe i typ `void`;
- poprawnie stosować `char`, `signed char` oraz `unsigned char`;
- rozumieć podstawowe różnice między `short`, `int`, `long` i `long long`;
- rozróżniać `float`, `double` i `long double`;
- wyjaśnić rolę `_Bool` oraz `bool` z nagłówka `<stdbool.h>`;
- rozumieć, czym są typy arytmetyczne i typy skalarne;
- używać operatora `sizeof` do sprawdzania rozmiaru obiektów i typów;
- korzystać z nagłówków `<limits.h>` i `<float.h>` do poznawania właściwości typów;
- rozumieć, dlaczego rozmiary i zakresy niektórych typów zależą od implementacji;
- odróżniać gwarancje standardu C od właściwości kompilatora, ABI, CPU i platformy;
- rozpoznawać typowe błędy związane z doborem typu danych.

W tej lekcji poznasz podstawowe typy wbudowane języka C. To fundament dalszej nauki: zmienne, wskaźniki, tablice, struktury, rejestry sprzętowe i komunikacja z urządzeniami zawsze operują na określonych typach.

---

## 1. Dlaczego typ danych ma znaczenie?

Komputer przechowuje informacje w postaci bitów. Sam ciąg bitów nie mówi jednak, czy należy go interpretować jako liczbę całkowitą, wartość zmiennoprzecinkową, znak, wartość logiczną czy adres.

Typ danych określa, jak język C interpretuje wartość oraz jakie operacje są dla niej dozwolone.

Przykładowo:

```c
int temperature = 24;
float voltage = 3.3f;
char symbol = 'A';
_Bool is_ready = 1;
```

W tych deklaracjach:

- `int` określa typ liczby całkowitej;
- `float` określa typ liczby zmiennoprzecinkowej;
- `char` określa typ znaku;
- `_Bool` określa typ wartości logicznej.

Typ wpływa między innymi na:

1. **Interpretację wartości** – te same bity mogą oznaczać różne wartości w zależności od typu.
2. **Zakres wartości** – typ określa, jakie wartości można reprezentować.
3. **Rozmiar obiektu** – obiekt danego typu zajmuje określoną liczbę bajtów w konkretnej implementacji.
4. **Dozwolone operacje** – inne operacje mają sens dla liczb całkowitych, inne dla wskaźników.
5. **Konwersje** – język określa, jak wartości są przekształcane między typami.
6. **Sposób przekazywania danych** – typ ma znaczenie dla ABI, wywołań funkcji i komunikacji między modułami.

### 1.1. Typ a zmienna

Zmienna jest nazwanym obiektem, który może przechowywać wartość. Typ jest częścią deklaracji tego obiektu.

```c
int counter = 10;
```

W tym przykładzie:

- `int` jest specyfikatorem typu;
- `counter` jest nazwą obiektu;
- `10` jest wartością inicjalizującą.

Typ nie jest tylko etykietą. Kompilator wykorzystuje go do sprawdzania poprawności operacji i generowania odpowiedniego kodu.

### 1.2. C jest językiem o statycznym systemie typów

W C typ obiektu jest określany w deklaracji i nie zmienia się w trakcie życia tego obiektu.

```c
int value = 10;

value = 25;      /* poprawnie */
```

Obiekt `value` nadal ma typ `int`. Zmieniła się jego wartość, a nie typ.

Nie można przypisać obiektowi nowego typu przez zwykłe ponowne przypisanie:

```c
int value = 10;

/* value = "tekst"; */
```

Taki zapis nie jest poprawnym przypisaniem wartości tekstowej do obiektu typu `int`.

### 1.3. Typ obiektu a typ wyrażenia

Typ ma nie tylko zmienna. Typ mają również wyrażenia.

```c
int a = 10;
int b = 20;

int result = a + b;
```

Wyrażenie `a + b` ma typ wynikający z reguł języka C. W tym prostym przypadku jest to `int`.

W bardziej złożonych wyrażeniach mogą występować konwersje, na przykład promocje całkowitoliczbowe i konwersje arytmetyczne. Zostaną omówione dokładniej w rozdziale o operatorach i wyrażeniach.

---

## 2. Główne grupy typów wbudowanych

Podstawowe typy wbudowane można uporządkować według ich przeznaczenia.

| Grupa | Typy | Typowe zastosowanie |
|---|---|---|
| Typ znakowy | `char`, `signed char`, `unsigned char` | Znaki, bajty i małe wartości całkowite |
| Typy całkowite | `short`, `int`, `long`, `long long` oraz ich warianty ze znakiem i bez znaku | Liczniki, indeksy, wartości całkowite |
| Typy zmiennoprzecinkowe | `float`, `double`, `long double` | Ułamki, pomiary, obliczenia numeryczne |
| Typ logiczny | `_Bool`, `bool` | Wartości prawda/fałsz |
| Typ specjalny | `void` | Brak wartości lub brak określonego typu obiektu |

Ważne: `char`, `short`, `int`, `long`, `long long` i `_Bool` należą do rodziny typów całkowitoliczbowych. `float`, `double` i `long double` są typami zmiennoprzecinkowymi.

Typy całkowite i zmiennoprzecinkowe razem tworzą **typy arytmetyczne**.

---

## 3. Typ `char`

Typ `char` służy do przechowywania pojedynczej jednostki znakowej. Jest również typem całkowitoliczbowym.

```c
char letter = 'A';
```

W C literał znakowy zapisuje się w apostrofach:

```c
char first = 'A';
char digit = '7';
char newline = '\n';
```

Nie należy mylić apostrofów z cudzysłowami:

```c
char letter = 'A';       /* pojedynczy znak */
const char *text = "A";  /* łańcuch znaków */
```

Łańcuchy znaków i wskaźniki zostaną dokładniej omówione w kolejnych rozdziałach.

### 3.1. `char` jest typem całkowitoliczbowym

W C `char` nie jest wyłącznie typem przeznaczonym do tekstu. Można wykonywać na nim operacje całkowitoliczbowe.

```c
#include <stdio.h>

int main(void)
{
    char code = 65;

    printf("Wartosc code: %d\n", code);

    return 0;
}
```

W typowej implementacji wykorzystującej ASCII program wypisze:

```text
Wartosc code: 65
```

Nie należy jednak traktować kodu 65 jako uniwersalnej gwarancji, że każda implementacja C używa ASCII. Standard C nie wymaga konkretnego kodowania znaków dla wszystkich implementacji.

### 3.2. Czy `char` jest signed czy unsigned?

To ważna cecha języka C:

**Zwykły typ `char` może być w danej implementacji typem ze znakiem albo bez znaku.**

Oznacza to, że wynik takiego programu może zależeć od implementacji:

```c
#include <stdio.h>

int main(void)
{
    char value = -1;

    printf("%d\n", value);

    return 0;
}
```

Jeżeli `char` jest typem ze znakiem, wartość `-1` może być reprezentowana bezpośrednio. Jeżeli `char` jest bez znaku, przypisanie wartości ujemnej podlega konwersji do zakresu typu bez znaku.

Nie zakładaj więc, że zwykły `char` zawsze jest signed.

Jeśli znakowość ma znaczenie, określ ją jawnie.

### 3.3. `signed char`

` signed char` jest typem znakowym ze znakiem.

```c
signed char temperature_offset = -5;
```

Może reprezentować wartości ujemne, zero i dodatnie.

### 3.4. `unsigned char`

`unsigned char` jest typem znakowym bez znaku.

```c
unsigned char brightness = 200;
```

Nie reprezentuje wartości ujemnych. Zakres zaczyna się od zera.

`unsigned char` jest szczególnie istotny w programowaniu niskopoziomowym, ponieważ służy do pracy z reprezentacją obiektów w pamięci. W C dostęp do reprezentacji obiektu przez typ znakowy jest specjalnie dopuszczony przez reguły języka.

Przykładowo:

```c
#include <stdio.h>

int main(void)
{
    unsigned char bytes[] = { 0x12, 0x34, 0x56, 0x78 };

    for (unsigned int i = 0; i < sizeof bytes; ++i)
    {
        printf("%02X ", (unsigned int)bytes[i]);
    }

    puts("");

    return 0;
}
```

Przykładowy wynik:

```text
12 34 56 78
```

Wartość `unsigned char` może być używana do przechowywania pojedynczej jednostki bajtowej reprezentacji danych. Należy jednak pamiętać, że w terminologii standardu C bajt to jednostka adresowalnej pamięci, a jego liczba bitów jest określana przez `CHAR_BIT`. Nie każda teoretycznie zgodna implementacja musi mieć bajt ośmiobitowy.

### 3.5. Różnice między wariantami `char`

| Typ | Znakowość | Typowe zastosowanie |
|---|---|---|
| `char` | Zależna od implementacji | Tekst i podstawowe dane znakowe |
| `signed char` | Ze znakiem | Małe liczby całkowite ze znakiem |
| `unsigned char` | Bez znaku | Bajty, dane binarne, wartości nieujemne |

Nie należy automatycznie zamieniać tych typów miejscami. Chociaż mają zbliżone przeznaczenie i rozmiar, są odrębnymi typami w języku C.

---

## 4. Typy całkowite: `short`, `int`, `long` i `long long`

Typy całkowite służą do przechowywania wartości bez części ułamkowej.

W C dostępne są następujące podstawowe rodziny:

- `short int`;
- `int`;
- `long int`;
- `long long int`.

Słowo `int` można w wielu deklaracjach pominąć:

```c
short int a;
short b;

long int c;
long d;

long long int e;
long long f;
```

W każdej parze deklarowany jest ten sam typ.

### 4.1. `short`

`short` jest typem całkowitym, którego zakres jest co najmniej tak szeroki jak wymagane minimum standardu.

```c
short sensor_count = 120;
```

Typ `short` może być użyteczny, gdy potrzebujesz wartości całkowitej o ograniczonym zakresie. Nie oznacza to jednak, że zawsze zajmuje dokładnie 16 bitów.

### 4.2. `int`

`int` jest podstawowym typem całkowitym języka C.

```c
int counter = 1000;
```

Jest często wykorzystywany do:

- liczników;
- wyników obliczeń całkowitoliczbowych;
- indeksów;
- kodów statusu;
- wartości zwracanych przez funkcje.

Nie zakładaj, że `int` zawsze ma 32 bity. Na wielu współczesnych platformach tak jest, ale standard C określa wymagania minimalne, a nie jeden obowiązkowy rozmiar dla wszystkich systemów.

### 4.3. `long`

`long` jest typem całkowitym o zakresie co najmniej takim jak `int`.

```c
long total_bytes = 5000000L;
```

Przyrostek `L` w literałach całkowitych wskazuje typ `long` lub odpowiedni typ wynikający z reguł dopasowania literału.

Rozmiar `long` różni się między popularnymi ABI. Przykładowo:

- w wielu 64-bitowych systemach Linux używających modelu LP64 `long` ma 64 bity;
- w 64-bitowym Windows używającym modelu LLP64 `long` zwykle ma 32 bity.

To przykład różnicy wynikającej z platformy i ABI, a nie zmiany samego języka C.

### 4.4. `long long`

`long long` jest typem całkowitym zapewniającym co najmniej zakres wymagany przez standard dla tego typu. Został wprowadzony do standardu C99.

```c
long long large_counter = 9000000000LL;
```

Przyrostek `LL` oznacza literał typu `long long`.

Typ ten jest przydatny, gdy potrzebujesz większego zakresu wartości całkowitych niż oferuje `int` na danej platformie.

### 4.5. Typy ze znakiem i bez znaku

Typy całkowite — poza `_Bool` — mogą występować w wariantach ze znakiem i bez znaku.

Przykłady:

```c
signed int temperature = -10;
unsigned int packet_count = 500;
```

Dla `int` słowo `signed` można zwykle pominąć:

```c
int value = -10;
signed int another_value = -10;
```

Obie deklaracje oznaczają typ `int` ze znakiem.

Warianty bez znaku zapisuje się przez `unsigned`:

```c
unsigned short retries = 3;
unsigned long total = 100000UL;
unsigned long long ticks = 123456789ULL;
```

### 4.6. Typy całkowite — zestawienie

| Typ | Wariant ze znakiem | Wariant bez znaku |
|---|---|---|
| `short` | `short` lub `signed short` | `unsigned short` |
| `int` | `int` lub `signed int` | `unsigned int` |
| `long` | `long` lub `signed long` | `unsigned long` |
| `long long` | `long long` lub `signed long long` | `unsigned long long` |

### 4.7. Minimalne wymagania standardu

Standard C określa minimalne zakresy typów całkowitych. Nie wymaga, aby każdy typ miał taki sam rozmiar na wszystkich platformach.

| Typ | Minimalna szerokość wynikająca z wymagań zakresu | Minimalna wartość | Maksymalna wartość |
|---|---:|---:|---:|
| `signed char` | 8 bitów | -127 | 127 |
| `unsigned char` | 8 bitów | 0 | 255 |
| `short` | 16 bitów | -32767 | 32767 |
| `unsigned short` | 16 bitów | 0 | 65535 |
| `int` | 16 bitów | -32767 | 32767 |
| `unsigned int` | 16 bitów | 0 | 65535 |
| `long` | 32 bity | -2147483647 | 2147483647 |
| `unsigned long` | 32 bity | 0 | 4294967295 |
| `long long` | 64 bity | -9223372036854775807 | 9223372036854775807 |
| `unsigned long long` | 64 bity | 0 | 18446744073709551615 |

Tabela przedstawia minimalne wymagania standardu dla typowych zakresów. Nie jest tabelą rozmiarów obowiązujących na każdym komputerze. Konkretna implementacja może zapewniać szersze zakresy.

Warto zwrócić uwagę, że standard dopuszcza reprezentacje, w których minimalna wartość typu ze znakiem ma wartość bezwzględną równą maksymalnej wartości dodatniej. Dlatego w tabeli nie wpisano automatycznie `-128`, `-32768` ani `-2147483648` jako gwarantowanych minimów.

### 4.8. Kolejność rozmiarów

Standard gwarantuje relacje zakresów i rozmiarów określone dla typów całkowitych. W uproszczeniu:

```text
sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)
```

To użyteczna reguła dotycząca rozmiarów wyrażonych w bajtach dla tych typów. Nie oznacza jednak, że każdy kolejny typ musi być większy. Dwa sąsiednie typy mogą mieć taki sam rozmiar.

Przykładowo `short` i `int` mogą mieć po 16 bitów, a `long` i `long long` mogą mieć po 64 bity.

### 4.9. Kiedy używać którego typu?

Nie wybieraj typu wyłącznie na podstawie nazwy albo przyzwyczajenia.

| Typ | Rozważ użycie, gdy |
|---|---|
| `short` | Potrzebujesz typu całkowitego o ograniczonym zakresie i jego właściwości pasują do interfejsu lub formatu danych |
| `int` | Potrzebujesz zwykłej wartości całkowitej i nie masz powodu wybierać innego typu |
| `long` | Wymaga go API, format danych lub świadomie przyjęta konwencja projektu |
| `long long` | Potrzebujesz szerokiego zakresu całkowitego |
| Typ bez znaku | Wartość z założenia jest nieujemna albo operujesz na danych binarnych zgodnie z ich semantyką |

W kodzie przenośnym nie opieraj poprawności programu na założeniu, że `long` ma 64 bity lub `int` ma 32 bity. Jeśli potrzebujesz dokładnie określonej szerokości, poznasz odpowiednie typy w nagłówku `<stdint.h>` w dalszej części kursu.

---

## 5. Literały całkowite i przyrostki

Literał jest wartością zapisaną bezpośrednio w kodzie źródłowym.

```c
int decimal = 42;
int hexadecimal = 0x2A;
int octal = 052;
```

Te zapisy reprezentują tę samą wartość liczbową w różnych systemach zapisu:

- `42` – zapis dziesiętny;
- `0x2A` – zapis szesnastkowy;
- `052` – zapis ósemkowy.

Literały mogą mieć przyrostki określające typ lub wpływające na dobór typu.

| Przyrostek | Znaczenie |
|---|---|
| `U` lub `u` | Wariant bez znaku |
| `L` lub `l` | Co najmniej wariant `long` zgodnie z regułami literałów |
| `LL` lub `ll` | Wariant `long long` |
| `UL`, `LU` | Wariant `unsigned long` |
| `ULL`, `LLU` | Wariant `unsigned long long` |

Przykłady:

```c
unsigned int flags = 100U;
long file_size = 100000L;
long long timestamp = 9000000000LL;
unsigned long long mask = 0xFFFFFFFFULL;
```

Dobór dokładnego typu literału zależy również od jego wartości i podstawy zapisu. Przyrostki pomagają wyrazić intencję i uniknąć niejednoznaczności.

---

## 6. Typy zmiennoprzecinkowe: `float`, `double` i `long double`

Typy zmiennoprzecinkowe służą do reprezentowania liczb, które mogą zawierać część ułamkową.

```c
float temperature = 21.5f;
double voltage = 3.3;
long double measurement = 123.456L;
```

W C dostępne są trzy podstawowe typy zmiennoprzecinkowe:

- `float`;
- `double`;
- `long double`.

### 6.1. `float`

`float` jest podstawowym typem zmiennoprzecinkowym o precyzji co najmniej wymaganej przez standard.

```c
float temperature = 23.75f;
```

Literał zmiennoprzecinkowy bez przyrostka ma domyślnie typ `double`. Przyrostek `f` lub `F` wskazuje typ `float`.

```c
float a = 1.25f;
float b = 2.5F;
```

### 6.2. `double`

`double` zapewnia co najmniej taką precyzję jak `float`.

```c
double distance = 1234.56789;
```

Zwykły literał zmiennoprzecinkowy, na przykład `3.14`, ma typ `double`.

```c
double pi_approx = 3.141592653589793;
```

`double` jest często domyślnym wyborem w obliczeniach zmiennoprzecinkowych na komputerach ogólnego przeznaczenia.

### 6.3. `long double`

`long double` zapewnia co najmniej taką precyzję jak `double`.

```c
long double precise_value = 1.234567890123456789L;
```

Przyrostek `L` lub `l` wskazuje literał typu `long double`.

Nie zakładaj jednak, że `long double` zawsze ma większą precyzję niż `double`. Standard wymaga, aby nie była mniejsza, ale konkretna implementacja może używać dla obu typów takiej samej reprezentacji i precyzji.

### 6.4. Porównanie typów zmiennoprzecinkowych

| Typ | Typowy zapis literału | Właściwość |
|---|---|---|
| `float` | `1.5f` | Mniejsza lub równa precyzja niż `double` |
| `double` | `1.5` | Co najmniej precyzja `float` |
| `long double` | `1.5L` | Co najmniej precyzja `double` |

Słowo „typowy” jest istotne. Standard C nie nakazuje wszystkim implementacjom używać dokładnie takiej samej liczby bitów ani identycznego formatu reprezentacji.

### 6.5. Liczby zmiennoprzecinkowe nie są zwykłymi ułamkami dziesiętnymi

Wartości zmiennoprzecinkowe są reprezentowane w określonym formacie binarnym lub innym formacie zgodnym z implementacją. Wiele wartości dziesiętnych nie ma dokładnej reprezentacji w systemie binarnym.

Przykład:

```c
#include <stdio.h>

int main(void)
{
    double value = 0.1 + 0.2;

    printf("%.17f\n", value);

    return 0;
}
```

Na typowej platformie używającej arytmetyki IEEE 754 wynik może wyglądać tak:

```text
0.30000000000000004
```

Nie oznacza to automatycznie błędu kompilatora. Jest to konsekwencja ograniczonej precyzji reprezentacji liczb zmiennoprzecinkowych.

**Nie porównuj bezrefleksyjnie wyników obliczeń zmiennoprzecinkowych operatorem `==`.** W wielu zastosowaniach trzeba stosować tolerancję odpowiednią do skali i charakteru obliczeń. Temat dokładności, błędów zaokrągleń i IEEE 754 zostanie rozwinięty w części dotyczącej reprezentacji danych.

### 6.6. Zmiennoprzecinkowe w embedded

Typy zmiennoprzecinkowe mogą być używane między innymi do:

- przeliczania pomiarów z czujników;
- obliczania temperatury, napięcia i prądu;
- filtracji sygnałów;
- algorytmów sterowania;
- obliczeń fizycznych.

Nie każdy mikrokontroler ma sprzętową jednostkę FPU. Na MCU bez odpowiedniego wsparcia operacje zmiennoprzecinkowe mogą być realizowane programowo i być znacznie wolniejsze.

Nie oznacza to, że `float` jest zawsze złym wyborem w embedded. Decyzja zależy od wymagań dokładności, czasu wykonania, zużycia pamięci, możliwości CPU i biblioteki matematycznej.

---

## 7. Typ logiczny: `_Bool` i `bool`

Programy często muszą przechowywać informację, czy dany warunek jest prawdziwy, czy fałszywy.

Przykłady:

- czy urządzenie jest gotowe;
- czy transmisja zakończyła się powodzeniem;
- czy przycisk jest wciśnięty;
- czy wystąpił błąd;
- czy czujnik został zainicjalizowany.

Do tego służy typ logiczny.

### 7.1. `_Bool`

`_Bool` jest wbudowanym typem logicznym języka C, wprowadzonym w C99.

```c
_Bool is_ready = 1;
_Bool has_error = 0;
```

Typ `_Bool` przechowuje wartości logiczne:

- `0` oznacza fałsz;
- `1` oznacza prawdę.

Jeśli do `_Bool` przypiszesz inną wartość całkowitą niż zero, wynik konwersji będzie równy `1`.

```c
#include <stdio.h>

int main(void)
{
    _Bool first = 0;
    _Bool second = 25;
    _Bool third = -7;

    printf("first: %d\n", first);
    printf("second: %d\n", second);
    printf("third: %d\n", third);

    return 0;
}
```

Wynik:

```text
first: 0
second: 1
third: 1
```

Wartość logiczna nie zachowuje pierwotnej liczby. Informuje tylko, czy wartość była zerowa, czy niezerowa.

### 7.2. `bool` z `<stdbool.h>`

W standardach C99, C11 i C17 typ logiczny był zwykle używany przez nazwę `bool`, udostępnianą przez nagłówek `<stdbool.h>` jako makro odnoszące się do `_Bool`.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool is_connected = true;
    bool is_busy = false;

    printf("is_connected: %d\n", is_connected);
    printf("is_busy: %d\n", is_busy);

    return 0;
}
```

Wynik:

```text
is_connected: 1
is_busy: 0
```

Nagłówek `<stdbool.h>` udostępniał również nazwy `true` i `false`.

### 7.3. C23 i nazwy logiczne

C23 wprowadza `bool`, `true` i `false` jako słowa kluczowe języka. W kodzie przeznaczonym dla starszych standardów, takich jak C17, należy dołączyć `<stdbool.h>`, aby korzystać z wygodnych nazw `bool`, `true` i `false`.

Przykład zgodny z podejściem C17:

```c
#include <stdbool.h>

bool initialized = true;
```

Przy pisaniu przenośnego kodu zwracaj uwagę na wybrany standard kompilacji i wersję kompilatora.

### 7.4. Wartości logiczne w warunkach

W C warunki nie wymagają, aby wyrażenie miało typ `_Bool`. W kontekście warunku:

- wartość równa zero oznacza fałsz;
- wartość różna od zera oznacza prawdę.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool sensor_ready = true;

    if (sensor_ready)
    {
        puts("Sensor is ready.");
    }
    else
    {
        puts("Sensor is not ready.");
    }

    return 0;
}
```

Typ `bool` poprawia czytelność intencji. Zamiast przechowywać stan urządzenia jako liczbę o niejasnym znaczeniu, można użyć nazwy wyrażającej prawdę lub fałsz.

---

## 8. Typ `void`

`void` jest specjalnym typem oznaczającym brak wartości lub brak określonego typu obiektu.

Nie jest typem arytmetycznym ani skalarnym.

### 8.1. Funkcja, która nie zwraca wartości

Najczęstsze zastosowanie `void` to określenie, że funkcja nie zwraca wartości.

```c
#include <stdio.h>

void print_startup_message(void)
{
    puts("Device starting...");
}

int main(void)
{
    print_startup_message();

    return 0;
}
```

Funkcja `print_startup_message` wykonuje zadanie, ale nie przekazuje wartości przez `return`.

### 8.2. `void` w liście parametrów

W deklaracji funkcji:

```c
void initialize_device(void);
```

`void` w nawiasach oznacza, że funkcja nie przyjmuje parametrów.

To nie jest to samo co pominięcie listy parametrów w starym stylu deklaracji. W nowoczesnym C używaj `(void)`, jeśli funkcja nie ma parametrów.

### 8.3. `void` jako typ wyniku funkcji

```c
void reset_counter(void)
{
    /* wykonanie operacji */
}
```

Funkcja typu `void` może zakończyć działanie przez:

```c
return;
```

albo przez dojście do końcowej klamry.

Nie może zwrócić wartości:

```c
void reset_counter(void)
{
    /* return 10; */ /* niepoprawne */
}
```

### 8.4. Wskaźnik `void *`

Często spotkasz również wskaźnik do `void`:

```c
void *memory;
```

`void *` jest wskaźnikiem ogólnego przeznaczenia, który może przechowywać adres obiektu. Nie oznacza to, że można bezpośrednio dereferencjonować taki wskaźnik — przed dostępem do obiektu trzeba uzyskać odpowiedni typ wskaźnika.

Wskaźniki zostaną szczegółowo omówione w osobnym rozdziale.

### 8.5. Czy można utworzyć zmienną typu `void`?

Nie można deklarować zwykłego obiektu o typie `void`:

```c
/* void value; */ /* niepoprawne */
```

`void` nie opisuje obiektu przechowującego wartość. Jest używany w określonych konstrukcjach języka, takich jak funkcje bez wartości zwracanej i wskaźniki `void *`.

---

## 9. Typy arytmetyczne

**Typy arytmetyczne** to typy, na których można wykonywać operacje arytmetyczne zgodnie z regułami C.

Dzielą się na:

1. typy całkowite;
2. typy zmiennoprzecinkowe.

### 9.1. Typy całkowite

Do typów całkowitych należą między innymi:

- `_Bool`;
- `char`, `signed char`, `unsigned char`;
- `short`, `unsigned short`;
- `int`, `unsigned int`;
- `long`, `unsigned long`;
- `long long`, `unsigned long long`.

Typy wyliczeniowe `enum` również należą do rodziny typów całkowitych, ale zostaną omówione później.

### 9.2. Typy zmiennoprzecinkowe

Do typów zmiennoprzecinkowych należą:

- `float`;
- `double`;
- `long double`.

### 9.3. Przykład typów arytmetycznych

```c
#include <stdio.h>

int main(void)
{
    int count = 10;
    float voltage = 3.3f;
    double current = 0.125;

    int next_count = count + 1;
    float total_voltage = voltage + 1.0f;
    double power_estimate = voltage * current;

    printf("count: %d\n", count);
    printf("next_count: %d\n", next_count);
    printf("total_voltage: %.2f\n", (double)total_voltage);
    printf("power_estimate: %.6f\n", power_estimate);

    return 0;
}
```

W tym przykładzie występują zarówno działania całkowitoliczbowe, jak i zmiennoprzecinkowe.

Zwróć uwagę, że typy operandów wpływają na typ wyniku. Szczegółowe reguły konwersji i promocji zostaną omówione w lekcji poświęconej wyrażeniom.

---

## 10. Typy skalarne

**Typy skalarne** to kategoria typów obejmująca:

- typy arytmetyczne;
- typy wskaźnikowe.

Oznacza to, że każdy typ arytmetyczny jest skalarny, a typy wskaźnikowe również są skalarne.

`void` nie jest typem skalarnym.

### 10.1. Przykłady typów skalarnych

```c
int counter = 10;
double voltage = 3.3;
_Bool enabled = 1;

int *counter_pointer = &counter;
```

W tym kodzie:

- `int` jest typem arytmetycznym i skalarnym;
- `double` jest typem arytmetycznym i skalarnym;
- `_Bool` jest typem arytmetycznym i skalarnym;
- `int *` jest typem wskaźnikowym i skalarnym.

### 10.2. Typy skalarne a typy agregatowe

Dla uporządkowania pojęć warto odróżnić typy skalarne od typów agregatowych.

Typy agregatowe obejmują tablice i struktury. Unia jest typem złożonym, ale w klasyfikacji standardu C jest odrębną kategorią typów złożonych, a nie typem skalarnym.

Przykładowo:

```c
int values[3] = { 10, 20, 30 };
```

`values` jest tablicą, a nie obiektem typu skalarnego.

```c
struct Sensor
{
    int id;
    float value;
};
```

`struct Sensor` jest typem strukturalnym, a nie skalarnym.

Nie trzeba jeszcze znać wszystkich szczegółów tych konstrukcji. Ważne jest zapamiętanie podstawowego podziału:

| Kategoria | Co obejmuje |
|---|---|
| Arytmetyczne | Typy całkowite i zmiennoprzecinkowe |
| Wskaźnikowe | Wskaźniki do typów i funkcji |
| Skalarne | Typy arytmetyczne i wskaźnikowe |
| Tablicowe | Tablice elementów określonego typu |
| Strukturalne | Typy `struct` |
| Unijne | Typy `union` |
| `void` | Specjalny typ oznaczający brak wartości |

---

## 11. Operator `sizeof`

Operator `sizeof` pozwala określić rozmiar obiektu lub typu wyrażony w bajtach.

```c
sizeof(int)
```

Wynikiem jest wartość typu `size_t`.

Do wypisywania wartości `size_t` przez `printf` należy używać specyfikatora `%zu`.

```c
#include <stdio.h>

int main(void)
{
    printf("char: %zu bytes\n", sizeof(char));
    printf("short: %zu bytes\n", sizeof(short));
    printf("int: %zu bytes\n", sizeof(int));
    printf("long: %zu bytes\n", sizeof(long));
    printf("long long: %zu bytes\n", sizeof(long long));
    printf("float: %zu bytes\n", sizeof(float));
    printf("double: %zu bytes\n", sizeof(double));
    printf("long double: %zu bytes\n", sizeof(long double));

    return 0;
}
```

Przykładowy wynik na jednej z popularnych platform może wyglądać tak:

```text
char: 1 bytes
short: 2 bytes
int: 4 bytes
long: 8 bytes
long long: 8 bytes
float: 4 bytes
double: 8 bytes
long double: 16 bytes
```

**To tylko przykład.** Nie kopiuj tych rozmiarów jako uniwersalnych reguł języka C.

### 11.1. Dlaczego `sizeof(char)` zawsze wynosi 1?

Standard C gwarantuje, że:

```c
sizeof(char) == 1
```

Nie oznacza to jednak, że `char` musi mieć dokładnie osiem bitów.

W języku C bajt jest jednostką adresowalnej pamięci, a jego rozmiar bitowy określa makro `CHAR_BIT` z nagłówka `<limits.h>`.

Na większości współczesnych komputerów:

```text
CHAR_BIT = 8
```

Ale standard C nie ogranicza wszystkich implementacji wyłącznie do ośmiobitowych bajtów.

### 11.2. `sizeof` a rozmiar w bitach

Jeżeli chcesz poznać liczbę bitów w bajcie, użyj `CHAR_BIT`.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("Bits in a byte: %d\n", CHAR_BIT);
    printf("Bits in int object: %zu\n", sizeof(int) * CHAR_BIT);

    return 0;
}
```

Drugi wynik przedstawia liczbę bitów zajmowanych przez obiekt `int`, wyliczoną na podstawie rozmiaru w bajtach i liczby bitów w bajcie.

Nie należy jednak automatycznie utożsamiać tej wartości z liczbą bitów wartościowych typu. Reprezentacja może zawierać bity dopełniające, a szczegóły zależą od implementacji.

### 11.3. `sizeof` typu i obiektu

Możesz użyć `sizeof` zarówno z nazwą typu, jak i z wyrażeniem:

```c
int value = 10;

size_t type_size = sizeof(int);
size_t object_size = sizeof value;
```

Nawiasy są wymagane w zapisie z nazwą typu:

```c
sizeof(int)
```

Dla wyrażenia można je pominąć:

```c
sizeof value
```

`sizeof` nie oblicza wartości zwykłego wyrażenia w typowym przypadku, ale istnieją wyjątki związane z typami o zmiennym rozmiarze (VLA), które poznasz później.

---

## 12. Nagłówki `<limits.h>` i `<float.h>`

Standard C udostępnia nagłówki zawierające informacje o właściwościach typów.

### 12.1. `<limits.h>`

Nagłówek `<limits.h>` definiuje makra opisujące zakresy typów całkowitych.

Przykładowe makra:

| Makro | Znaczenie |
|---|---|
| `CHAR_BIT` | Liczba bitów w bajcie |
| `CHAR_MIN` | Minimalna wartość zwykłego `char` |
| `CHAR_MAX` | Maksymalna wartość zwykłego `char` |
| `SCHAR_MIN` | Minimalna wartość `signed char` |
| `SCHAR_MAX` | Maksymalna wartość `signed char` |
| `UCHAR_MAX` | Maksymalna wartość `unsigned char` |
| `SHRT_MIN` | Minimalna wartość `short` |
| `SHRT_MAX` | Maksymalna wartość `short` |
| `USHRT_MAX` | Maksymalna wartość `unsigned short` |
| `INT_MIN` | Minimalna wartość `int` |
| `INT_MAX` | Maksymalna wartość `int` |
| `UINT_MAX` | Maksymalna wartość `unsigned int` |
| `LONG_MIN` | Minimalna wartość `long` |
| `LONG_MAX` | Maksymalna wartość `long` |
| `ULONG_MAX` | Maksymalna wartość `unsigned long` |
| `LLONG_MIN` | Minimalna wartość `long long` |
| `LLONG_MAX` | Maksymalna wartość `long long` |
| `ULLONG_MAX` | Maksymalna wartość `unsigned long long` |

Przykład:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("CHAR_BIT: %d\n", CHAR_BIT);
    printf("INT_MIN: %d\n", INT_MIN);
    printf("INT_MAX: %d\n", INT_MAX);
    printf("UINT_MAX: %u\n", UINT_MAX);
    printf("LONG_MAX: %ld\n", LONG_MAX);
    printf("ULLONG_MAX: %llu\n", ULLONG_MAX);

    return 0;
}
```

Używaj odpowiedniego specyfikatora formatu dla typu makra. W tym przykładzie typy makr odpowiadają wskazanym typom całkowitym.

### 12.2. `<float.h>`

Nagłówek `<float.h>` udostępnia informacje o zakresach i precyzji typów zmiennoprzecinkowych.

Przykładowe makra:

| Makro | Znaczenie |
|---|---|
| `FLT_RADIX` | Podstawa reprezentacji wykładnika |
| `FLT_MANT_DIG` | Liczba cyfr podstawy `FLT_RADIX` w precyzji `float` |
| `DBL_MANT_DIG` | Liczba cyfr podstawy `FLT_RADIX` w precyzji `double` |
| `LDBL_MANT_DIG` | Liczba cyfr podstawy `FLT_RADIX` w precyzji `long double` |
| `FLT_DIG` | Liczba cyfr dziesiętnych precyzji `float` |
| `DBL_DIG` | Liczba cyfr dziesiętnych precyzji `double` |
| `LDBL_DIG` | Liczba cyfr dziesiętnych precyzji `long double` |
| `FLT_MIN` | Najmniejsza dodatnia znormalizowana wartość `float` |
| `FLT_MAX` | Największa skończona wartość `float` |
| `DBL_MIN` | Najmniejsza dodatnia znormalizowana wartość `double` |
| `DBL_MAX` | Największa skończona wartość `double` |
| `LDBL_MIN` | Najmniejsza dodatnia znormalizowana wartość `long double` |
| `LDBL_MAX` | Największa skończona wartość `long double` |

Przykład:

```c
#include <float.h>
#include <stdio.h>

int main(void)
{
    printf("FLT_RADIX: %d\n", FLT_RADIX);
    printf("FLT_DIG: %d\n", FLT_DIG);
    printf("DBL_DIG: %d\n", DBL_DIG);
    printf("LDBL_DIG: %d\n", LDBL_DIG);

    printf("FLT_MIN: %e\n", (double)FLT_MIN);
    printf("FLT_MAX: %e\n", (double)FLT_MAX);

    return 0;
}
```

Warto pamiętać, że `FLT_MIN` nie oznacza najmniejszej dodatniej liczby, jaką można reprezentować w każdej sytuacji. Oznacza najmniejszą dodatnią wartość znormalizowaną. W implementacjach obsługujących liczby subnormalne istnieją również mniejsze dodatnie wartości.

---

## 13. Przykład zbiorczy — podstawowe typy w jednym programie

Poniższy program pokazuje podstawowe typy danych w praktyce.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    char device_letter = 'A';
    signed char temperature_offset = -5;
    unsigned char raw_byte = 200;

    short retry_count = 3;
    int sensor_id = 1024;
    long total_samples = 100000L;
    long long uptime_ticks = 9000000000LL;

    float voltage = 3.3f;
    double current = 0.125;
    long double calibration_factor = 1.0000000001L;

    bool is_initialized = true;

    printf("Device letter: %c\n", device_letter);
    printf("Temperature offset: %hhd\n", temperature_offset);
    printf("Raw byte: %hhu\n", raw_byte);

    printf("Retry count: %hd\n", retry_count);
    printf("Sensor ID: %d\n", sensor_id);
    printf("Total samples: %ld\n", total_samples);
    printf("Uptime ticks: %lld\n", uptime_ticks);

    printf("Voltage: %.2f\n", (double)voltage);
    printf("Current: %.3f\n", current);
    printf("Calibration factor: %.10Lf\n", calibration_factor);

    printf("Initialized: %d\n", is_initialized);

    return 0;
}
```

### 13.1. Co pokazuje przykład?

- `char` przechowuje znak;
- `signed char` przechowuje małą wartość ze znakiem;
- `unsigned char` przechowuje wartość bez znaku;
- `short`, `int`, `long` i `long long` przechowują wartości całkowite;
- `float`, `double` i `long double` przechowują wartości zmiennoprzecinkowe;
- `bool` przechowuje wartość logiczną.

W `printf` zastosowano specyfikatory dopasowane do typów argumentów. Niezgodność specyfikatora formatu z rzeczywistym typem argumentu może prowadzić do niezdefiniowanego zachowania. Zagadnienie formatowania i promocji argumentów będzie rozwijane w kolejnych lekcjach.

---

## 14. Dobór typów w programowaniu embedded

W programowaniu mikrokontrolerów wybór typu może wpływać na poprawność komunikacji ze sprzętem, zużycie pamięci i czas wykonania.

### 14.1. Licznik zdarzeń

Jeśli licznik nie może przyjmować wartości ujemnych, typ bez znaku może wydawać się naturalny:

```c
unsigned int event_count = 0;
```

Trzeba jednak pamiętać, że operacje na typach bez znaku są wykonywane zgodnie z arytmetyką modulo. Przepełnienie nie zachowuje się tak samo jak przepełnienie typu ze znakiem.

Nie oznacza to, że `unsigned` należy stosować zawsze dla liczników. Wybór zależy od zakresu, interfejsu i oczekiwanej semantyki.

### 14.2. Odczyt bajtu z urządzenia

```c
unsigned char received_byte = 0xA5;
```

`unsigned char` jest dobrym typem do reprezentowania pojedynczej jednostki danych bajtowych. Przy pracy z protokołami należy jednak dodatkowo określić:

- kolejność bajtów;
- znaczenie poszczególnych bitów;
- szerokość pól protokołu;
- sposób konwersji danych do większych wartości.

Sam typ `unsigned char` nie definiuje formatu całego pakietu.

### 14.3. Pomiar analogowy

```c
float measured_voltage = 2.75f;
```

`float` może być wygodny do przechowywania przeliczonej wartości fizycznej. W niektórych projektach lepsza będzie arytmetyka całkowitoliczbowa, na przykład przechowywanie napięcia w miliwoltach:

```c
unsigned int voltage_millivolts = 2750U;
```

Drugi zapis może być bardziej przewidywalny i wydajny na MCU bez FPU. Z kolei obliczenia zmiennoprzecinkowe mogą być prostsze w algorytmach wymagających szerokiego zakresu i ułamków.

### 14.4. Stan urządzenia

```c
#include <stdbool.h>

bool communication_ready = false;
bool fault_detected = false;
```

Wartości logiczne ułatwiają czytelne wyrażanie stanów i warunków.

### 14.5. Nie zakładaj rozmiaru rejestru na podstawie typu

To bardzo ważna zasada embedded.

Nie zakładaj, że `int` zawsze odpowiada szerokości rejestru CPU albo peryferium. Typ `int` jest określony przez implementację C i ABI, a rejestry sprzętowe mają szerokość wynikającą z dokumentacji konkretnego MCU.

Jeśli dokumentacja mówi, że rejestr ma 32 bity, należy użyć typu i mechanizmu dostępu odpowiedniego dla danego SDK lub projektu. W kolejnych rozdziałach poznasz typy o określonej szerokości oraz kwalifikatory i wskaźniki używane przy dostępie do rejestrów.

---

## 15. Standard C a implementacja

W tej lekcji wielokrotnie pojawiała się informacja, że rozmiar lub właściwości typu zależą od implementacji. Trzeba umieć wskazać, skąd wynika dana reguła.

| Zagadnienie | Co określa |
|---|---|
| Standard C | Dostępne typy, ich relacje, minimalne zakresy i reguły konwersji |
| Kompilator | Obsługiwany standard, rozszerzenia i diagnostykę |
| ABI | Między innymi rozmiary typów, sposób przekazywania argumentów i układ danych dla danej platformy |
| Architektura CPU | Dostępne instrukcje, rejestry i możliwości sprzętowe |
| Biblioteka standardowa | Implementacje funkcji i makr standardowej biblioteki |
| MCU i jego dokumentacja | Szerokość rejestrów, peryferia i ograniczenia sprzętowe |
| SDK/HAL | Typy, definicje i interfejsy udostępniane przez producenta |

### 15.1. Standard nie narzuca jednego rozmiaru dla każdego typu

Niepoprawne założenie:

> `int` zawsze ma 32 bity, a `long` zawsze ma 64 bity.

Poprawne podejście:

> Standard C określa minimalne wymagania i relacje między typami. Rzeczywisty rozmiar sprawdzam dla używanej implementacji.

### 15.2. Jak sprawdzić właściwości swojej platformy?

Możesz napisać program diagnostyczny:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("CHAR_BIT: %d\n", CHAR_BIT);

    printf("sizeof(char): %zu\n", sizeof(char));
    printf("sizeof(short): %zu\n", sizeof(short));
    printf("sizeof(int): %zu\n", sizeof(int));
    printf("sizeof(long): %zu\n", sizeof(long));
    printf("sizeof(long long): %zu\n", sizeof(long long));

    printf("INT_MIN: %d\n", INT_MIN);
    printf("INT_MAX: %d\n", INT_MAX);

    return 0;
}
```

Skompiluj program tym samym toolchainem, którego używasz w projekcie. Wynik dla kompilatora hosta nie musi być taki sam jak wynik dla kompilatora cross-compile przeznaczonego dla MCU.

---

## 16. Najczęstsze błędy i pułapki

### 16.1. Założenie, że `char` zawsze jest signed

Błędne założenie:

```c
char value = -10;
```

i przekonanie, że każdy kompilator zachowa tę wartość jako ujemną.

Jeżeli znakowość ma znaczenie, użyj `signed char`.

### 16.2. Założenie, że `int` ma zawsze 32 bity

Nie opieraj przenośnego kodu na takim założeniu. Sprawdź właściwości implementacji albo użyj typu o jawnie określonej szerokości, jeśli wymaga tego interfejs.

### 16.3. Mylenie rozmiaru z zakresem

`sizeof` zwraca rozmiar obiektu w bajtach. Nie jest bezpośrednio funkcją zwracającą maksymalną wartość typu.

Do zakresów typów całkowitych używaj `<limits.h>`, a do właściwości typów zmiennoprzecinkowych – `<float.h>`.

### 16.4. Używanie złego przyrostka literału

```c
float value = 1.25;
```

To jest poprawna deklaracja, ale literał `1.25` ma typ `double`, a następnie jego wartość jest konwertowana do `float`.

Jeżeli zamierzasz zapisać literał typu `float`, użyj:

```c
float value = 1.25f;
```

### 16.5. Oczekiwanie dokładnych ułamków dziesiętnych

```c
double value = 0.1 + 0.2;
```

Nie zakładaj, że wynik będzie matematycznie identyczny z dokładną wartością `0.3`. Reprezentacja zmiennoprzecinkowa ma ograniczoną precyzję.

### 16.6. Traktowanie `bool` jak dowolnej liczby

`bool` służy do reprezentowania prawdy i fałszu. Przypisanie wartości niezerowej daje `true`, a nie zachowuje pierwotnej liczby.

```c
bool status = 42;

/* status ma wartość true, a nie 42 */
```

### 16.7. Deklarowanie obiektu `void`

```c
/* void result; */
```

Nie można utworzyć zwykłego obiektu typu `void`. Używaj `void` w miejscach przewidzianych przez język, na przykład jako typ zwracany funkcji.

### 16.8. Niezgodność typu z formatem `printf`

```c
int count = 10;

/* Niepoprawny dobór specyfikatora: */
/* printf("%f\n", count); */
```

Specyfikator `%f` oczekuje argumentu typu `double` w wywołaniu wariadycznym `printf`. Nie należy dobierać formatu na podstawie tego, jaką wartość chcemy zobaczyć, tylko na podstawie rzeczywistego typu argumentu po wymaganych promocjach.

Poprawnie:

```c
printf("%d\n", count);
```

### 16.9. Używanie typu bez znaku bez zrozumienia przepełnienia

Typy bez znaku wykonują arytmetykę modulo. Przykładowo zwiększenie maksymalnej wartości typu bez znaku powoduje przejście do zera.

Nie oznacza to, że takie zachowanie zawsze jest błędem — może być celowo wykorzystywane. Musisz jednak rozumieć konsekwencje, szczególnie w licznikach, indeksach i obliczaniu rozmiarów.

### 16.10. Traktowanie `long double` jako zawsze dokładniejszego

Standard gwarantuje co najmniej precyzję `double`, ale konkretna implementacja może nie zapewniać dodatkowej precyzji. Sprawdź `<float.h>`, jeśli ma to znaczenie.

---

## 17. Ćwiczenia praktyczne

Wykonuj zadania samodzielnie. Najpierw spróbuj przewidzieć wynik, a dopiero później uruchom program.

### Ćwiczenie 1 — rozpoznawanie typów

Dla każdej deklaracji określ:

1. nazwę zmiennej;
2. jej typ;
3. czy typ jest całkowity, zmiennoprzecinkowy czy specjalny;
4. czy należy do typów arytmetycznych.

```c
char letter = 'Z';
unsigned int packet_count = 150U;
long long uptime = 9000000000LL;
float temperature = 22.5f;
double voltage = 3.3;
_Bool ready = 1;
```

### Ćwiczenie 2 — trzy warianty `char`

Napisz program deklarujący:

- `char`;
- `signed char`;
- `unsigned char`.

Wypisz ich wartości i rozmiary. Nie zakładaj, że zwykły `char` jest ze znakiem.

### Ćwiczenie 3 — rozmiary typów

Napisz program wypisujący wyniki `sizeof` dla:

- `char`;
- `short`;
- `int`;
- `long`;
- `long long`;
- `float`;
- `double`;
- `long double`.

Skompiluj go na komputerze hosta. Jeśli masz dostęp do toolchaina dla MCU, skompiluj analogiczny program również dla targetu i porównaj wyniki.

### Ćwiczenie 4 — zakresy typów całkowitych

Użyj `<limits.h>`, aby wypisać:

- `INT_MIN`;
- `INT_MAX`;
- `UINT_MAX`;
- `LONG_MIN`;
- `LONG_MAX`;
- `ULLONG_MAX`.

Wyjaśnij, dlaczego wyniki mogą różnić się między platformami.

### Ćwiczenie 5 — typy zmiennoprzecinkowe

Napisz program deklarujący `float`, `double` i `long double`. Wypisz wartości z różną liczbą cyfr po przecinku.

Następnie porównaj:

```c
double result = 0.1 + 0.2;
```

z wartością `0.3`. Wyjaśnij zaobserwowaną różnicę.

### Ćwiczenie 6 — `_Bool` i `bool`

Napisz program, który:

1. deklaruje zmienną `_Bool`;
2. deklaruje zmienną `bool` z `<stdbool.h>`;
3. przypisuje im kolejno `0`, `1` i `25`;
4. wypisuje wyniki.

Wyjaśnij, dlaczego wartość `25` po konwersji do typu logicznego jest reprezentowana jako `1`.

### Ćwiczenie 7 — `void`

Napisz funkcję:

```c
void show_message(void);
```

Niech wypisuje komunikat. Wywołaj ją z `main`.

Wyjaśnij znaczenie obu wystąpień `void`.

### Ćwiczenie 8 — klasyfikacja typów

Przyporządkuj poniższe typy do kategorii: arytmetyczne, skalarne, wskaźnikowe lub `void`.

- `int`;
- `float`;
- `_Bool`;
- `unsigned char`;
- `int *`;
- `void`;
- `double`.

Zwróć uwagę, że typy arytmetyczne są jednocześnie skalarne.

### Ćwiczenie 9 — diagnostyka platformy

Przygotuj program, który wypisze:

- `CHAR_BIT`;
- rozmiar podstawowych typów;
- zakres `int`;
- zakres `long`;
- precyzję `float`, `double` i `long double` na podstawie `<float.h>`.

Zapisz wyniki i nazwę użytego kompilatora oraz targetu.

### Ćwiczenie 10 — wybór typu

Dobierz typ do każdej sytuacji i uzasadnij decyzję:

1. liczba wykrytych pakietów;
2. ujemna korekta temperatury;
3. surowy bajt odebrany przez UART;
4. napięcie po przeliczeniu pomiaru ADC;
5. flaga informująca o gotowości urządzenia;
6. licznik czasu o dużym zakresie.

Nie wystarczy podać samego typu. Wyjaśnij, jakie właściwości wartości wpłynęły na wybór.

---

## 18. Mini-projekt — diagnostyka typów platformy

### Cel

Przygotuj mały program diagnostyczny, który pokaże podstawowe właściwości typów danych w środowisku, w którym został skompilowany.

### Wymagania

Program powinien:

1. dołączać `<stdio.h>`, `<limits.h>` i `<float.h>`;
2. wypisywać liczbę bitów w bajcie;
3. wypisywać rozmiary podstawowych typów całkowitych i zmiennoprzecinkowych;
4. wypisywać minimalną i maksymalną wartość `int`;
5. wypisywać maksymalną wartość `unsigned int`;
6. wypisywać podstawowe informacje o precyzji typów zmiennoprzecinkowych;
7. kończyć działanie statusem sukcesu.

### Przykładowe rozwiązanie

```c
#include <float.h>
#include <limits.h>
#include <stdio.h>

/*
 * Program pokazuje właściwości podstawowych typów
 * w implementacji, dla której został skompilowany.
 */

int main(void)
{
    puts("=== C TYPE DIAGNOSTICS ===");

    printf("Bits in byte: %d\n", CHAR_BIT);

    puts("\nInteger type sizes:");
    printf("char: %zu\n", sizeof(char));
    printf("short: %zu\n", sizeof(short));
    printf("int: %zu\n", sizeof(int));
    printf("long: %zu\n", sizeof(long));
    printf("long long: %zu\n", sizeof(long long));

    puts("\nFloating-point type sizes:");
    printf("float: %zu\n", sizeof(float));
    printf("double: %zu\n", sizeof(double));
    printf("long double: %zu\n", sizeof(long double));

    puts("\nInteger limits:");
    printf("INT_MIN: %d\n", INT_MIN);
    printf("INT_MAX: %d\n", INT_MAX);
    printf("UINT_MAX: %u\n", UINT_MAX);

    puts("\nFloating-point precision:");
    printf("FLT_DIG: %d\n", FLT_DIG);
    printf("DBL_DIG: %d\n", DBL_DIG);
    printf("LDBL_DIG: %d\n", LDBL_DIG);

    return 0;
}
```

### Co należy zaobserwować?

Wynik programu opisuje konkretną implementację, dla której został skompilowany. Jeżeli skompilujesz go innym kompilatorem lub dla innej architektury, część wyników może być inna.

Nie traktuj wyniku z komputera jako dokumentacji każdego mikrokontrolera.

---

## 19. Pytania kontrolne

Spróbuj odpowiedzieć bez zaglądania do wcześniejszych sekcji.

1. Czym jest typ danych?
2. Dlaczego C wymaga określenia typu obiektu?
3. Czym różni się `char` od `signed char`?
4. Czy zwykły `char` zawsze jest typem ze znakiem?
5. Do czego służy `unsigned char`?
6. Jakie są podstawowe typy całkowite w C?
7. Czy `long` musi być większy od `int`?
8. Czy `int` zawsze ma 32 bity?
9. Co oznacza wariant `unsigned`?
10. Czym różnią się `float`, `double` i `long double`?
11. Jaki typ ma literał `3.14`?
12. Co oznacza przyrostek `f` w literałach zmiennoprzecinkowych?
13. Dlaczego `0.1 + 0.2` może nie dać dokładnie `0.3`?
14. Czym jest `_Bool`?
15. Skąd w standardach C17 i wcześniejszych bierze się wygodna nazwa `bool`?
16. Co oznacza przypisanie wartości `25` do `_Bool`?
17. Do czego służy `void` jako typ wyniku funkcji?
18. Czy można utworzyć zwykły obiekt typu `void`?
19. Jakie typy należą do typów arytmetycznych?
20. Jakie typy należą do typów skalarnych?
21. Czy `void` jest typem skalarnym?
22. Co zwraca operator `sizeof`?
23. Dlaczego `sizeof(char)` zawsze wynosi `1`?
24. Czy bajt w C musi mieć dokładnie 8 bitów?
25. Do czego służy `<limits.h>`?
26. Do czego służy `<float.h>`?
27. Dlaczego nie należy zakładać, że `long` ma 64 bity?
28. Dlaczego rozmiary typów mogą różnić się między komputerem a targetem MCU?

### Odpowiedzi kontrolne

1. Typ określa interpretację wartości, zakres, dozwolone operacje i właściwości obiektu.
2. Kompilator musi znać właściwości obiektu, aby sprawdzać operacje i generować kod.
3. `char` ma znakowość zależną od implementacji, a `signed char` jest zawsze typem ze znakiem.
4. Nie.
5. Do przechowywania wartości bajtowych i nieujemnych wartości całkowitych; jest też typem używanym przy dostępie do reprezentacji obiektów.
6. `_Bool`, typy `char`, `short`, `int`, `long` i `long long` wraz z odpowiednimi wariantami.
7. Nie musi być większy; może mieć taki sam rozmiar, ale standard gwarantuje odpowiednie relacje zakresów.
8. Nie.
9. Typ nie reprezentuje wartości ujemnych, a jego arytmetyka jest wykonywana modulo.
10. Zapewniają różne minimalne wymagania dotyczące precyzji i zakresu; szczegóły zależą od implementacji.
11. `double`.
12. Wskazuje literał typu `float`.
13. Niektórych ułamków dziesiętnych nie da się dokładnie przedstawić w reprezentacji zmiennoprzecinkowej.
14. Wbudowany typ logiczny przechowujący `0` lub `1`.
15. W C99, C11 i C17 nazwa `bool` jest udostępniana przez `<stdbool.h>`.
16. Wartość zostaje przekonwertowana na `1`, ponieważ jest niezerowa.
17. Oznacza, że funkcja nie zwraca wartości.
18. Nie.
19. Typy całkowite i zmiennoprzecinkowe.
20. Typy arytmetyczne i wskaźnikowe.
21. Nie.
22. Rozmiar typu lub obiektu w bajtach, jako wartość typu `size_t`.
23. Ponieważ bajt jest jednostką adresowalnej pamięci w modelu C, a `sizeof` wyraża rozmiar w takich jednostkach.
24. Nie; liczbę bitów w bajcie określa `CHAR_BIT`.
25. Do poznawania zakresów typów całkowitych i liczby bitów w bajcie.
26. Do poznawania zakresów i precyzji typów zmiennoprzecinkowych.
27. Ponieważ rozmiar zależy od implementacji i ABI.
28. Ponieważ używane są inne implementacje, ABI, architektury i toolchainy.

---

## 20. Najważniejsze pojęcia do zapamiętania

| Pojęcie | Znaczenie |
|---|---|
| Typ danych | Określa interpretację wartości, zakres i dozwolone operacje |
| Typ całkowity | Typ reprezentujący wartości całkowite |
| Typ zmiennoprzecinkowy | Typ reprezentujący wartości z częścią ułamkową |
| `char` | Podstawowy typ znakowy o znakowości zależnej od implementacji |
| `signed char` | Typ znakowy ze znakiem |
| `unsigned char` | Typ znakowy bez znaku, przydatny między innymi do danych bajtowych |
| `short` | Podstawowy typ całkowity o wymaganym minimalnym zakresie |
| `int` | Podstawowy typ całkowity |
| `long` | Typ całkowity o zakresie co najmniej takim jak `int` |
| `long long` | Typ całkowity o szerszym minimalnym zakresie |
| `float` | Typ zmiennoprzecinkowy |
| `double` | Typ zmiennoprzecinkowy o co najmniej precyzji `float` |
| `long double` | Typ zmiennoprzecinkowy o co najmniej precyzji `double` |
| `_Bool` | Wbudowany typ logiczny |
| `bool` | Wygodna nazwa typu logicznego; w C17 udostępniana przez `<stdbool.h>` |
| `void` | Typ oznaczający brak wartości |
| Typ arytmetyczny | Typ całkowity lub zmiennoprzecinkowy |
| Typ skalarny | Typ arytmetyczny lub wskaźnikowy |
| `sizeof` | Operator zwracający rozmiar w bajtach |
| `size_t` | Typ wyniku operatora `sizeof` |
| `CHAR_BIT` | Liczba bitów w bajcie |
| `<limits.h>` | Nagłówek z zakresami typów całkowitych |
| `<float.h>` | Nagłówek z właściwościami typów zmiennoprzecinkowych |
| ABI | Zestaw reguł określających między innymi reprezentację i przekazywanie danych na platformie |

---

## 21. Checklista ukończenia lekcji

Przed przejściem dalej sprawdź, czy potrafisz:

- [ ] Wyjaśnić, czym jest typ danych.
- [ ] Rozróżnić typ całkowity od zmiennoprzecinkowego.
- [ ] Wyjaśnić różnicę między `char`, `signed char` i `unsigned char`.
- [ ] Wyjaśnić, dlaczego znakowość `char` zależy od implementacji.
- [ ] Rozpoznać typy `short`, `int`, `long` i `long long`.
- [ ] Wyjaśnić różnicę między typem ze znakiem i bez znaku.
- [ ] Rozpoznać przyrostki literałów całkowitych.
- [ ] Rozróżnić `float`, `double` i `long double`.
- [ ] Wyjaśnić, dlaczego obliczenia zmiennoprzecinkowe mogą być niedokładne.
- [ ] Użyć `_Bool` oraz `bool`.
- [ ] Wyjaśnić, co oznacza `void`.
- [ ] Wskazać typy arytmetyczne.
- [ ] Wskazać typy skalarne.
- [ ] Użyć `sizeof` i poprawnie wypisać jego wynik przez `%zu`.
- [ ] Wyjaśnić, dlaczego `sizeof(char)` wynosi `1`.
- [ ] Odczytać zakresy typów przez `<limits.h>`.
- [ ] Odczytać właściwości typów zmiennoprzecinkowych przez `<float.h>`.
- [ ] Wyjaśnić, dlaczego rozmiar typu zależy od implementacji.
- [ ] Dobrać typ do prostej sytuacji embedded.
- [ ] Skompilować i uruchomić program diagnostyczny.

Jeżeli nie potrafisz jeszcze wykonać któregoś punktu, wróć do odpowiedniej sekcji i powtórz przykłady.

---

## 22. Co dalej?

W tej lekcji poznałeś podstawowe typy wbudowane języka C i dowiedziałeś się, że ich rozmiary oraz zakresy nie zawsze są identyczne na wszystkich platformach.

Następny temat to:

**2.2. Modyfikatory typów i typy o określonej szerokości**

W kolejnej lekcji rozwiniesz między innymi:

- `signed` i `unsigned`;
- `short` i `long` jako modyfikatory typów całkowitych;
- typy `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` i typy 64-bitowe;
- typy `int_leastN_t` i `int_fastN_t`;
- typy `intptr_t` i `uintptr_t`;
- typy `size_t` i `ptrdiff_t`;
- dobór typów do rejestrów, protokołów i formatów danych;
- przenośność typów w projektach embedded.

To naturalna kontynuacja: najpierw poznajesz podstawowe typy języka, a następnie uczysz się świadomie wybierać typ o wymaganej szerokości i zakresie.

---

## 23. Końcowe podsumowanie

Podstawowe typy danych w C dzielą się na kilka grup. Typy całkowite służą do przechowywania wartości całkowitych, typy zmiennoprzecinkowe do przybliżonego reprezentowania wartości ułamkowych, `_Bool` do wartości logicznych, a `void` do oznaczania braku wartości.

Najważniejsze zasady:

1. `char`, `signed char` i `unsigned char` nie są zamiennymi nazwami tego samego typu.
2. Znakowość zwykłego `char` zależy od implementacji.
3. `short`, `int`, `long` i `long long` mają określone minimalne wymagania, ale nie jeden uniwersalny rozmiar.
4. `float`, `double` i `long double` mogą różnić się zakresem i precyzją zależnie od implementacji.
5. `bool` w kodzie C17 pochodzi z `<stdbool.h>`, a `_Bool` jest typem wbudowanym.
6. `void` oznacza brak wartości i nie jest typem skalarnym.
7. Typy arytmetyczne obejmują typy całkowite i zmiennoprzecinkowe.
8. Typy skalarne obejmują typy arytmetyczne i wskaźnikowe.
9. `sizeof` podaje rozmiar w bajtach, a `CHAR_BIT` określa liczbę bitów w bajcie.
10. Właściwości typów sprawdzaj dla rzeczywistego toolchaina i targetu, na którym ma działać program.

**Lekcja 2.1 jest ukończona, gdy potrafisz nie tylko wymienić podstawowe typy C, ale również wyjaśnić ich przeznaczenie, ograniczenia i zależność od konkretnej implementacji.**

# 2.2. Modyfikatory typów i typy o określonej szerokości

## Cel lekcji

Po ukończeniu tej lekcji powinieneś umieć:

- wyjaśnić, jaką rolę pełnią słowa kluczowe `signed`, `unsigned`, `short` i `long`;
- rozpoznawać poprawne kombinacje specyfikatorów typów całkowitych;
- rozumieć różnicę między typem, jego rozmiarem, zakresem i rangą konwersji;
- odczytywać gwarancje standardu C dotyczące minimalnych zakresów typów;
- sprawdzać rzeczywiste właściwości typów za pomocą `<limits.h>`;
- rozumieć, dlaczego `int` nie musi mieć 32 bitów, a `long` może mieć różną szerokość na różnych platformach;
- stosować typy o określonej szerokości, takie jak `uint8_t`, `int16_t` i `uint32_t`;
- odróżniać typy dokładnej szerokości od typów co najmniej określonej szerokości oraz typów najszybszych;
- poprawnie dobierać typy do liczników, rozmiarów, masek bitowych, rejestrów i protokołów;
- rozpoznawać pułapki promocji całkowitoliczbowych i konwersji między typami ze znakiem oraz bez znaku;
- unikać przepełnień, błędnych porównań i nieprzenośnych założeń w kodzie embedded;
- odróżniać gwarancje standardu C od właściwości kompilatora, ABI, CPU, MCU, SDK i płytki.

Modyfikatory typów pozwalają precyzyjniej określać właściwości typów całkowitych. Dzięki nim można zdecydować, czy obiekt ma reprezentować wartości ujemne, jaki minimalny zakres jest potrzebny oraz czy używany typ ma być krótki, zwykły czy długi. W programowaniu systemowym i embedded te decyzje mają znaczenie dla pamięci, wydajności, komunikacji i poprawnej obsługi sprzętu.

---

## 1. Po co istnieją modyfikatory typów?

W poprzedniej lekcji poznaliśmy podstawowe typy całkowite: `char`, `short`, `int`, `long` i `long long`. Same nazwy nie mówią jednak, jaki dokładnie zakres wartości będzie dostępny na każdej platformie.

Modyfikatory pozwalają doprecyzować deklarację.

```c
int temperature = -12;
unsigned int packet_count = 500U;
short int offset = -120;
long int file_size = 5000000L;
long long int total_ticks = 9000000000LL;
```

W powyższym kodzie:

- `signed` i `unsigned` określają, czy typ całkowity jest ze znakiem, czy bez znaku;
- `short` i `long` wybierają wariant typu całkowitego o określonej relacji rang i minimalnych zakresach;
- `int` może występować jawnie albo być pominięty w dozwolonych kombinacjach;
- sufiksy `U`, `L` i `LL` określają typ literału całkowitego, a nie typ zmiennej.

Nie należy zakładać, że modyfikator oznacza prostą, uniwersalną liczbę bitów. Na przykład `short` nie oznacza w standardzie „zawsze 16 bitów”, a `long` nie oznacza „zawsze 64 bity”.

### 1.1. Cztery różne pojęcia

Warto od początku odróżniać cztery właściwości:

1. **Rozmiar obiektu** – wynik `sizeof`, wyrażony w bajtach C.
2. **Szerokość reprezentacji** – liczba bitów używanych przez reprezentację typu; nie zawsze można ją utożsamiać z `sizeof(type) * CHAR_BIT`, ponieważ implementacja może mieć bity dopełniające.
3. **Zakres wartości** – najmniejsza i największa wartość, którą typ może reprezentować.
4. **Ranga konwersji całkowitoliczbowej** – właściwość określająca kolejność typów w regułach promocji i konwersji arytmetycznych.

Dwa typy mogą mieć ten sam rozmiar, a mimo to różnić się rangą lub zakresem. Nie wolno wyciągać wszystkich wniosków wyłącznie z `sizeof`.

### 1.2. Typy całkowite a typy arytmetyczne

Modyfikatory `signed`, `unsigned`, `short` i `long` dotyczą typów całkowitych. Nie służą do modyfikowania `float` ani `double` w taki sam sposób.

Przykładowo:

```c
unsigned int count = 10U;
long long int ticks = 123456789LL;
long double precise_value = 1.25L;
```

`long double` jest osobnym wariantem typu zmiennoprzecinkowego. Nie jest tym samym mechanizmem co `long int`.

---

## 2. Modyfikator `signed`

Modyfikator `signed` wskazuje, że typ całkowity jest typem ze znakiem. Taki typ może reprezentować wartości ujemne, zero i dodatnie.

```c
signed int temperature = -15;
signed short int correction = -200;
signed long int offset = -100000L;
```

W przypadku `int` słowo `signed` można pominąć:

```c
int temperature = -15;
signed int same_temperature = -15;
```

Obie deklaracje oznaczają ten sam typ.

### 2.1. `signed char` a `char`

To ważny wyjątek, który często powoduje nieporozumienia.

```c
char a = 'A';
signed char b = -10;
unsigned char c = 250U;
```

Standard C rozróżnia trzy typy:

- `char`;
- `signed char`;
- `unsigned char`.

`char` jest osobnym typem, a jego zachowanie pod względem znaku zależy od implementacji. Może zachowywać się jak typ ze znakiem albo bez znaku. Natomiast `signed char` zawsze jest typem ze znakiem, a `unsigned char` zawsze jest typem bez znaku.

Nie oznacza to, że `char` jest aliasem `signed char`. Są to odrębne typy, nawet jeśli na danej platformie mają ten sam zakres i reprezentację.

**Praktyczna reguła:**

- używaj `char` przede wszystkim do przechowywania znaków tekstu;
- używaj `signed char`, jeśli naprawdę potrzebujesz małej liczby ze znakiem;
- używaj `unsigned char` do pracy z bajtami i surową reprezentacją danych.

### 2.2. Gdzie `signed` ma sens?

Typy ze znakiem są naturalnym wyborem, gdy wartość może być ujemna.

```c
int16_t temperature_correction = -25;
int32_t position_error = -1200;
```

Przykładowe zastosowania:

- różnica między wartością zadaną a zmierzoną;
- przesunięcie względem punktu odniesienia;
- temperatura, jeśli zakres obejmuje wartości poniżej zera;
- wynik odejmowania, który może być ujemny;
- współrzędne lub błędy regulacji.

W embedded nie należy automatycznie wybierać typu bez znaku tylko dlatego, że „mikrokontroler operuje na bitach”. Jeżeli znaczenie wielkości dopuszcza wartości ujemne, typ ze znakiem często lepiej opisuje model danych.

### 2.3. Reprezentacja liczb ze znakiem

W standardzie C17 dopuszczone były różne reprezentacje liczb całkowitych ze znakiem, między innymi uzupełnienie do dwóch, uzupełnienie do jedności i znak-moduł. C23 wymaga reprezentacji w kodzie uzupełnień do dwóch dla typów całkowitych ze znakiem.

Nie należy jednak przenosić właściwości konkretnej reprezentacji na wszystkie starsze implementacje C. Projekt może być kompilowany starszym kompilatorem lub w trybie starszego standardu.

W praktyce współczesne procesory ogólnego przeznaczenia i typowe MCU wykorzystują reprezentację uzupełnień do dwóch, ale w dokumentacji przenośnego kodu warto wskazywać, z jakiego standardu C korzysta projekt.

---

## 3. Modyfikator `unsigned`

Modyfikator `unsigned` określa typ całkowity bez znaku. Taki typ reprezentuje zero i wartości dodatnie, ale nie wartości ujemne.

```c
unsigned int packet_count = 100U;
unsigned short int adc_raw = 4095U;
unsigned long int elapsed_ms = 100000UL;
```

Dla typów całkowitych innych niż `char` można często pominąć słowo `int`:

```c
unsigned int a = 10U;
unsigned b = 10U;             /* ten sam typ co unsigned int */
unsigned short c = 10U;       /* unsigned short int */
unsigned long d = 10UL;       /* unsigned long int */
```

### 3.1. Zakres typu bez znaku

Dla typu bez znaku standard gwarantuje zakres od zera do wartości \(2^N - 1\), gdzie \(N\) jest szerokością jego reprezentacji wartości. Dla typów o minimalnych szerokościach wynikających ze standardu oznacza to co najmniej następujące zakresy:

| Typ | Minimalna szerokość wartości | Minimalny zakres gwarantowany |
|---|---:|---:|
| `unsigned char` | 8 bitów | 0 do 255 |
| `unsigned short` | 16 bitów | 0 do 65535 |
| `unsigned int` | 16 bitów | 0 do 65535 |
| `unsigned long` | 32 bity | 0 do 4294967295 |
| `unsigned long long` | 64 bity | 0 do 18446744073709551615 |

To są minimalne gwarancje standardu, a nie deklaracja, że każdy typ ma dokładnie podaną szerokość.

### 3.2. Arytmetyka bez znaku zawija się modulo

Arytmetyka na typach całkowitych bez znaku jest zdefiniowana modulo \(2^N\), gdzie \(N\) jest szerokością typu.

Przykład:

```c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    unsigned int value = UINT_MAX;

    value = value + 1U;

    printf("Wynik: %u\n", value);

    return 0;
}
```

Po dodaniu jedynki do `UINT_MAX` wynik wynosi zero.

To nie jest niezdefiniowane zachowanie. Jest to określona przez standard arytmetyka modulo.

**Uwaga:** fakt, że zawijanie jest zdefiniowane, nie oznacza, że jest pożądane. Jeżeli licznik czasu, rozmiar bufora albo liczba elementów zawinie się nieoczekiwanie, logika programu może zostać uszkodzona.

### 3.3. Kiedy używać `unsigned`?

Typy bez znaku są przydatne między innymi dla:

- masek bitowych;
- pól protokołów, które z definicji nie reprezentują wartości ujemnych;
- surowych wartości ADC;
- liczników o znanym nieujemnym zakresie;
- identyfikatorów i numerów elementów, jeśli ich model nie wymaga wartości ujemnych;
- rozmiarów reprezentowanych przez typy przeznaczone do tego celu, np. `size_t`.

Nie należy jednak wybierać `unsigned` wyłącznie po to, aby „zyskać jeden bit”. Konwersje między typami ze znakiem i bez znaku bywają zaskakujące, a odejmowanie indeksów lub porównywanie wartości może prowadzić do błędów.

### 3.4. Niebezpieczne odejmowanie

```c
#include <stdio.h>

int main(void)
{
    unsigned int count = 3U;

    printf("%u\n", count - 5U);

    return 0;
}
```

Wynik nie będzie równy `-2`. Operacja jest wykonywana jako arytmetyka bez znaku i zawija się modulo zakres typu.

Jeśli potrzebujesz wyniku ujemnego, użyj odpowiedniego typu ze znakiem i zadbaj o bezpieczne konwersje.

---

## 4. Modyfikator `short`

`short` wybiera krótki wariant typu całkowitego. Poprawne deklaracje obejmują:

```c
short a;
short int b;
signed short c;
signed short int d;
unsigned short e;
unsigned short int f;
```

`short` bez dodatkowego słowa `signed` oznacza typ ze znakiem.

Standard gwarantuje, że `short` ma co najmniej 16 bitów szerokości wartości. Nie gwarantuje jednak, że ma dokładnie 16 bitów.

### 4.1. Minimalny zakres

Dla `short` standard gwarantuje co najmniej zakres:

\[
-32767 \ldots 32767
\]

Dla `unsigned short`:

\[
0 \ldots 65535
\]

Dokładne granice na danej platformie sprawdzisz przez:

- `SHRT_MIN`;
- `SHRT_MAX`;
- `USHRT_MAX`.

Makra te są zdefiniowane w `<limits.h>`.

### 4.2. Czy `short` zawsze oszczędza pamięć?

Nie. `short` ma rangę niższą niż `int`, ale standard nie wymaga, aby na każdej platformie zajmował mniej bajtów niż `int`. Gwarantowana jest relacja zakresów i rang, a nie uniwersalna liczba bajtów.

Na wielu typowych platformach:

- `short` ma 16 bitów;
- `int` ma 32 bity.

Na innych implementacjach rozmiary mogą być inne, o ile spełnione są wymagania standardu.

Wybór `short` powinien wynikać z wymagań zakresu, pamięci i interfejsu, a nie z niezweryfikowanego założenia.

### 4.3. Promocja `short` do `int`

W wyrażeniach arytmetycznych typy całkowite o randze niższej niż `int` podlegają promocji całkowitoliczbowej. W typowej sytuacji `short` zostanie więc przekształcony do `int` przed wykonaniem działania.

```c
#include <stdio.h>

int main(void)
{
    short a = 100;
    short b = 200;

    int result = a + b;

    printf("%d\n", result);

    return 0;
}
```

Mimo że `a` i `b` mają typ `short`, dodawanie zwykle odbywa się po promocji do `int`. Nie należy zakładać, że każde wyrażenie z operandami typu `short` jest obliczane w typie `short`.

---

## 5. Modyfikator `long`

`long` wybiera długi wariant typu całkowitego lub, w kombinacji `long double`, wariant typu zmiennoprzecinkowego.

W tej części interesuje nas typ całkowity:

```c
long value = 1000000L;
long int another_value = 2000000L;
signed long int signed_value = -3000000L;
unsigned long int counter = 4000000UL;
```

`long` bez `signed` oznacza typ ze znakiem.

### 5.1. Minimalny zakres

Standard gwarantuje dla `long` co najmniej zakres:

\[
-2147483647 \ldots 2147483647
\]

Dla `unsigned long` co najmniej:

\[
0 \ldots 4294967295
\]

Makra z `<limits.h>`:

- `LONG_MIN`;
- `LONG_MAX`;
- `ULONG_MAX`.

### 5.2. `long` nie zawsze oznacza 64 bity

To jedna z najważniejszych różnic między platformami.

W popularnych modelach danych spotyka się między innymi:

| Model | `int` | `long` | Wskaźnik |
|---|---:|---:|---:|
| ILP32 | 32 bity | 32 bity | 32 bity |
| LP64 | 32 bity | 64 bity | 64 bity |
| LLP64 | 32 bity | 32 bity | 64 bity |

Są to popularne modele ABI, a nie reguły narzucone wszystkim implementacjom C.

Przykładowo systemy Unix-like 64-bitowe często używają LP64, natomiast 64-bitowy Windows używa LLP64. Dlatego `long` może mieć 32 bity na 64-bitowym Windowsie, mimo że wskaźniki mają 64 bity.

Jeżeli potrzebujesz dokładnie 64-bitowej liczby całkowitej, nie zakładaj, że `long` spełni to wymaganie. Rozważ `int64_t` albo `uint64_t`, jeśli implementacja je udostępnia.

### 5.3. `long` a `long double`

Nie myl następujących deklaracji:

```c
long int whole_number = 123456L;
long double fractional_number = 1.234567890123L;
```

Pierwsza deklaruje typ całkowity. Druga deklaruje typ zmiennoprzecinkowy.

---

## 6. Modyfikator `long long`

`long long` wprowadza wariant typu całkowitego o większym minimalnym zakresie niż `long`.

```c
long long int total_ticks = 9000000000LL;
unsigned long long int unique_id = 18000000000ULL;
```

Słowo `int` można pominąć:

```c
long long value = 123456789LL;
unsigned long long counter = 123456789ULL;
```

Standard gwarantuje dla `long long` co najmniej 64 bity szerokości wartości.

Minimalny zakres typu ze znakiem wynosi:

\[
-9223372036854775807 \ldots 9223372036854775807
\]

Dla `unsigned long long`:

\[
0 \ldots 18446744073709551615
\]

Odpowiadające makra:

- `LLONG_MIN`;
- `LLONG_MAX`;
- `ULLONG_MAX`.

`long long` jest przydatny dla liczników, znaczników czasu, dużych identyfikatorów i obliczeń, w których zakres `int` lub `long` jest niewystarczający.

Nie oznacza to, że powinien być używany wszędzie. Na małym MCU operacje 64-bitowe mogą wymagać kilku instrukcji, dodatkowego kodu bibliotecznego lub większego czasu wykonania. To zależy od architektury i kompilatora.

---

## 7. Poprawne kombinacje modyfikatorów

Deklaracje typów całkowitych są tworzone z określonych kombinacji słów kluczowych. Nie każda dowolna kolejność lub kombinacja jest poprawna.

### 7.1. Typy ze znakiem

```c
signed char a;

signed short b;
signed short int c;

signed int d;

signed long e;
signed long int f;

signed long long g;
signed long long int h;
```

### 7.2. Typy bez znaku

```c
unsigned char a;

unsigned short b;
unsigned short int c;

unsigned int d;

unsigned long e;
unsigned long int f;

unsigned long long g;
unsigned long long int h;
```

### 7.3. Zestawienie skróconych nazw

| Zapis | Pełna postać | Charakter |
|---|---|---|
| `short` | `short int` | ze znakiem |
| `signed short` | `signed short int` | ze znakiem |
| `unsigned short` | `unsigned short int` | bez znaku |
| `int` | `signed int` | ze znakiem |
| `unsigned` | `unsigned int` | bez znaku |
| `long` | `long int` | ze znakiem |
| `unsigned long` | `unsigned long int` | bez znaku |
| `long long` | `long long int` | ze znakiem |
| `unsigned long long` | `unsigned long long int` | bez znaku |

W codziennym kodzie najczęściej spotkasz krótsze formy: `unsigned int`, `long`, `long long`, `unsigned long long`.

### 7.4. Przykłady niepoprawnych deklaracji

```c
/* signed unsigned int value; */ /* niepoprawne */
/* short long int value; */      /* niepoprawne */
/* unsigned float value; */      /* niepoprawne */
/* long short value; */          /* niepoprawne */
```

Nie można jednocześnie określić typu jako `signed` i `unsigned`. Nie można też dowolnie łączyć `short` i `long`.

---

## 8. Minimalne gwarancje standardu C

Standard C nie narzuca jednej, identycznej dla wszystkich platform szerokości każdego typu. Definiuje jednak minimalne wymagania, które implementacja musi spełnić.

### 8.1. Minimalne zakresy typów całkowitych

Poniższa tabela przedstawia minimalne zakresy wymagane przez standard dla typowych typów całkowitych.

| Typ | Minimalna wartość | Maksymalna wartość |
|---|---:|---:|
| `signed char` | -127 | 127 |
| `unsigned char` | 0 | 255 |
| `short` | -32767 | 32767 |
| `unsigned short` | 0 | 65535 |
| `int` | -32767 | 32767 |
| `unsigned int` | 0 | 65535 |
| `long` | -2147483647 | 2147483647 |
| `unsigned long` | 0 | 4294967295 |
| `long long` | -9223372036854775807 | 9223372036854775807 |
| `unsigned long long` | 0 | 18446744073709551615 |

Ważne: tabela pokazuje minima standardu. Rzeczywiste zakresy mogą być większe.

### 8.2. Relacje rozmiarów

Standard wymaga określonych relacji między zakresami i rangami typów. W uproszczeniu:

- `short` nie ma większego zakresu niż `int`;
- `int` nie ma większego zakresu niż `long`;
- `long` nie ma większego zakresu niż `long long`;
- typy bez znaku mają zakres zaczynający się od zera;
- `long long` ma co najmniej zakres wymagany dla `long`.

Nie należy jednak z tego wyprowadzać twierdzenia, że każdy kolejny typ musi zajmować więcej bajtów. Ranga i zakres nie są tym samym co rozmiar obiektu.

### 8.3. `CHAR_BIT` i bajt C

W C bajt nie musi mieć 8 bitów. Liczbę bitów w bajcie określa makro `CHAR_BIT` z `<limits.h>`.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("Bitow w bajcie C: %d\n", CHAR_BIT);
    printf("sizeof(char): %zu\n", sizeof(char));

    return 0;
}
```

Standard gwarantuje, że `sizeof(char)` wynosi 1. Nie gwarantuje jednak, że jeden bajt C ma dokładnie 8 bitów.

Na zdecydowanej większości współczesnych platform spotkasz `CHAR_BIT == 8`, ale przenośny kod powinien odróżniać bajt C od ośmiobitowego oktetu.

### 8.4. Dlaczego `sizeof` nie wystarcza?

```c
printf("int: %zu\n", sizeof(int));
```

Wynik mówi, ile bajtów C zajmuje obiekt typu `int`. Aby obliczyć liczbę bitów zajmowanych przez jego reprezentację obiektową, można użyć:

```c
sizeof(int) * CHAR_BIT
```

Nie jest to jednak automatycznie liczba bitów wartości. W implementacjach dopuszczających bity dopełniające część bitów może nie uczestniczyć w reprezentacji wartości.

---

## 9. Sprawdzanie zakresów przez `<limits.h>`

Nie zgaduj zakresu typu na podstawie nazwy. Użyj makr z `<limits.h>`.

### 9.1. Program diagnostyczny

```c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    printf("CHAR_BIT       = %d\n", CHAR_BIT);

    printf("SCHAR_MIN      = %d\n", SCHAR_MIN);
    printf("SCHAR_MAX      = %d\n", SCHAR_MAX);
    printf("UCHAR_MAX      = %u\n", (unsigned)UCHAR_MAX);

    printf("SHRT_MIN       = %d\n", SHRT_MIN);
    printf("SHRT_MAX       = %d\n", SHRT_MAX);
    printf("USHRT_MAX      = %u\n", (unsigned)USHRT_MAX);

    printf("INT_MIN        = %d\n", INT_MIN);
    printf("INT_MAX        = %d\n", INT_MAX);
    printf("UINT_MAX       = %u\n", UINT_MAX);

    printf("LONG_MIN       = %ld\n", LONG_MIN);
    printf("LONG_MAX       = %ld\n", LONG_MAX);
    printf("ULONG_MAX      = %lu\n", ULONG_MAX);

    printf("LLONG_MIN      = %lld\n", LLONG_MIN);
    printf("LLONG_MAX      = %lld\n", LLONG_MAX);
    printf("ULLONG_MAX     = %llu\n", ULLONG_MAX);

    return 0;
}
```

Przykładowa kompilacja GCC:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic limits_demo.c -o limits_demo
```

Wynik zależy od implementacji. Na typowym systemie z 8-bitowym bajtem i 32-bitowym `int` zobaczysz między innymi `INT_MAX` równy 2147483647. Nie traktuj tego przykładowego wyniku jako gwarancji dla każdej platformy.

### 9.2. Dlaczego stosujemy odpowiednie formaty `printf`?

Format musi odpowiadać typowi argumentu po promocjach.

| Typ argumentu | Typowy specyfikator |
|---|---|
| `int` | `%d` |
| `unsigned int` | `%u` |
| `long` | `%ld` |
| `unsigned long` | `%lu` |
| `long long` | `%lld` |
| `unsigned long long` | `%llu` |
| `size_t` | `%zu` |

Niezgodność specyfikatora z rzeczywistym typem argumentu funkcji wariadycznej, takiej jak `printf`, może prowadzić do niezdefiniowanego zachowania.

Nie używaj `%d` do wypisywania `long`, jeśli nie masz gwarancji, że typ argumentu jest zgodny. Nie używaj `%u` dla `size_t`; do tego służy `%zu` w standardach obsługujących ten specyfikator.

---

## 10. Typy o określonej szerokości z `<stdint.h>`

Nazwy `int`, `long` i `short` nie gwarantują jednej konkretnej liczby bitów. W kodzie, który wymaga precyzyjnej szerokości, standardowa biblioteka udostępnia typy z nagłówka `<stdint.h>`.

```c
#include <stdint.h>

int8_t temperature_delta;
uint8_t status_byte;

int16_t sensor_offset;
uint16_t adc_value;

int32_t position;
uint32_t packet_length;

int64_t timestamp;
uint64_t total_bytes;
```

Typy te pozwalają wyrazić intencję znacznie precyzyjniej niż ogólne `int` lub `long`.

### 10.1. Typy dokładnej szerokości

Do rodziny typów dokładnej szerokości należą:

- `int8_t`, `int16_t`, `int32_t`, `int64_t`;
- `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`.

Są to typy opcjonalne. Implementacja udostępnia dany typ, jeśli ma odpowiedni typ całkowity o dokładnie wymaganej szerokości i bez bitów dopełniających.

Dlatego nie należy zakładać, że każdy kompilator C na każdej możliwej architekturze musi udostępnić wszystkie te nazwy.

Na typowych współczesnych MCU i komputerach są one dostępne.

### 10.2. Typy co najmniej określonej szerokości

Standard definiuje również typy, które mają co najmniej określoną szerokość:

- `int_least8_t`, `int_least16_t`, `int_least32_t`, `int_least64_t`;
- `uint_least8_t`, `uint_least16_t`, `uint_least32_t`, `uint_least64_t`.

Są przydatne, gdy ważniejsza jest gwarancja minimalnego zakresu niż dokładna liczba bitów.

Przykładowo:

```c
#include <stdint.h>

uint_least16_t sample_count;
```

Typ ten może mieć szerokość większą niż 16 bitów, jeżeli implementacja nie ma odpowiedniego typu dokładnie 16-bitowego.

### 10.3. Typy najszybsze

Dostępne są też typy:

- `int_fast8_t`, `int_fast16_t`, `int_fast32_t`, `int_fast64_t`;
- `uint_fast8_t`, `uint_fast16_t`, `uint_fast32_t`, `uint_fast64_t`.

Ich celem jest wskazanie typu o co najmniej wymaganej szerokości, który na danej implementacji może być efektywny w typowych operacjach.

Przykład:

```c
#include <stdint.h>

uint_fast16_t fast_counter;
```

Nazwa `fast` nie jest obietnicą, że typ będzie najszybszy w każdej sytuacji, w każdym wyrażeniu i na każdym MCU. To decyzja implementacji biblioteki dla danej platformy.

### 10.4. Typy maksymalnej szerokości

Nagłówek `<stdint.h>` udostępnia również:

- `intmax_t`;
- `uintmax_t`.

Są to typy całkowite ze znakiem i bez znaku zdolne reprezentować odpowiednio wartości każdego obsługiwanego typu całkowitego ze znakiem i bez znaku.

Mogą być przydatne w ogólnych narzędziach, konwersjach i diagnostyce, gdy potrzebujesz typu o maksymalnym zakresie dostępnym w implementacji.

### 10.5. Zestawienie rodzin typów

| Rodzina | Przykład | Co gwarantuje nazwa? |
|---|---|---|
| Dokładnej szerokości | `uint32_t` | dokładnie 32 bity, bez bitów dopełniających |
| Co najmniej określonej szerokości | `uint_least32_t` | co najmniej 32 bity |
| Szybka | `uint_fast32_t` | co najmniej 32 bity, wariant wybrany przez implementację jako szybki |
| Maksymalnej szerokości | `uintmax_t` | zakres obejmujący obsługiwane typy bez znaku |

### 10.6. Kiedy wybrać którą rodzinę?

- **`uint8_t`** – gdy interfejs, format danych lub protokół wymaga dokładnie 8 bitów i implementacja udostępnia ten typ.
- **`uint_least8_t`** – gdy wystarczy co najmniej 8 bitów, a typ dokładnej szerokości nie jest konieczny.
- **`uint_fast8_t`** – gdy potrzebujesz co najmniej 8 bitów i chcesz pozostawić implementacji wybór efektywnego typu.
- **`uintmax_t`** – gdy potrzebujesz typu obejmującego zakres wszystkich obsługiwanych typów bez znaku.

W embedded typ dokładnej szerokości jest często naturalnym wyborem dla pól protokołu, buforów bajtowych i rejestrów opisanych w dokumentacji jako 8-, 16- lub 32-bitowe. Nadal trzeba jednak sprawdzić wymagania konkretnego interfejsu i kompilatora.

---

## 11. Typy związane z rozmiarami i różnicami wskaźników

W C istnieją również typy przeznaczone do określonych zadań związanych z pamięcią.

### 11.1. `size_t`

`size_t` jest typem całkowitym bez znaku używanym do reprezentowania rozmiarów obiektów w bajtach C.

Przykład:

```c
#include <stdio.h>
#include <stddef.h>

int main(void)
{
    int values[10];
    size_t count = sizeof values / sizeof values[0];

    printf("Liczba elementow: %zu\n", count);

    return 0;
}
```

Nie należy zakładać, że `size_t` jest zawsze `unsigned int` albo `unsigned long`. Konkretna definicja zależy od implementacji.

### 11.2. `ptrdiff_t`

`ptrdiff_t` jest typem ze znakiem używanym do reprezentowania różnicy między wskaźnikami do elementów tego samego obiektu tablicowego (lub pozycji jeden za końcem), o ile wynik mieści się w tym typie.

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    int values[] = { 10, 20, 30, 40 };

    int *first = &values[0];
    int *last = &values[3];

    ptrdiff_t distance = last - first;

    printf("Odleglosc: %td\n", distance);

    return 0;
}
```

Wynik jest wyrażony w liczbie elementów, a nie bajtów.

### 11.3. `intptr_t` i `uintptr_t`

Jeśli implementacja udostępnia te typy w `<stdint.h>`, są to typy całkowite zdolne przechować konwersję wskaźnika do odpowiedniego typu całkowitego i z powrotem zgodnie z gwarancjami standardu dla tych typów.

Są opcjonalne. Nie należy traktować ich jako uniwersalnego sposobu na dowolną arytmetykę adresów. Konwersje wskaźników do liczb całkowitych i z powrotem trzeba stosować tylko wtedy, gdy platforma i wymagania programu to uzasadniają.

---

## 12. Literały całkowite i sufiksy

Typ wyrażenia zależy nie tylko od deklaracji zmiennej. Istotny jest również typ literału.

```c
int a = 100;
unsigned int b = 100U;
long c = 100L;
unsigned long d = 100UL;
long long e = 100LL;
unsigned long long f = 100ULL;
```

### 12.1. Najważniejsze sufiksy

| Sufiks | Znaczenie |
|---|---|
| `U` lub `u` | typ bez znaku |
| `L` lub `l` | wariant `long` |
| `LL` lub `ll` | wariant `long long` |
| `UL`, `LU` | `unsigned long` |
| `ULL`, `LLU` | `unsigned long long` |

Przykłady:

```c
unsigned int mask = 0x0FU;
unsigned long timeout = 1000UL;
unsigned long long capacity = 5000000000ULL;
```

Sufiks nie jest dekoracją. Wpływa na typ literału i późniejsze konwersje.

### 12.2. Literały dziesiętne, ósemkowe i szesnastkowe

```c
int decimal = 25;
int octal = 031;
int hexadecimal = 0x19;
```

Wszystkie trzy wartości oznaczają liczbę dziesiętną 25.

Literały zaczynające się od `0` są ósemkowe. Literały z prefiksem `0x` lub `0X` są szesnastkowe.

W kodzie embedded często spotkasz zapis szesnastkowy, ponieważ ułatwia analizę pól bitowych:

```c
uint32_t control_register = 0x00000005U;
```

### 12.3. Typ literału może zaskoczyć

Nie zakładaj, że każdy literał bez sufiksu ma typ `int`. Jeżeli jego wartość nie mieści się w `int`, reguły doboru typu literału zależą od podstawy zapisu i listy kandydatów określonej przez standard.

Jeśli zapisujesz dużą wartość, użyj czytelnego sufiksu odpowiedniego do zamierzonego typu:

```c
unsigned long long timeout_ticks = 5000000000ULL;
```

---

## 13. Promocje całkowitoliczbowe

Jednym z najważniejszych mechanizmów C są promocje całkowitoliczbowe. Wiele małych typów całkowitych jest automatycznie przekształcanych do `int` albo `unsigned int` przed wykonaniem operacji.

Dotyczy to między innymi:

- `_Bool`;
- `char`;
- `signed char`;
- `unsigned char`;
- `short`;
- `unsigned short`;
- wybranych typów wyliczeniowych.

Jeżeli `int` może reprezentować wszystkie wartości pierwotnego typu, wartość jest promowana do `int`. W przeciwnym razie jest promowana do `unsigned int`.

### 13.1. Przykład promocji

```c
#include <stdio.h>

int main(void)
{
    unsigned char a = 200U;
    unsigned char b = 100U;

    int result = a + b;

    printf("%d\n", result);

    return 0;
}
```

Wynik to 300 na typowej implementacji, ponieważ oba operandy są promowane do `int` przed dodawaniem.

Nie oznacza to, że zmienna `a` zmieniła swój typ. Promocja dotyczy wartości użytej w wyrażeniu.

### 13.2. Promocja może zmienić zachowanie operatora

```c
unsigned char value = 255U;
value++;
```

Przed przypisaniem wynik operacji jest obliczany po promocji, a następnie konwertowany z powrotem do `unsigned char`. Ostateczna wartość zależy od zakresu `unsigned char`; konwersja do typu bez znaku daje wartość modulo jego zakresu.

### 13.3. Nie zakładaj, że małe typy oznaczają małe obliczenia

Deklaracja:

```c
uint8_t a = 200U;
uint8_t b = 100U;
uint8_t result = a + b;
```

nie oznacza, że dodawanie musi być wykonane w 8 bitach. Jeśli `uint8_t` jest zdefiniowany jako typ o randze niższej niż `int`, jego wartości są promowane przed dodawaniem.

Wynik 300 jest następnie konwertowany do `uint8_t`, co daje 44 na implementacji z 8-bitowym `uint8_t`.

To rozróżnienie ma znaczenie w analizie przepełnień, kodu sterowników i operacji bitowych.

---

## 14. Konwersje między typami ze znakiem i bez znaku

Mieszanie typów ze znakiem i bez znaku jest jednym z częstszych źródeł błędów w C.

### 14.1. Konwersja wartości ujemnej do typu bez znaku

Konwersja do typu bez znaku jest określona modulo \(2^N\), gdzie \(N\) jest szerokością typu docelowego.

```c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
    int value = -1;
    uint8_t converted = (uint8_t)value;

    printf("%u\n", (unsigned)converted);

    return 0;
}
```

Jeżeli `uint8_t` istnieje i ma 8 bitów, wynik wynosi 255.

Nie jest to sposób na „zachowanie minusa”. To matematyczna konwersja modulo zakres typu bez znaku.

### 14.2. Porównanie signed/unsigned

```c
#include <stdio.h>

int main(void)
{
    int temperature = -1;
    unsigned int threshold = 1U;

    if (temperature < threshold) {
        puts("temperature jest mniejsze");
    } else {
        puts("temperature nie jest mniejsze");
    }

    return 0;
}
```

To porównanie może dać wynik niezgodny z intuicją. W typowej implementacji `int` i `unsigned int` mają tę samą rangę, więc wartość `temperature` zostaje przekształcona do `unsigned int`. Wtedy `-1` staje się dużą wartością bez znaku i warunek jest fałszywy.

Nie mieszaj typów ze znakiem i bez znaku bez świadomego uzasadnienia.

### 14.3. Bezpieczniejsza wersja

Jeżeli obie wartości mają reprezentować wielkości mogące być ujemne, użyj typów ze znakiem:

```c
int temperature = -1;
int threshold = 1;

if (temperature < threshold) {
    puts("temperature jest mniejsze");
}
```

Jeżeli obie wartości są nieujemnymi rozmiarami lub licznikami, dobierz odpowiedni typ bez znaku i pilnuj zakresu.

### 14.4. Pętle z indeksem bez znaku

Częsty błąd:

```c
#include <stddef.h>

void process(size_t count)
{
    for (size_t i = count - 1; i >= 0; --i) {
        /* ... */
    }
}
```

Warunek `i >= 0` jest zawsze prawdziwy dla typu bez znaku. Po zejściu poniżej zera wartość zawija się do dużej wartości.

Poprawna konstrukcja może wyglądać tak:

```c
#include <stddef.h>

void process(size_t count)
{
    while (count > 0U) {
        --count;
        /* przetwarzaj element count */
    }
}
```

Albo, gdy potrzebujesz indeksu ze znakiem, zastosuj odpowiedni typ ze znakiem i sprawdź, czy zakres jest wystarczający.

---

## 15. Przepełnienie typów całkowitych

Przepełnienie nie zachowuje się identycznie dla typów ze znakiem i bez znaku.

### 15.1. Typy bez znaku

Przepełnienie typu bez znaku jest zdefiniowane modulo \(2^N\).

```c
unsigned int value = UINT_MAX;
value++;
```

Wartość zawija się do zera.

### 15.2. Typy ze znakiem

Jeżeli wynik operacji arytmetycznej na typie ze znakiem nie mieści się w zakresie tego typu, zachowanie jest niezdefiniowane.

```c
#include <limits.h>

int main(void)
{
    int value = INT_MAX;

    /* Nie wykonuj: wynik przekracza zakres int. */
    /* value = value + 1; */

    return 0;
}
```

Kompilator może optymalizować kod, zakładając, że niezdefiniowane zachowanie nie występuje. Nie wolno polegać na tym, że przepełnienie signed „na pewno zawinie się do wartości ujemnej”.

### 15.3. Bezpieczne sprawdzanie dodawania

Dla typu bez znaku można sprawdzić, czy dodawanie przekroczy zakres:

```c
#include <stdbool.h>
#include <limits.h>

bool add_uint(unsigned int a, unsigned int b, unsigned int *result)
{
    if (result == 0) {
        return false;
    }

    if (b > UINT_MAX - a) {
        return false;
    }

    *result = a + b;
    return true;
}
```

Dla typów ze znakiem sprawdzanie musi uwzględniać obie granice:

```c
#include <stdbool.h>
#include <limits.h>

bool add_int(int a, int b, int *result)
{
    if (result == 0) {
        return false;
    }

    if (b > 0 && a > INT_MAX - b) {
        return false;
    }

    if (b < 0 && a < INT_MIN - b) {
        return false;
    }

    *result = a + b;
    return true;
}
```

Funkcje nie wykonują ryzykownego dodawania przed sprawdzeniem warunków. To ważne: nie można najpierw obliczyć przepełnionego wyniku, a dopiero potem sprawdzić, czy jest poprawny.

---

## 16. Modyfikatory a operacje bitowe

W embedded typy bez znaku są często używane do masek i pól bitowych.

```c
#include <stdint.h>

#define STATUS_READY  (1U << 0)
#define STATUS_ERROR  (1U << 1)
#define STATUS_BUSY   (1U << 2)

uint32_t status = 0U;

status |= STATUS_READY;
status |= STATUS_BUSY;

if ((status & STATUS_READY) != 0U) {
    /* urządzenie jest gotowe */
}
```

Typ bez znaku jest zwykle lepszym wyborem do operacji bitowych, ponieważ przesunięcia i operacje na wartościach bez znaku mają bardziej przewidywalne reguły.

### 16.1. Pułapka przesunięcia

```c
unsigned int mask = 1U << 31;
```

Ten zapis nie jest przenośny dla każdej implementacji. Jeżeli `unsigned int` ma mniej niż 32 bity, przesunięcie o 31 pozycji może być niepoprawne. Operator przesunięcia wymaga, aby liczba przesunięć była nieujemna i mniejsza od szerokości promowanego lewego operandu.

Dla konkretnej szerokości użyj typu, którego szerokość została potwierdzona, i stałej odpowiedniego typu:

```c
#include <stdint.h>

uint32_t mask = UINT32_C(1) << 31;
```

Ten przykład zakłada, że implementacja udostępnia `uint32_t`.

### 16.2. Makra `UINT32_C` i podobne

`<stdint.h>` udostępnia makra do tworzenia stałych całkowitych odpowiednich dla typów o określonej szerokości, np.:

- `INT8_C(value)`;
- `UINT8_C(value)`;
- `INT16_C(value)`;
- `UINT16_C(value)`;
- `INT32_C(value)`;
- `UINT32_C(value)`;
- `INT64_C(value)`;
- `UINT64_C(value)`.

Dostępne są także warianty dla `INTMAX_C` i `UINTMAX_C`.

Makra pomagają dobrać typ literału do odpowiedniej rodziny typów, ale nie zwalniają z rozumienia promocji całkowitoliczbowych.

---

## 17. Dobór typów w programowaniu embedded

Dobór typu w firmware powinien wynikać z danych, interfejsu sprzętowego i ograniczeń platformy.

### 17.1. Surowa wartość z ADC

Załóżmy, że dokumentacja konkretnego MCU opisuje przetwornik ADC o rozdzielczości 12 bitów. Surowy wynik mieści się w zakresie od 0 do 4095.

```c
#include <stdint.h>

uint16_t adc_raw = 0U;
```

`uint16_t` jest czytelnym wyborem, jeśli implementacja udostępnia typ dokładnie 16-bitowy. Zakres 0–4095 mieści się w nim bez problemu.

Nie oznacza to, że każdy ADC na każdym MCU ma 12 bitów. Rozdzielczość trzeba odczytać z dokumentacji konkretnego urządzenia.

### 17.2. Temperatura z częścią ułamkową

Jeżeli czujnik lub algorytm zwraca temperaturę w setnych częściach stopnia, można przechowywać wartość jako liczbę całkowitą ze znakiem:

```c
#include <stdint.h>

/* 2350 oznacza 23,50 °C; -125 oznacza -1,25 °C. */
int16_t temperature_centi_c = 2350;
```

Takie podejście to przykład arytmetyki stałoprzecinkowej. Nie wymaga użycia `float`, ale wymaga konsekwentnego ustalenia skali.

### 17.3. Licznik zdarzeń

```c
#include <stdint.h>

uint32_t received_packets = 0U;
```

Jeżeli licznik może przekroczyć zakres 16 bitów, typ 32-bitowy może być właściwy. Trzeba jednak określić, czy zawijanie licznika jest akceptowalne.

### 17.4. Rozmiar bufora

Do przechowywania rozmiaru obiektu lub długości tablicy używaj zwykle `size_t`:

```c
#include <stddef.h>

size_t payload_length = 0U;
```

Jeżeli protokół wymaga pola długości o dokładnie 16 bitach, wtedy w strukturze protokołu może być właściwy `uint16_t`. To dwie różne role: rozmiar obiektu w C i długość zakodowana w protokole.

### 17.5. Rejestry sprzętowe

W dokumentacji MCU rejestr może być opisany jako 32-bitowy. Typ używany do jego obsługi powinien odpowiadać wymaganiom kompilatora, architektury i nagłówków producenta.

Przykładowy zapis poglądowy:

```c
#include <stdint.h>

/*
 * To nie jest uniwersalny adres rejestru.
 * Adres i sposób dostępu muszą pochodzić z dokumentacji MCU.
 */
volatile uint32_t * const control_register =
    (volatile uint32_t *)0x40000000U;
```

Tego fragmentu nie należy kopiować do rzeczywistego firmware bez sprawdzenia:

- czy adres jest prawidłowy dla danego MCU;
- czy rejestr ma 32 bity;
- czy wymagane jest wyrównanie;
- czy dostęp powinien być 8-, 16- czy 32-bitowy;
- czy rejestr ma specjalne reguły odczytu i zapisu;
- czy producent udostępnia bezpieczniejszą definicję w CMSIS lub SDK.

`volatile` nie rozwiązuje problemów atomowości, synchronizacji ani wszystkich ograniczeń dostępu do sprzętu.

---

## 18. Typy w strukturach protokołów i pamięci trwałej

Jeżeli zapisujesz dane do pamięci trwałej albo wysyłasz je przez UART, SPI, I²C, USB lub sieć, musisz oddzielić typy C od formatu bajtowego.

Przykładowa struktura:

```c
#include <stdint.h>

typedef struct
{
    uint8_t message_type;
    uint16_t sequence_number;
    uint32_t payload_length;
} MessageHeader;
```

Nie oznacza to automatycznie, że można bezpiecznie wysłać całą strukturę przez UART lub zapisać ją bezpośrednio do pliku.

Powody:

- kompilator może wstawić padding między polami;
- kolejność bajtów zależy od endianowości;
- reprezentacja struktury może zależeć od ABI;
- format protokołu może wymagać konkretnej kolejności bajtów;
- wyrównanie pól może być inne niż kolejność i układ wymagany przez protokół.

### 18.1. Jawne kodowanie bajtów

Przykład kodowania liczby 16-bitowej w kolejności big-endian:

```c
#include <stdint.h>
#include <stddef.h>

void encode_u16_be(uint8_t output[2], uint16_t value)
{
    output[0] = (uint8_t)(value >> 8);
    output[1] = (uint8_t)(value & UINT16_C(0x00FF));
}

uint16_t decode_u16_be(const uint8_t input[2])
{
    return (uint16_t)(
        ((uint16_t)input[0] << 8) |
        (uint16_t)input[1]
    );
}
```

Kod jawnie definiuje kolejność bajtów. Nie zależy od tego, czy CPU jest little-endian, czy big-endian.

W prawdziwym parserze trzeba dodatkowo sprawdzić, czy wejściowy bufor zawiera co najmniej dwa bajty. Tutaj rozmiar tablicy jest częścią interfejsu funkcji, ale w C parametr tablicowy jest w rzeczywistości parametrem wskaźnikowym i funkcja nie zna automatycznie długości bufora.

### 18.2. Nie zapisuj struktury jako formatu protokołu bez projektu

Rzutowanie wskaźnika na strukturę i odczyt danych z bufora może prowadzić do problemów z wyrównaniem, paddingiem, endianowością i regułami aliasingu. W systemach embedded często lepiej jawnie kodować i dekodować pola.

---

## 19. Różnice między platformami i modelami danych

Ten sam kod może zostać skompilowany na różnych platformach, ale typy podstawowe mogą mieć inne rozmiary.

### 19.1. Popularne modele

| Model | `char` | `short` | `int` | `long` | `long long` | wskaźnik |
|---|---:|---:|---:|---:|---:|---:|
| ILP32 | 8 | 16 | 32 | 32 | 64 | 32 |
| LP64 | 8 | 16 | 32 | 64 | 64 | 64 |
| LLP64 | 8 | 16 | 32 | 32 | 64 | 64 |

W tabeli wartości są podane w bitach dla typowych implementacji tych modeli. To popularne konwencje ABI, a nie pełna lista możliwości standardu C.

### 19.2. Przykład praktyczny

```c
#include <stdio.h>

int main(void)
{
    printf("char       : %zu bajtow\n", sizeof(char));
    printf("short      : %zu bajtow\n", sizeof(short));
    printf("int        : %zu bajtow\n", sizeof(int));
    printf("long       : %zu bajtow\n", sizeof(long));
    printf("long long  : %zu bajtow\n", sizeof(long long));
    printf("wskaznik   : %zu bajtow\n", sizeof(void *));

    return 0;
}
```

Uruchom program na komputerze i na docelowym toolchainie MCU. Porównaj wyniki.

Pamiętaj, że `sizeof` zwraca liczbę bajtów C. Aby przeliczyć ją na bity, uwzględnij `CHAR_BIT`.

### 19.3. Co może zmienić wynik?

Na właściwości typów wpływają:

- implementacja kompilatora;
- docelowa architektura;
- ABI i model danych;
- opcje kompilacji;
- standard języka i tryb zgodności;
- biblioteka standardowa oraz nagłówki platformowe.

Nie zmieniają ich dowolnie ustawienia aplikacji. Na przykład zmiana optymalizacji z `-O0` na `-O2` nie powinna zmieniać semantycznego zakresu `int`, ale wybór targetu kompilatora lub ABI może wpływać na jego rozmiar.

---

## 20. Standard C, kompilator, architektura i sprzęt – rozdzielenie odpowiedzialności

W całym kursie będziemy konsekwentnie rozdzielać źródła gwarancji.

### 20.1. C standard

Standard określa między innymi:

- dozwolone kombinacje specyfikatorów typów;
- minimalne zakresy typów całkowitych;
- reguły promocji i konwersji;
- semantykę arytmetyki bez znaku;
- warunki niezdefiniowanego zachowania dla przepełnienia typu ze znakiem;
- opcjonalność części typów z `<stdint.h>`.

### 20.2. Compiler/toolchain

Kompilator i toolchain określają konkretną implementację:

- jakie rozmiary typów są używane dla danego targetu;
- które typy dokładnej szerokości są dostępne;
- jakie ostrzeżenia są emitowane;
- jakie rozszerzenia języka są obsługiwane;
- jakie opcje ABI i targetu są aktywne.

### 20.3. Architecture i ABI

Architektura CPU i ABI wpływają na:

- naturalną szerokość rejestrów;
- konwencję wywołań funkcji;
- wyrównanie danych;
- rozmiar wskaźników;
- efektywność operacji 8-, 16-, 32- i 64-bitowych.

Nie oznacza to, że typ C musi mieć rozmiar rejestru CPU. Kompilator może realizować operacje na typach szerszych lub węższych niż natywna szerokość procesora.

### 20.4. MCU vendor

Producent mikrokontrolera określa w dokumentacji:

- szerokość rejestrów peryferiów;
- zakresy liczników i przetworników;
- wymagane rozmiary dostępów do rejestrów;
- szczególne zasady odczytu i zapisu;
- mapę pamięci.

### 20.5. SDK/HAL/RTOS

Biblioteki i systemy mogą wprowadzać własne typy i konwencje. Przykładowo API może wymagać `uint32_t`, `size_t`, typu uchwytu lub aliasu zdefiniowanego przez producenta.

Nie należy zastępować typu wymaganego przez API innym tylko dlatego, że na jednej platformie mają ten sam rozmiar.

### 20.6. Board

Płytka określa fizyczne połączenia, źródła sygnałów i ograniczenia konkretnego urządzenia. Typ zmiennej nie sprawi, że pin obsłuży większą rozdzielczość ADC, niż zapewnia układ.

---

## 21. Typowe błędy i pułapki

### 21.1. Założenie, że `int` ma zawsze 32 bity

To nie jest gwarancja standardu C. Jeśli potrzebujesz dokładnie 32 bitów, użyj `uint32_t` lub `int32_t`, jeśli są dostępne.

### 21.2. Założenie, że `long` ma zawsze 64 bity

Na wielu platformach 64-bitowych `long` ma 32 bity. Sprawdź model danych i użyj typu o wymaganej szerokości.

### 21.3. Używanie `unsigned` do wartości, które mogą być ujemne

Może to doprowadzić do nieoczekiwanych konwersji i porównań.

### 21.4. Porównywanie signed z unsigned

Przed porównaniem sprawdź typy obu operandów. Konwersja może zamienić wartość ujemną na bardzo dużą wartość bez znaku.

### 21.5. Zakładanie, że przepełnienie signed zawija się

Przepełnienie arytmetyczne typu ze znakiem jest niezdefiniowanym zachowaniem. Nie polegaj na obserwowanym wyniku z jednego kompilatora.

### 21.6. Błędny specyfikator formatu

Używanie `%d` dla `long` lub `%u` dla `size_t` jest błędem. Dobierz format do rzeczywistego typu.

### 21.7. Używanie `sizeof` jako informacji o protokole

`sizeof` opisuje obiekt w implementacji C. Nie definiuje formatu transmisji ani pliku.

### 21.8. Zakładanie, że `uint8_t` zawsze istnieje

Typy dokładnej szerokości są opcjonalne. Jeżeli kod musi działać na nietypowej implementacji, rozważ typy `uint_leastN_t` albo jawne wymagania platformy.

### 21.9. Używanie `long` zamiast typu protokołu

Typ protokołu powinien mieć jawnie zdefiniowaną szerokość i kodowanie. `long` jest zależny od ABI.

### 21.10. Zbyt szeroki typ na małym MCU

Typ 64-bitowy może być poprawny, ale operacje mogą być kosztowne. Zmierz wydajność i sprawdź kod wynikowy, jeśli ma to znaczenie. Nie optymalizuj jednak kosztem błędnego zakresu danych.

### 21.11. Zbyt wąski typ

Jeżeli licznik może osiągnąć 70000, `uint16_t` nie wystarczy. Dobór typu musi wynikać z maksymalnej możliwej wartości, a nie z aktualnych testów.

### 21.12. Przesunięcie o zbyt wiele bitów

Liczba pozycji przesunięcia musi być mniejsza od szerokości promowanego lewego operandu. Zawsze sprawdzaj typ i szerokość przed budowaniem masek.

---

## 22. Dobre praktyki doboru typu

1. Najpierw określ znaczenie danych, a dopiero potem wybierz typ.
2. Ustal minimalną i maksymalną wartość, jaką obiekt może przyjąć.
3. Jeżeli wartość może być ujemna, wybierz typ ze znakiem.
4. Jeżeli format wymaga dokładnej liczby bitów, rozważ typ z `<stdint.h>`.
5. Dla rozmiarów obiektów używaj `size_t`.
6. Dla różnicy wskaźników używaj `ptrdiff_t`.
7. Nie zakładaj, że `long` ma tę samą szerokość na Windowsie i systemach Unix-like.
8. Unikaj niepotrzebnego mieszania signed i unsigned.
9. Sprawdzaj możliwość przepełnienia przed wykonaniem operacji.
10. Do `printf` dobieraj specyfikator zgodny z typem argumentu.
11. Dla pól protokołu koduj bajty jawnie.
12. W przypadku rejestrów MCU stosuj typ i sposób dostępu wymagany przez dokumentację producenta.
13. Kompiluj z ostrzeżeniami i traktuj ostrzeżenia o konwersjach jako sygnał do analizy.
14. Nie zmieniaj typu tylko po to, aby uciszyć ostrzeżenie.
15. Dokumentuj założenia o szerokości i zakresie, jeśli są wymagane przez projekt.

Przydatne opcje GCC i Clang w projektach edukacyjnych:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion program.c -o program
```

Nie każde ostrzeżenie oznacza błąd, ale każde warto zrozumieć. W większych projektach zestaw flag należy dostosować do kompilatora i standardu przyjętego przez zespół.

---

## 23. Kompletny przykład: diagnostyka typów i zakresów

Poniższy program pokazuje rozmiary typów, minimalne i maksymalne wartości oraz właściwości bajtu C.

```c
#include <stdio.h>
#include <limits.h>
#include <stdint.h>

int main(void)
{
    puts("=== Srodowisko ===");
    printf("CHAR_BIT: %d\n", CHAR_BIT);

    puts("\n=== Typy podstawowe ===");
    printf("sizeof(short): %zu\n", sizeof(short));
    printf("sizeof(int): %zu\n", sizeof(int));
    printf("sizeof(long): %zu\n", sizeof(long));
    printf("sizeof(long long): %zu\n", sizeof(long long));

    puts("\n=== Zakresy ===");
    printf("short: %d .. %d\n", SHRT_MIN, SHRT_MAX);
    printf("unsigned short: 0 .. %u\n", (unsigned)USHRT_MAX);

    printf("int: %d .. %d\n", INT_MIN, INT_MAX);
    printf("unsigned int: 0 .. %u\n", UINT_MAX);

    printf("long: %ld .. %ld\n", LONG_MIN, LONG_MAX);
    printf("unsigned long: 0 .. %lu\n", ULONG_MAX);

    printf("long long: %lld .. %lld\n", LLONG_MIN, LLONG_MAX);
    printf("unsigned long long: 0 .. %llu\n", ULLONG_MAX);

#ifdef UINT32_MAX
    puts("\n=== Typy o okreslonej szerokosci ===");
    printf("uint32_t jest dostepny; UINT32_MAX = %u\n",
           (unsigned)UINT32_MAX);
#else
    puts("\nuint32_t nie jest dostepny w tej implementacji.");
#endif

    return 0;
}
```

### 23.1. Co pokazuje program?

- `CHAR_BIT` informuje, ile bitów ma bajt C;
- `sizeof` pokazuje rozmiary obiektów w bajtach C;
- makra z `<limits.h>` pokazują zakresy typów podstawowych;
- `UINT32_MAX` jest sprawdzane warunkowo, ponieważ typy dokładnej szerokości są opcjonalne.

### 23.2. Dlaczego używamy `#ifdef`?

Jeśli implementacja nie udostępnia `uint32_t`, makro `UINT32_MAX` również nie musi być dostępne. Warunkowa kompilacja pozwala przygotować kod, który może działać także na implementacji bez tego typu.

W praktycznym projekcie, który bezwzględnie wymaga 32-bitowego typu bez znaku, brak `uint32_t` może oznaczać, że platforma nie spełnia wymagań projektu. Wtedy lepiej zgłosić ten problem podczas kompilacji niż po cichu użyć innego typu.

---

## 24. Ćwiczenia

Wykonuj ćwiczenia samodzielnie. Najpierw spróbuj przewidzieć wynik, a dopiero później uruchom program.

### Ćwiczenie 1 – rozpoznawanie typów

Określ, jaki typ oznacza każda deklaracja:

```c
unsigned count;
short temperature;
long int file_size;
unsigned long long ticks;
signed char offset;
```

Dla każdej deklaracji zapisz, czy typ jest ze znakiem, czy bez znaku.

### Ćwiczenie 2 – minimalne zakresy

Bez uruchamiania programu odpowiedz:

- jaki minimalny zakres gwarantuje standard dla `short`?
- jaki minimalny zakres gwarantuje standard dla `unsigned int`?
- jaki minimalny zakres gwarantuje standard dla `long`?
- jaki minimalny zakres gwarantuje standard dla `unsigned long long`?

Następnie sprawdź odpowiedzi w tabeli w tej lekcji.

### Ćwiczenie 3 – diagnostyka platformy

Napisz program wypisujący:

- `CHAR_BIT`;
- `sizeof(char)`;
- `sizeof(short)`;
- `sizeof(int)`;
- `sizeof(long)`;
- `sizeof(long long)`;
- `sizeof(void *)`.

Uruchom go na dwóch różnych platformach lub toolchainach i porównaj wyniki.

### Ćwiczenie 4 – sufiksy literałów

Popraw deklaracje tak, aby sufiksy odpowiadały zamierzonym typom:

```c
unsigned int a = 100;
long b = 100;
unsigned long c = 100;
long long d = 100;
unsigned long long e = 100;
```

### Ćwiczenie 5 – wykrywanie błędu signed/unsigned

Przeanalizuj:

```c
int value = -5;
unsigned int limit = 10U;

if (value < limit) {
    puts("mniejsze");
} else {
    puts("nie mniejsze");
}
```

Wyjaśnij, dlaczego wynik może być inny od intuicyjnego. Następnie popraw program, zachowując zamierzony sens porównania.

### Ćwiczenie 6 – bezpieczny licznik

Napisz funkcję zwiększającą licznik `uint16_t` o jeden. Funkcja ma zwracać `false`, jeśli licznik osiągnął już maksymalną wartość, i nie może wtedy zmienić wartości.

Skorzystaj z `UINT16_MAX`, jeśli implementacja udostępnia `uint16_t`.

### Ćwiczenie 7 – konwersja bajtów

Napisz funkcje kodujące i dekodujące `uint32_t` w kolejności big-endian. Użyj tablicy czterech bajtów i jawnych przesunięć bitowych.

### Ćwiczenie 8 – dobór typu do danych

Dobierz typ dla każdej wartości i uzasadnij wybór:

- temperatura od -4000 do 12500 w setnych częściach stopnia;
- surowy wynik 10-bitowego ADC;
- licznik pakietów, który może osiągnąć 10 milionów;
- rozmiar tablicy w bajtach;
- liczba sekund od uruchomienia urządzenia, która może przekroczyć 32-bitowy zakres.

Nie wystarczy podać typu. Napisz, jakie założenia przyjmujesz.

### Ćwiczenie 9 – analiza przepełnienia

Przeanalizuj dwa fragmenty:

```c
unsigned int a = UINT_MAX;
a++;
```

```c
int b = INT_MAX;
/* b++; */
```

Wyjaśnij, dlaczego pierwszy przypadek ma zdefiniowane zachowanie, a drugi nie.

### Ćwiczenie 10 – audyt kodu

Wybierz fragment własnego programu lub przykładowy kod i wyszukaj:

- porównania signed/unsigned;
- konwersje z większego typu do mniejszego;
- dodawanie i mnożenie mogące przekroczyć zakres;
- niezgodne specyfikatory `printf`;
- założenia o rozmiarze `long` lub `int`.

Zapisz każde znalezisko, ryzyko i proponowaną poprawkę.

---

## 25. Mini-projekt – przenośny moduł diagnostyczny typów

Celem mini-projektu jest utworzenie małego modułu, który pozwala sprawdzić właściwości typów na komputerze deweloperskim i na docelowym toolchainie MCU.

### 25.1. Wymagania

Program powinien:

1. wypisać liczbę bitów w bajcie C;
2. wypisać rozmiary podstawowych typów całkowitych;
3. wypisać minimalne i maksymalne wartości typów;
4. sprawdzić dostępność `uint8_t`, `uint16_t`, `uint32_t` i `uint64_t`;
5. wyjaśnić w komentarzu, dlaczego wynik może różnić się między platformami;
6. nie zakładać, że `long` ma 32 lub 64 bity;
7. używać poprawnych specyfikatorów formatu.

### 25.2. Proponowana struktura

```text
type-diagnostics/
├── main.c
└── README.md
```

### 25.3. Rozszerzenie

Dodaj funkcję, która sprawdza, czy wartość typu `uint32_t` może zostać bezpiecznie dodana do drugiej wartości bez przekroczenia zakresu. Następnie dodaj testy dla:

- dodawania z wynikiem mieszczącym się w zakresie;
- dodawania dającego dokładnie `UINT32_MAX`;
- dodawania, które przekroczyłoby zakres;
- dodawania z zerem.

Jeśli `uint32_t` nie jest dostępny, projekt powinien jasno zgłosić, że dana implementacja nie spełnia wymagań tej wersji ćwiczenia.

---

## 26. Pytania kontrolne

1. Do czego służy modyfikator `signed`?
2. Do czego służy modyfikator `unsigned`?
3. Czy `int` i `signed int` oznaczają ten sam typ?
4. Czy `unsigned` bez `int` jest poprawną deklaracją?
5. Czy `short` musi mieć dokładnie 16 bitów?
6. Jaki minimalny zakres gwarantuje standard dla `long`?
7. Czy `long` ma zawsze 64 bity na systemie 64-bitowym?
8. Czym różni się `char` od `signed char`?
9. Czy `char` zawsze jest typem ze znakiem?
10. Co oznacza `CHAR_BIT`?
11. Czy bajt C musi mieć dokładnie 8 bitów?
12. Do czego służy `<limits.h>`?
13. Czym różni się `sizeof(type)` od szerokości wartości typu?
14. Co oznacza typ `uint32_t`?
15. Czy `uint32_t` musi istnieć na każdej implementacji C?
16. Czym różni się `uint_least32_t` od `uint32_t`?
17. Do czego służy `uint_fast16_t`?
18. Czym są `intmax_t` i `uintmax_t`?
19. Do czego służy `size_t`?
20. Do czego służy `ptrdiff_t`?
21. Co oznaczają sufiksy `U`, `L` i `LL`?
22. Na czym polega promocja całkowitoliczbowa?
23. Dlaczego `unsigned char + unsigned char` nie musi być obliczane jako 8-bitowe dodawanie?
24. Co dzieje się przy konwersji wartości ujemnej do typu bez znaku?
25. Dlaczego porównanie `int` z `unsigned int` może dać zaskakujący wynik?
26. Czy przepełnienie typu bez znaku jest niezdefiniowanym zachowaniem?
27. Co dzieje się przy przepełnieniu typu ze znakiem?
28. Dlaczego nie należy wysyłać całej struktury C jako formatu protokołu bez analizy?
29. Dlaczego `uint32_t` może być lepszy od `unsigned long` w formacie protokołu?
30. Dlaczego `volatile` nie rozwiązuje wszystkich problemów związanych z rejestrami sprzętowymi?

---

## 27. Odpowiedzi do pytań kontrolnych

1. `signed` wskazuje typ całkowity ze znakiem, który może reprezentować wartości ujemne.
2. `unsigned` wskazuje typ całkowity bez znaku, którego zakres zaczyna się od zera.
3. Tak. `int` jest typem ze znakiem.
4. Tak. `unsigned` oznacza `unsigned int`.
5. Nie. Standard gwarantuje minimalny zakres, a nie dokładnie 16 bitów.
6. Co najmniej od -2147483647 do 2147483647.
7. Nie. Na przykład w modelu LLP64 `long` ma 32 bity, a wskaźniki 64 bity.
8. `signed char` zawsze jest typem ze znakiem, a `char` jest odrębnym typem o implementacyjnie określonej signedness.
9. Nie.
10. Liczbę bitów w bajcie C.
11. Nie. Standard dopuszcza bajty o większej liczbie bitów.
12. Do udostępniania makr opisujących zakresy typów całkowitych i właściwości bajtu.
13. `sizeof` podaje liczbę bajtów C zajmowanych przez obiekt lub typ, a szerokość wartości dotyczy bitów używanych do reprezentowania wartości.
14. Jest to typ całkowity bez znaku o dokładnie 32 bitach i bez bitów dopełniających.
15. Nie. Typy dokładnej szerokości są opcjonalne.
16. `uint_least32_t` ma co najmniej 32 bity, natomiast `uint32_t` ma dokładnie 32 bity.
17. Do reprezentowania wartości z co najmniej 16 bitami w wariancie wybranym przez implementację jako szybki.
18. Są to typy o maksymalnej szerokości obejmujące zakresy odpowiednich typów całkowitych implementacji.
19. Do reprezentowania rozmiarów obiektów w bajtach C.
20. Do reprezentowania różnicy między odpowiednimi wskaźnikami.
21. Określają wariant typu literału: bez znaku, `long` lub `long long`.
22. To automatyczne przekształcenie małych typów całkowitych do `int` lub `unsigned int` przed wykonaniem wielu operacji.
23. Ponieważ oba operandy mogą zostać najpierw promowane do `int`.
24. Wartość zostaje przekształcona modulo zakres typu bez znaku.
25. Ponieważ reguły konwersji arytmetycznych mogą przekształcić wartość ujemną do typu bez znaku.
26. Nie. Arytmetyka bez znaku jest określona modulo \(2^N\).
27. Jeśli wynik nie mieści się w zakresie typu ze znakiem, występuje niezdefiniowane zachowanie.
28. Z powodu paddingu, endianowości, wyrównania i zależności od ABI.
29. Ponieważ `uint32_t` wyraża wymaganie dokładnej szerokości, o ile typ jest dostępny.
30. `volatile` nie zapewnia automatycznie atomowości, synchronizacji ani zgodności z wymaganiami konkretnego rejestru.

---

## 28. Najważniejsze wnioski

- `signed` i `unsigned` określają, czy typ całkowity reprezentuje wartości ujemne.
- `short`, `long` i `long long` wybierają warianty typów całkowitych o określonych minimalnych zakresach i rangach.
- `short` nie oznacza automatycznie 16 bitów, a `long` nie oznacza automatycznie 64 bitów.
- Standard C gwarantuje minimalne zakresy, ale nie jeden identyczny układ typów na wszystkich platformach.
- `CHAR_BIT` określa liczbę bitów w bajcie C.
- `<limits.h>` pozwala sprawdzić rzeczywiste zakresy typów podstawowych.
- `<stdint.h>` udostępnia typy dokładnej, co najmniej określonej, szybkiej i maksymalnej szerokości.
- Typy dokładnej szerokości, takie jak `uint32_t`, są opcjonalne.
- Promocje całkowitoliczbowe sprawiają, że małe typy często są przekształcane do `int` przed obliczeniami.
- Mieszanie signed i unsigned może prowadzić do zaskakujących porównań i konwersji.
- Przepełnienie unsigned jest zdefiniowane modulo, a przepełnienie signed jest niezdefiniowanym zachowaniem.
- Typy protokołów i rejestrów należy dobierać zgodnie z ich rzeczywistą specyfikacją.
- `sizeof` nie definiuje formatu transmisji ani zapisu danych.
- W firmware należy uwzględniać standard C, toolchain, ABI, architekturę, MCU, SDK i płytkę.

---

## 29. Lista kontrolna przed przejściem dalej

Powinieneś umieć:

- [ ] wyjaśnić różnicę między `signed` i `unsigned`;
- [ ] poprawnie deklarować warianty `short`, `int`, `long` i `long long`;
- [ ] podać minimalne zakresy gwarantowane przez standard;
- [ ] sprawdzić zakresy za pomocą `<limits.h>`;
- [ ] wyjaśnić rolę `CHAR_BIT`;
- [ ] odróżnić `uint32_t` od `uint_least32_t` i `uint_fast32_t`;
- [ ] dobrać typ do zakresu danych;
- [ ] rozpoznać promocję całkowitoliczbową;
- [ ] wyjaśnić ryzyko mieszania signed i unsigned;
- [ ] rozpoznać przepełnienie signed i unsigned;
- [ ] używać poprawnych specyfikatorów `printf`;
- [ ] wyjaśnić, dlaczego struktura C nie jest automatycznie formatem protokołu;
- [ ] wskazać, które właściwości typu wynikają ze standardu, a które z platformy.

Jeżeli któryś punkt nadal sprawia trudność, wróć do odpowiedniej sekcji i napisz mały program testowy. W C warto weryfikować założenia kompilatorem, ale równie ważne jest rozumienie, dlaczego wynik jest taki, a nie inny.

---

## Co dalej?

W kolejnej lekcji przejdziemy do **2.3. Stałe, literały i zapis wartości**. Poznasz dokładniej stałe całkowite i zmiennoprzecinkowe, znaki, sekwencje escape, sufiksy, makra stałych oraz zasady zapisu wartości w kodzie C.


# 2.3. Typy o jawnej szerokości

## Cel lekcji

Po ukończeniu tej lekcji powinieneś umieć:

- wyjaśnić, dlaczego podstawowe typy całkowite C nie gwarantują jednej szerokości na każdej platformie;
- korzystać z nagłówka `<stdint.h>`;
- rozróżniać typy dokładnej szerokości, typy co najmniej określonej szerokości i typy najszybsze;
- poprawnie stosować `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t` i `uint64_t`;
- rozumieć, dlaczego typy dokładnej szerokości są opcjonalne;
- korzystać z `intptr_t`, `uintptr_t`, `intmax_t` i `uintmax_t`;
- dobrać typ do danych, protokołu, rejestru sprzętowego i ograniczeń MCU;
- odróżniać szerokość typu od rozmiaru obiektu, zakresu wartości i kolejności bajtów;
- unikać błędów związanych z promocjami całkowitoliczbowymi, konwersjami i przesunięciami bitowymi;
- rozumieć, dlaczego typ o jawnej szerokości nie rozwiązuje automatycznie problemów endianowości, wyrównania, atomowości ani dostępu do sprzętu;
- określać, które wymagania pochodzą ze standardu C, a które z ABI, kompilatora, MCU, SDK i dokumentacji płytki.

W poprzedniej lekcji poznaliśmy modyfikatory `signed`, `unsigned`, `short` i `long`. Dowiedzieliśmy się również, że nazwy `int` i `long` nie oznaczają wszędzie tej samej liczby bitów. W tej lekcji przejdziemy do typów, których nazwy wyrażają wymagania dotyczące szerokości.

W kodzie systemowym i embedded bardzo często nie wystarczy powiedzieć „potrzebuję liczby całkowitej”. Trzeba określić, czy pole ma mieć dokładnie 8, 16, 32 czy 64 bity. Ma to znaczenie przy komunikacji, zapisie danych, obsłudze rejestrów, obliczeniach na bitach i współpracy różnych urządzeń.

---

## 1. Dlaczego potrzebujemy typów o jawnej szerokości?

Rozważmy deklarację:

```c
unsigned int packet_length;
```

Wiemy, że `packet_length` jest liczbą całkowitą bez znaku. Nie wiemy jednak, czy `unsigned int` ma 16, 32 czy więcej bitów na konkretnej implementacji.

Podobny problem dotyczy `long`:

```c
unsigned long timestamp;
```

Na jednej platformie `unsigned long` może mieć 32 bity, a na innej 64 bity. Sama nazwa typu nie definiuje więc przenośnego formatu danych o określonej liczbie bitów.

Wyobraź sobie, że tworzysz protokół komunikacyjny. Dokumentacja protokołu mówi:

> Pole `sequence_number` ma dokładnie 16 bitów i jest zapisane jako liczba bez znaku.

Deklaracja `unsigned int` nie wyraża tego wymagania wystarczająco precyzyjnie. Potrzebujesz typu, którego nazwa i gwarancje odpowiadają formatowi protokołu.

Do tego służą typy z `<stdint.h>`.

```c
#include <stdint.h>

uint16_t sequence_number;
```

Nazwa `uint16_t` oznacza typ całkowity bez znaku o dokładnie 16 bitach, jeśli implementacja udostępnia taki typ.

### 1.1. Cztery właściwości, których nie należy mylić

Przy pracy z typami o jawnej szerokości rozróżniaj:

1. **Szerokość typu** – liczba bitów określona przez nazwę rodziny typu.
2. **Zakres wartości** – wartości, które można reprezentować.
3. **Rozmiar obiektu** – wynik operatora `sizeof`, wyrażony w bajtach C.
4. **Kodowanie danych** – sposób rozmieszczenia bajtów w pamięci, pliku lub transmisji.

Przykładowo `uint32_t` ma dokładnie 32 bity, jeżeli jest dostępny. Nie oznacza to jednak, że cztery bajty można bezwarunkowo wysłać wprost przez interfejs i otrzymać identyczny format na każdym urządzeniu. Nadal trzeba ustalić kolejność bajtów i sposób kodowania.

### 1.2. Typ nie jest protokołem

Typ C opisuje obiekt w programie. Protokół opisuje sekwencję bitów lub bajtów przesyłanych między systemami.

Typ `uint16_t` jest dobrym sposobem reprezentowania wartości 16-bitowej w programie, ale nie określa sam z siebie:

- czy najpierw przesyłany jest starszy, czy młodszy bajt;
- czy wartość jest kodowana w big-endian, czy little-endian;
- czy pole występuje w konkretnym miejscu ramki;
- czy przed odczytem trzeba zweryfikować długość bufora;
- czy wartość jest zwykłą liczbą, maską bitową czy zestawem flag.

Te elementy musi określać format danych.

---

## 2. Nagłówek `<stdint.h>`

Typy o jawnej szerokości są deklarowane w standardowym nagłówku:

```c
#include <stdint.h>
```

Nagłówek ten udostępnia kilka rodzin typów całkowitych:

- typy dokładnej szerokości;
- typy o co najmniej określonej szerokości;
- typy najszybsze;
- typy całkowite o maksymalnej szerokości;
- typy całkowite przeznaczone do przechowywania konwersji wskaźników, jeśli implementacja je obsługuje;
- makra do tworzenia stałych o odpowiednich typach;
- makra opisujące maksymalne wartości dostępnych typów.

Przykład:

```c
#include <stdint.h>

int8_t signed_value = -10;
uint8_t byte_value = 250U;

int16_t temperature_delta = -120;
uint16_t adc_result = 4095U;

int32_t position = -100000;
uint32_t packet_count = 100000U;

int64_t timestamp = 1234567890123LL;
uint64_t total_ticks = 9000000000000ULL;
```

Kod jasno pokazuje, jak szerokich typów oczekuje program.

### 2.1. Czy `<stdint.h>` jest częścią standardowej biblioteki?

Tak. `<stdint.h>` jest standardowym nagłówkiem języka C od C99. Współczesne kompilatory C zazwyczaj udostępniają go zarówno dla komputerów, jak i popularnych architektur mikrokontrolerów.

Nie oznacza to jednak, że każda nazwa typu musi być zdefiniowana. Część typów jest opcjonalna, ponieważ nie każda architektura musi mieć odpowiedni typ całkowity.

### 2.2. Nie twórz własnych odpowiedników bez potrzeby

W starszych projektach można spotkać własne aliasy:

```c
typedef unsigned char u8;
typedef unsigned short u16;
typedef unsigned int u32;
```

Takie deklaracje nie gwarantują, że `u32` ma dokładnie 32 bity. Ich znaczenie zależy od rozmiarów typów podstawowych na danej platformie.

Jeżeli standardowy typ jest dostępny, preferuj:

```c
#include <stdint.h>

uint8_t value8;
uint16_t value16;
uint32_t value32;
```

Własne aliasy mogą być uzasadnione, gdy wymagają tego konwencje projektu lub API, ale ich definicje powinny opierać się na zweryfikowanych typach i jawnych wymaganiach platformy.

---

## 3. Typy dokładnej szerokości

Typy dokładnej szerokości mają nazwy postaci:

```text
intN_t
uintN_t
```

`N` oznacza liczbę bitów. Przykładowo `uint16_t` to typ całkowity bez znaku o dokładnie 16 bitach.

### 3.1. Dostępne standardowe nazwy

| Typ ze znakiem | Typ bez znaku | Szerokość |
|---|---|---:|
| `int8_t` | `uint8_t` | 8 bitów |
| `int16_t` | `uint16_t` | 16 bitów |
| `int32_t` | `uint32_t` | 32 bity |
| `int64_t` | `uint64_t` | 64 bity |

Ważne: nazwy te są opcjonalne. Implementacja definiuje dany typ, jeśli ma typ całkowity o wymaganej szerokości i bez bitów dopełniających.

Nie zakładaj, że każdy możliwy kompilator C na każdej architekturze musi udostępnić wszystkie osiem nazw.

### 3.2. `int8_t` i `uint8_t`

`int8_t` jest typem całkowitym ze znakiem o dokładnie 8 bitach. Jego zakres wynosi:

\[
-128 \ldots 127
\]

`uint8_t` jest typem całkowitym bez znaku o dokładnie 8 bitach. Jego zakres wynosi:

\[
0 \ldots 255
\]

Przykład:

```c
#include <stdint.h>

int8_t temperature_delta = -12;
uint8_t status_byte = 0xA5U;
```

Typ `uint8_t` jest często używany do reprezentowania bajtu protokołu, pola danych, surowej wartości czujnika lub elementu bufora.

**Uwaga dotycząca bajtu:** `uint8_t` oznacza dokładnie 8 bitów. Bajt C ma natomiast `CHAR_BIT` bitów. Na typowych platformach `CHAR_BIT` wynosi 8, ale standard nie wymaga tego dla każdej implementacji. Jeżeli istnieje `uint8_t`, implementacja ma odpowiedni typ 8-bitowy, ale nie należy z tego robić ogólnego założenia o wszystkich możliwych platformach i wszystkich typach obiektów.

### 3.3. `int16_t` i `uint16_t`

`int16_t` ma zakres:

\[
-32768 \ldots 32767
\]

`uint16_t` ma zakres:

\[
0 \ldots 65535
\]

Przykład:

```c
#include <stdint.h>

int16_t temperature_centi_c = -125;
uint16_t adc_sample = 4095U;
```

Typy 16-bitowe często pojawiają się w:

- danych z czujników;
- wartościach ADC;
- licznikach timerów;
- polach protokołów;
- tablicach próbek;
- formatach plików i pamięci trwałej.

To, że dany peryferyjny ADC ma 12 bitów, nie oznacza, że w C musi być przechowywany w typie 12-bitowym. Typ `uint16_t` jest naturalnym kontenerem dla wartości z zakresu 0–4095, jeśli jest dostępny.

### 3.4. `int32_t` i `uint32_t`

`int32_t` ma zakres:

\[
-2147483648 \ldots 2147483647
\]

`uint32_t` ma zakres:

\[
0 \ldots 4294967295
\]

Przykład:

```c
#include <stdint.h>

int32_t position_error = -250000;
uint32_t elapsed_ms = 120000U;
```

Typy 32-bitowe są często stosowane w:

- licznikach;
- znacznikach czasu;
- identyfikatorach;
- polach nagłówków protokołów;
- maskach bitowych;
- rejestrach 32-bitowych;
- obliczeniach, których zakres przekracza możliwości 16-bitowego typu.

Nie należy zakładać, że `uint32_t` jest zawsze aliasem `unsigned int`. Na danej implementacji może być zdefiniowany jako inny typ podstawowy o odpowiednich właściwościach.

### 3.5. `int64_t` i `uint64_t`

`int64_t` ma zakres:

\[
-9223372036854775808 \ldots 9223372036854775807
\]

`uint64_t` ma zakres:

\[
0 \ldots 18446744073709551615
\]

Przykład:

```c
#include <stdint.h>

int64_t time_offset = -5000000000LL;
uint64_t total_bytes = 1000000000000ULL;
```

Typy 64-bitowe są przydatne dla:

- dużych liczników;
- czasu o dużym zakresie;
- liczników energii lub impulsów;
- dużych identyfikatorów;
- obliczeń wymagających szerokiego zakresu;
- formatów danych, które jawnie definiują pola 64-bitowe.

Na małym MCU operacje 64-bitowe mogą być wolniejsze niż 8-, 16- lub 32-bitowe. Procesor może nie mieć natywnego 64-bitowego toru arytmetycznego, więc kompilator może realizować takie działania za pomocą kilku instrukcji lub funkcji pomocniczych.

Nie jest to powód, aby unikać `int64_t` zawsze i wszędzie. Jeśli zakres danych tego wymaga, poprawność ma pierwszeństwo przed nieuzasadnioną optymalizacją.

---

## 4. Typy dokładnej szerokości są opcjonalne

To jedna z najważniejszych zasad tej lekcji.

Standard C nie wymaga, aby każda implementacja miała wszystkie typy `intN_t` i `uintN_t`. Typ dokładnej szerokości może zostać udostępniony, jeśli implementacja ma odpowiedni typ całkowity o dokładnie wymaganej szerokości i bez bitów dopełniających.

Dlaczego taki warunek istnieje?

C może działać na bardzo różnych architekturach. Nie każda architektura musi mieć naturalny typ 8-, 16-, 32- lub 64-bitowy o właściwościach wymaganych dla danego typu dokładnej szerokości.

### 4.1. Co zrobić, gdy `uint32_t` nie istnieje?

Najpierw odpowiedz na pytanie, czego naprawdę potrzebuje program.

Jeśli wymagana jest **dokładnie 32-bitowa wartość**, brak `uint32_t` oznacza, że implementacja nie oferuje standardowego typu spełniającego to wymaganie. Projekt może wtedy:

- wymagać innej platformy;
- użyć rozszerzenia kompilatora, jeśli jest to świadoma decyzja;
- zastosować własną reprezentację z tablicy bajtów;
- zmienić format danych, jeśli specyfikacja na to pozwala.

Jeśli wystarczy **co najmniej 32 bitów**, można rozważyć `uint_least32_t`.

Nie zastępuj automatycznie `uint32_t` przez `unsigned long`. Taka zamiana może zmienić szerokość i format danych.

### 4.2. Warunkowa kompilacja

Makra takie jak `UINT32_MAX` są dostępne wtedy, gdy odpowiedni typ jest zdefiniowany.

```c
#include <stdint.h>

#ifdef UINT32_MAX

typedef uint32_t protocol_word_t;

#else

#error "Ta implementacja nie udostepnia uint32_t"

#endif
```

Ten kod wyraża wymaganie projektu: bez `uint32_t` kompilacja ma się zakończyć błędem.

To często lepsze niż ciche użycie typu o innej szerokości.

### 4.3. Testowanie dostępności typów

Możesz przygotować mały program diagnostyczny:

```c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
#ifdef UINT8_MAX
    puts("uint8_t: dostepny");
#else
    puts("uint8_t: niedostepny");
#endif

#ifdef UINT16_MAX
    puts("uint16_t: dostepny");
#else
    puts("uint16_t: niedostepny");
#endif

#ifdef UINT32_MAX
    puts("uint32_t: dostepny");
#else
    puts("uint32_t: niedostepny");
#endif

#ifdef UINT64_MAX
    puts("uint64_t: dostepny");
#else
    puts("uint64_t: niedostepny");
#endif

    return 0;
}
```

Nie sprawdzamy nazw typedef bezpośrednio za pomocą `#ifdef`, ponieważ nazwy typów nie są makrami preprocesora. Sprawdzamy odpowiednie makra limitów, które są definiowane razem z dostępnymi typami.

---

## 5. Typy `least` – co najmniej określona szerokość

Czasami nie potrzebujesz dokładnie 16 bitów. Potrzebujesz typu, który na pewno pomieści zakres wymagany dla co najmniej 16 bitów.

Do tego służą typy z rodziny `least`.

Przykłady:

```c
#include <stdint.h>

int_least8_t signed_value;
uint_least8_t unsigned_value;

int_least16_t sensor_value;
uint_least16_t sample_count;

int_least32_t position;
uint_least32_t packet_count;

int_least64_t timestamp;
uint_least64_t total_ticks;
```

### 5.1. Co oznacza `least`?

`uint_least16_t` oznacza typ bez znaku o szerokości co najmniej 16 bitów. Implementacja może wybrać typ szerszy, jeśli nie ma odpowiedniego typu dokładnie 16-bitowego.

W przeciwieństwie do `uint16_t`, typ `uint_least16_t` nie obiecuje dokładnie 16 bitów.

### 5.2. Kiedy stosować `least`?

Używaj typów `least`, gdy:

- potrzebujesz gwarantowanego minimalnego zakresu;
- dokładna szerokość nie jest częścią formatu danych;
- chcesz zwiększyć przenośność na nietypowe implementacje;
- nie możesz polegać na dostępności typu dokładnej szerokości.

Przykład:

```c
#include <stdint.h>

uint_least16_t retry_count = 0U;
```

Jeżeli licznik ma tylko przechowywać wartości od 0 do co najmniej 65535, a jego fizyczny rozmiar nie jest częścią interfejsu, `uint_least16_t` może być właściwym wyborem.

### 5.3. `least` nie oznacza „najmniej pamięci w każdej sytuacji”

Nazwa wskazuje rodzinę typów o co najmniej wymaganej szerokości. Nie jest to gwarancja, że wybrany typ będzie zawsze zajmował najmniej bajtów w każdym kontekście ani że będzie najszybszy.

Sprawdź rzeczywisty typ i jego właściwości na docelowej implementacji.

---

## 6. Typy `fast` – warianty wybierane z myślą o szybkości

Rodzina `fast` obejmuje typy takie jak:

```c
#include <stdint.h>

int_fast8_t signed_fast;
uint_fast8_t unsigned_fast;

int_fast16_t fast_counter;
uint_fast16_t fast_sample;

int_fast32_t fast_position;
uint_fast32_t fast_ticks;

int_fast64_t fast_total;
uint_fast64_t fast_total_unsigned;
```

### 6.1. Co oznacza `fast`?

Typ `uint_fast16_t` ma co najmniej 16 bitów, a jego rzeczywista definicja jest wybierana przez implementację jako wariant szybki dla typowych operacji.

Na 32-bitowym MCU implementacja może wybrać typ 32-bitowy dla `uint_fast16_t`, ponieważ operacje na 32-bitowych rejestrach mogą być bardziej naturalne lub efektywne niż operacje na 16 bitach.

To nie jest jednak gwarancja, że ten typ będzie najszybszy w każdym wyrażeniu, na każdym procesorze i przy każdej optymalizacji.

### 6.2. Przykład

```c
#include <stdint.h>

uint_fast16_t loop_counter = 0U;
```

Jeżeli `loop_counter` jest używany intensywnie w obliczeniach, a jego zakres wymaga co najmniej 16 bitów, typ `uint_fast16_t` pozostawia implementacji wybór odpowiedniego wariantu.

Jeśli jednak obiekt jest elementem struktury przesyłanej przez sieć albo ma dokładnie zajmować dwa bajty, `uint_fast16_t` nie jest odpowiednim typem formatu.

### 6.3. Czy `fast` zawsze jest lepszy?

Nie.

Większy typ może:

- zwiększyć rozmiar struktury;
- zwiększyć zużycie pamięci w tablicy;
- zwiększyć ilość danych kopiowanych;
- zmienić format interfejsu;
- nie przynieść korzyści na danej architekturze.

Wybór `fast` powinien wynikać z pomiarów i charakteru operacji, a nie z samej nazwy.

### 6.4. Porównanie `exact`, `least` i `fast`

| Rodzina | Przykład | Główna właściwość |
|---|---|---|
| Dokładna | `uint16_t` | dokładnie 16 bitów |
| Co najmniej określona | `uint_least16_t` | co najmniej 16 bitów |
| Szybka | `uint_fast16_t` | co najmniej 16 bitów, wariant wybrany jako szybki |

Dobór:

- format protokołu: zwykle typ dokładnej szerokości;
- ogólny licznik o wymaganym zakresie: często `least`;
- intensywne obliczenia, gdy szerokość jest minimalnym wymaganiem, a nie formatem: można rozważyć `fast`.

---

## 7. Typy `intptr_t` i `uintptr_t`

Nagłówek `<stdint.h>` może udostępniać:

- `intptr_t` – typ całkowity ze znakiem;
- `uintptr_t` – typ całkowity bez znaku.

Są to typy przeznaczone do przechowywania konwersji wskaźników do typów całkowitych i z powrotem, zgodnie z gwarancjami standardu dla implementacji, która je udostępnia.

Są opcjonalne.

### 7.1. Dlaczego istnieją?

W niektórych zastosowaniach potrzebna jest reprezentacja wskaźnika w typie całkowitym, na przykład:

- diagnostyka adresów;
- interfejsy systemowe;
- niskopoziomowe mechanizmy platformowe;
- kod, który musi przechować wartość wskaźnika w obiekcie całkowitym.

Przykład poglądowy:

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    int value = 123;
    int *pointer = &value;

    uintptr_t address_value = (uintptr_t)pointer;

    printf("Adres jako liczba: %ju\n", (uintmax_t)address_value);

    return 0;
}
```

Ten kod ma sens tylko na implementacji, która udostępnia `uintptr_t`. Specyfikator `%ju` jest przeznaczony dla `uintmax_t`; dlatego przykład jawnie konwertuje wartość do tego typu.

### 7.2. Czy `uintptr_t` jest po prostu typem adresu?

Nie należy tak upraszczać jego znaczenia.

`uintptr_t` jest typem całkowitym, który – jeśli jest dostępny – spełnia wymagania związane z konwersją wskaźników. Nie jest uniwersalnym typem do dowolnej arytmetyki adresów.

Nie oznacza to, że:

- można bez ograniczeń dodawać dowolne liczby do adresu;
- każda wartość całkowita jest prawidłowym adresem;
- konwersja dowolnej liczby na wskaźnik daje poprawny obiekt;
- wskaźniki na każdej architekturze są zwykłymi liczbami całkowitymi.

### 7.3. Nie zastępuj wskaźników przez liczby

Jeśli możesz przechowywać wskaźnik w typie wskaźnikowym, rób to:

```c
int value = 123;
int *pointer = &value;
```

Nie ma potrzeby konwertowania wskaźnika na `uintptr_t` tylko po to, aby przechować go w zmiennej.

Typy `intptr_t` i `uintptr_t` są przeznaczone do określonych niskopoziomowych zastosowań, a nie do zastępowania zwykłych wskaźników.

### 7.4. `uintptr_t` a rejestry adresowe

W embedded można spotkać kod, który manipuluje adresami rejestrów. Nie oznacza to, że `uintptr_t` automatycznie rozwiązuje wszystkie problemy.

Adres rejestru musi pochodzić z dokumentacji MCU lub plików nagłówkowych producenta. Trzeba też znać:

- wymagany rozmiar dostępu;
- wyrównanie;
- semantykę rejestru;
- dostępność danego obszaru w mapie pamięci;
- reguły kompilatora i architektury.

Konwersja liczby na wskaźnik może być zależna od implementacji. Samo użycie `uintptr_t` nie czyni dowolnego adresu bezpiecznym.

---

## 8. Typy `intmax_t` i `uintmax_t`

`<stdint.h>` udostępnia również:

- `intmax_t`;
- `uintmax_t`.

Są to typy całkowite o maksymalnej szerokości odpowiednio ze znakiem i bez znaku. Ich zakres obejmuje wartości obsługiwanych typów całkowitych odpowiedniej kategorii w danej implementacji.

### 8.1. Przykład

```c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    intmax_t signed_value = INTMAX_MAX;
    uintmax_t unsigned_value = UINTMAX_MAX;

    printf("intmax_t: %jd\n", signed_value);
    printf("uintmax_t: %ju\n", unsigned_value);

    return 0;
}
```

Do wypisywania:

- `intmax_t` używa się `%jd`;
- `uintmax_t` używa się `%ju`.

Makra `INTMAX_MAX`, `INTMAX_MIN` i `UINTMAX_MAX` opisują granice tych typów.

### 8.2. Kiedy używać `intmax_t`?

Może być przydatny w:

- ogólnych narzędziach konwersji;
- parserach liczb;
- diagnostyce;
- funkcjach, które muszą obsłużyć zakres różnych typów całkowitych;
- kodzie bibliotecznym niezależnym od konkretnej szerokości `long`.

Nie jest to jednak domyślny typ dla każdej zmiennej.

W małym firmware przechowywanie wszystkich liczników jako `uintmax_t` może być niepotrzebne i kosztowne. Wybieraj typ odpowiadający rzeczywistemu zakresowi i wymaganiom interfejsu.

---

## 9. Makra limitów i stałych z `<stdint.h>`

Nagłówek `<stdint.h>` udostępnia makra opisujące zakresy typów oraz tworzące stałe o odpowiednich właściwościach typowych.

### 9.1. Makra maksymalnych wartości

Przykłady:

| Typ | Makro maksymalnej wartości |
|---|---|
| `int8_t` | `INT8_MAX` |
| `uint8_t` | `UINT8_MAX` |
| `int16_t` | `INT16_MAX` |
| `uint16_t` | `UINT16_MAX` |
| `int32_t` | `INT32_MAX` |
| `uint32_t` | `UINT32_MAX` |
| `int64_t` | `INT64_MAX` |
| `uint64_t` | `UINT64_MAX` |
| `intmax_t` | `INTMAX_MAX` |
| `uintmax_t` | `UINTMAX_MAX` |

Dla typów ze znakiem dostępne są również makra minimalnych wartości, np. `INT16_MIN`.

Dla rodzin `least` i `fast` dostępne są odpowiednie makra limitów, jeśli typy są zdefiniowane.

### 9.2. Makra stałych

W nagłówku znajdują się także makra do tworzenia stałych o odpowiednim typie:

```c
#include <stdint.h>

uint32_t mask = UINT32_C(0x80000000);
int64_t offset = INT64_C(-5000000000);
uint64_t capacity = UINT64_C(10000000000);
```

Ważne makra to między innymi:

- `INT8_C(value)`, `UINT8_C(value)`;
- `INT16_C(value)`, `UINT16_C(value)`;
- `INT32_C(value)`, `UINT32_C(value)`;
- `INT64_C(value)`, `UINT64_C(value)`;
- `INTMAX_C(value)`, `UINTMAX_C(value)`.

Makra te pomagają tworzyć literały odpowiednie dla typów o danej szerokości lub maksymalnej szerokości.

Nie oznacza to, że typ wyrażenia po wszystkich promocjach musi pozostać identyczny z nazwą typu docelowego. Nadal obowiązują reguły promocji i konwersji języka C.

---

## 10. Formatowanie typów z `<inttypes.h>`

W przypadku `printf` i `scanf` typy o jawnej szerokości wymagają szczególnej uwagi.

Nie zakładaj, że `uint32_t` jest zawsze `unsigned int`. Może być aliasem innego typu podstawowego. W związku z tym nie zawsze można bezpiecznie użyć `%u`.

Do formatowania typów z `<stdint.h>` służy nagłówek:

```c
#include <inttypes.h>
```

### 10.1. Makra formatów

Przykład:

```c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    int32_t signed_value = -123456;
    uint32_t unsigned_value = 4000000000U;

    printf("signed: %" PRId32 "\n", signed_value);
    printf("unsigned: %" PRIu32 "\n", unsigned_value);

    return 0;
}
```

Makra `PRI...` wstawiają odpowiedni fragment specyfikatora formatu.

### 10.2. Najczęściej używane rodziny

| Rodzina makr | Znaczenie |
|---|---|
| `PRIdN` | dziesiętne ze znakiem |
| `PRIiN` | dziesiętne ze znakiem, alternatywna konwersja |
| `PRIoN` | ósemkowe bez znaku |
| `PRIuN` | dziesiętne bez znaku |
| `PRIxN` | szesnastkowe małymi literami |
| `PRIXN` | szesnastkowe wielkimi literami |

Analogiczne makra istnieją dla rodzin `SCN...`, używanych przy skanowaniu danych funkcjami z rodziny `scanf`.

Przykładowo:

```c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    uint16_t value;

    printf("Podaj liczbe: ");

    if (scanf("%" SCNu16, &value) != 1) {
        puts("Niepoprawne dane.");
        return 1;
    }

    printf("Odczytano: %" PRIu16 "\n", value);

    return 0;
}
```

### 10.3. Dlaczego nie wystarczy `%u`?

Ponieważ standard nie wymaga, aby `uint32_t` był dokładnie typem `unsigned int`. Makro `PRIu32` zapewnia specyfikator zgodny z typem zdefiniowanym przez implementację.

W kodzie przenośnym używaj makr z `<inttypes.h>`.

### 10.4. Uwaga na promocje małych typów

Typy takie jak `uint8_t` mogą zostać promowane do `int` podczas przekazywania do funkcji wariadycznej. Makra `PRI...` są przeznaczone do poprawnego formatowania odpowiednich typów z `<stdint.h>`, z uwzględnieniem reguł implementacji.

Nie twórz własnych specyfikatorów przez zgadywanie, jaki typ podstawowy kryje się za typedefem.

---

## 11. Typy o jawnej szerokości a promocje całkowitoliczbowe

Typ o jawnej szerokości nie wyłącza reguł promocji całkowitoliczbowych.

Przykład:

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint8_t a = 200U;
    uint8_t b = 100U;

    int result = a + b;

    printf("%d\n", result);

    return 0;
}
```

Na implementacji z dostępnym `uint8_t` wartości `a` i `b` są promowane przed dodawaniem. Typowym wynikiem jest 300.

Jeżeli wynik przypiszesz z powrotem do `uint8_t`, zostanie wykonana konwersja do typu bez znaku:

```c
uint8_t result8 = (uint8_t)(a + b);
```

Dla 8-bitowego typu bez znaku wynik wyniesie 44.

### 11.1. Nie zakładaj szerokości obliczenia

```c
uint16_t a = 60000U;
uint16_t b = 10000U;

uint16_t result = (uint16_t)(a + b);
```

Wartości `a` i `b` mogą zostać promowane do `int` lub `unsigned int`, zależnie od możliwości reprezentacji i reguł promocji. Dopiero później wynik jest konwertowany do `uint16_t`.

Nie należy zakładać, że dodawanie odbywa się dokładnie w 16 bitach tylko dlatego, że oba obiekty mają typ `uint16_t`.

### 11.2. Gdy potrzebujesz szerszego obliczenia

Jawnie użyj odpowiedniego typu pośredniego:

```c
#include <stdint.h>

uint16_t a = 60000U;
uint16_t b = 10000U;

uint32_t sum = (uint32_t)a + (uint32_t)b;
```

To pokazuje intencję i pozwala zachować wynik większy niż zakres `uint16_t`, o ile mieści się w `uint32_t`.

Wciąż trzeba sprawdzić zakres, jeśli wartości wejściowe mogą być większe albo operacja jest bardziej złożona.

---

## 12. Przesunięcia bitowe i tworzenie masek

Typy o jawnej szerokości są szczególnie przydatne w operacjach bitowych.

Przykład:

```c
#include <stdint.h>

uint32_t flags = 0U;

#define FLAG_READY  (UINT32_C(1) << 0)
#define FLAG_ERROR  (UINT32_C(1) << 1)
#define FLAG_ACTIVE (UINT32_C(1) << 2)

void set_ready(void)
{
    flags |= FLAG_READY;
}
```

`UINT32_C(1)` tworzy stałą o typie odpowiednim dla 32-bitowej rodziny bez znaku. Następnie wykonywane jest przesunięcie.

### 12.1. Warunki poprawnego przesunięcia

Dla operatorów `<<` i `>>` liczba przesunięć musi być:

- nieujemna;
- mniejsza od szerokości promowanego lewego operandu.

Jeśli przesunięcie jest równe szerokości typu albo większe, zachowanie jest niezdefiniowane.

### 12.2. Maska najwyższego bitu

```c
#include <stdint.h>

uint32_t highest_bit = UINT32_C(1) << 31;
```

Ten przykład wymaga dostępnego `uint32_t`. Ponieważ lewy operand ma typ odpowiedni dla 32-bitowej stałej bez znaku, przesunięcie jest wykonywane zgodnie z regułami tego typu i jego promocji.

### 12.3. Maska bitu z parametru

Nie wykonuj przesunięcia bez sprawdzenia indeksu:

```c
#include <stdbool.h>
#include <stdint.h>

bool make_mask32(unsigned int bit, uint32_t *mask)
{
    if (mask == 0 || bit >= 32U) {
        return false;
    }

    *mask = UINT32_C(1) << bit;
    return true;
}
```

Funkcja sprawdza zakres przed przesunięciem. W prawdziwym kodzie można dodatkowo określić, czy wskaźnik `mask` może być pusty, i jakie zachowanie ma obowiązywać w takim przypadku.

### 12.4. Uwaga na typy ze znakiem

Do masek i operacji bitowych zwykle wybieraj typy bez znaku. Przesuwanie wartości ze znakiem, zwłaszcza ujemnych, może prowadzić do zachowań zależnych od reguł standardu i implementacji.

---

## 13. Typy o jawnej szerokości w protokołach

Protokół komunikacyjny musi definiować format danych niezależnie od platformy, na której działa program.

Załóżmy, że nagłówek wiadomości ma pola:

| Pole | Szerokość | Znaczenie |
|---|---:|---|
| `message_type` | 8 bitów | typ wiadomości |
| `sequence` | 16 bitów | numer sekwencyjny |
| `payload_length` | 32 bity | długość danych |
| `flags` | 8 bitów | flagi |

W kodzie można odwzorować te wartości:

```c
#include <stdint.h>

typedef struct
{
    uint8_t message_type;
    uint16_t sequence;
    uint32_t payload_length;
    uint8_t flags;
} MessageHeader;
```

To czytelny model logiczny, ale nie oznacza, że cała struktura ma automatycznie format zgodny z protokołem.

### 13.1. Padding w strukturach

Kompilator może wstawić bajty dopełniające między polami albo na końcu struktury, aby spełnić wymagania wyrównania.

Dlatego:

```c
sizeof(MessageHeader)
```

nie musi być równe sumie szerokości pól podzielonej przez 8.

Nie zakładaj, że struktura jest gotową ramką transmisyjną.

### 13.2. Endianowość

Jeśli protokół wymaga big-endian, a procesor przechowuje wartości w little-endian, surowe wysłanie pamięci obiektu może dać niewłaściwą kolejność bajtów.

Format protokołu powinien definiować kolejność bajtów jawnie.

### 13.3. Jawne kodowanie pola 16-bitowego

```c
#include <stdint.h>

void write_u16_be(uint8_t output[2], uint16_t value)
{
    output[0] = (uint8_t)(value >> 8);
    output[1] = (uint8_t)(value & UINT16_C(0x00FF));
}

uint16_t read_u16_be(const uint8_t input[2])
{
    return (uint16_t)(
        ((uint16_t)input[0] << 8) |
        (uint16_t)input[1]
    );
}
```

Kod:

- zapisuje najpierw starszy bajt;
- zapisuje potem młodszy bajt;
- odtwarza wartość przez przesunięcie i połączenie bitów;
- nie zależy od endianowości CPU.

Funkcje zakładają, że tablice mają odpowiednią długość. W parserze danych wejściowych długość bufora musi być sprawdzona przed wywołaniem funkcji.

### 13.4. Kodowanie pola 32-bitowego

```c
#include <stdint.h>

void write_u32_be(uint8_t output[4], uint32_t value)
{
    output[0] = (uint8_t)(value >> 24);
    output[1] = (uint8_t)(value >> 16);
    output[2] = (uint8_t)(value >> 8);
    output[3] = (uint8_t)(value & UINT32_C(0x000000FF));
}

uint32_t read_u32_be(const uint8_t input[4])
{
    return ((uint32_t)input[0] << 24) |
           ((uint32_t)input[1] << 16) |
           ((uint32_t)input[2] << 8) |
           (uint32_t)input[3];
}
```

Zwróć uwagę na jawne rzutowania do `uint32_t` przed przesunięciami. Dzięki temu nie polegamy na przypadkowych typach po promocji.

### 13.5. Walidacja danych wejściowych

Typ o jawnej szerokości nie gwarantuje, że dane z sieci są poprawne.

Parser powinien sprawdzać:

- czy bufor ma wymaganą długość;
- czy wartość pola mieści się w dozwolonym zakresie logicznym;
- czy długość payloadu nie przekracza pojemności bufora;
- czy typ wiadomości jest obsługiwany;
- czy flagi nie zawierają niedozwolonych bitów;
- czy suma długości nie powoduje przepełnienia.

W firmware błędne dane wejściowe mogą prowadzić do odczytu poza buforem, uszkodzenia pamięci albo nieprawidłowego działania urządzenia.

---

## 14. Typy o jawnej szerokości a rejestry MCU

W dokumentacji mikrokontrolera rejestry peryferiów są często opisane jako 8-, 16- lub 32-bitowe.

Typy z `<stdint.h>` pomagają wyrazić szerokość danych, ale sam typ nie wystarcza do poprawnej obsługi rejestru.

### 14.1. Przykład poglądowy

```c
#include <stdint.h>

/*
 * Adres jest wyłącznie przykładowy.
 * Nie wolno używać go jako uniwersalnego adresu rejestru.
 */
#define EXAMPLE_CONTROL_REGISTER \
    (*(volatile uint32_t *)0x40000000U)

void enable_example_peripheral(void)
{
    EXAMPLE_CONTROL_REGISTER |= UINT32_C(1);
}
```

Ten fragment ilustruje składnię spotykaną w niskopoziomowym firmware. Nie jest gotowym sterownikiem.

### 14.2. Co trzeba sprawdzić w dokumentacji MCU?

Przed napisaniem dostępu do rejestru sprawdź:

1. adres bazowy peryferium;
2. przesunięcie rejestru względem adresu bazowego;
3. szerokość rejestru;
4. dozwoloną szerokość dostępu;
5. wymagania wyrównania;
6. znaczenie poszczególnych bitów;
7. czy zapis wymaga określonej sekwencji;
8. czy odczyt ma skutki uboczne;
9. czy niektóre bity są typu write-one-to-clear;
10. czy dostęp jest dozwolony w aktualnym trybie pracy CPU.

### 14.3. Dlaczego `volatile`?

Obiekty reprezentujące rejestry sprzętowe są często deklarowane jako `volatile`, ponieważ ich wartość może zmieniać się niezależnie od przepływu sterowania programu, a odczyty i zapisy mają znaczenie dla sprzętu.

`volatile` nie gwarantuje jednak:

- atomowości operacji;
- bezpieczeństwa współbieżnego dostępu;
- bariery pamięci dla każdego wymagania sprzętowego;
- poprawności adresu;
- poprawnej szerokości dostępu;
- prawidłowej kolejności operacji wymaganej przez peryferium.

Szczegóły zależą od architektury, kompilatora, modelu pamięci i dokumentacji producenta.

### 14.4. Nie każdy rejestr należy obsługiwać przez `|=`

Operacja:

```c
REGISTER |= MASK;
```

zwykle oznacza odczyt rejestru, modyfikację wartości i zapis wyniku. Nie każdy rejestr pozwala na taki schemat.

Przykładowe problemy:

- rejestr może zawierać bity zmieniane sprzętowo;
- odczyt może kasować flagę;
- zapis jedynki może kasować bit;
- zapis zera może mieć specjalne znaczenie;
- między odczytem a zapisem może wystąpić zmiana wartości przez sprzęt lub inny kontekst.

Dlatego sposób modyfikacji rejestru musi wynikać z reference manual danego MCU.

### 14.5. Nagłówki producenta

W praktycznym firmware zwykle lepiej korzystać z oficjalnych nagłówków CMSIS lub SDK producenta niż ręcznie wpisywać adresy.

Nagłówki mogą zapewniać:

- struktury rejestrów;
- definicje masek;
- nazwy pól;
- kwalifikatory `volatile`;
- funkcje i makra zgodne z rodziną MCU.

Nie oznacza to, że SDK jest automatycznie wolne od błędów. Nadal trzeba rozumieć, co robi używany kod.

---

## 15. Typy a pamięć trwała i format pliku

Typy o jawnej szerokości są często używane przy zapisie danych do:

- Flash;
- EEPROM;
- FRAM;
- pamięci zewnętrznej;
- plików;
- obszarów wymiany danych między wersjami firmware.

Przykład modelu danych:

```c
#include <stdint.h>

typedef struct
{
    uint32_t magic;
    uint16_t version;
    int16_t temperature_offset;
    uint32_t boot_count;
} DeviceSettings;
```

To dobry początek opisu danych, ale nie wystarczy do zdefiniowania stabilnego formatu zapisu.

### 15.1. Co trzeba określić?

Format pamięci trwałej powinien jasno definiować:

- szerokość każdego pola;
- kolejność bajtów;
- kolejność pól;
- wersję formatu;
- sposób wykrywania uszkodzenia;
- wartości zarezerwowane;
- zasady migracji między wersjami;
- zachowanie przy niekompletnym zapisie;
- sposób walidacji odczytanych danych.

### 15.2. Nie zapisuj bezrefleksyjnie całej struktury

Bezpośredni zapis:

```c
/* Nie traktuj tego jako uniwersalnego formatu pliku. */
/* write(storage, &settings, sizeof settings); */
```

może uzależnić format od:

- paddingu;
- wyrównania;
- endianowości;
- ABI;
- wersji kompilatora;
- zmian w definicji struktury.

W prostych projektach na jednej platformie takie podejście może być świadomą decyzją, ale wymaga jawnego określenia ograniczeń. Jeśli format ma przetrwać zmianę platformy lub wersji firmware, lepiej zastosować jawne kodowanie pól.

---

## 16. Typy o jawnej szerokości a przenośność

Typy o jawnej szerokości zwiększają precyzję kodu, ale nie czynią automatycznie całego programu przenośnym.

### 16.1. Co poprawiają?

Pozwalają precyzyjnie określić:

- szerokość wartości;
- zakres liczbowy;
- szerokość pól logicznych;
- wymagania formatu danych;
- typy używane do operacji bitowych.

### 16.2. Czego nie rozwiązują?

Nie definiują automatycznie:

- endianowości;
- paddingu struktur;
- wyrównania;
- atomowości;
- sposobu dostępu do rejestrów;
- czasu wykonania operacji;
- zgodności ABI;
- prawidłowości adresów;
- semantyki protokołu.

### 16.3. Przykład różnicy

Dwa urządzenia mogą używać `uint32_t`, ale jedno może zapisywać wartość w pamięci jako:

```text
78 56 34 12
```

a drugie jako:

```text
12 34 56 78
```

To różnica kolejności bajtów wynikająca z endianowości, a nie różnica szerokości typu.

Jeżeli protokół wymaga konkretnej kolejności, trzeba ją zakodować jawnie.

---

## 17. Wydajność i zużycie pamięci na MCU

Dobór typu może wpływać na wydajność i rozmiar firmware.

### 17.1. Typ zgodny z naturalną szerokością CPU

Na niektórych MCU operacje na 32-bitowych wartościach są naturalne i efektywne. Na innych procesorach operacje 8- lub 16-bitowe mogą być równie szybkie albo szybsze.

Nie istnieje jedna reguła dla wszystkich architektur.

### 17.2. Tablice i struktury

Różnica między typem 16-bitowym a 32-bitowym może być istotna, gdy przechowujesz tysiące elementów.

```c
#include <stdint.h>

uint16_t samples[1000];
```

Tablica wymaga miejsca na 1000 elementów typu `uint16_t`. Jeżeli implementacja udostępnia ten typ, każdy element ma dokładnie 16 bitów wartości i reprezentacji zgodnej z wymaganiami typu. Rozmiar obiektu sprawdzisz przez `sizeof samples`.

W praktyce pamiętaj również o:

- wyrównaniu;
- ewentualnych ograniczeniach pamięci DMA;
- wymaganiach sterownika;
- położeniu tablicy w RAM lub Flash;
- dostępności pamięci w danym banku.

### 17.3. Nie optymalizuj bez pomiaru

Nie zakładaj, że `uint_fast16_t` zawsze będzie szybszy od `uint16_t`. Zmierz działanie na docelowym MCU i sprawdź kod wynikowy, jeśli wydajność jest istotna.

Przy wyborze typu najpierw zapewnij poprawny zakres i format danych. Dopiero potem analizuj koszt wykonania.

---

## 18. Najczęstsze błędy

### 18.1. Założenie, że wszystkie typy z `<stdint.h>` są obowiązkowe

Typy dokładnej szerokości są opcjonalne. Nie każdy target musi je udostępniać.

### 18.2. Używanie `uint32_t` bez dołączenia `<stdint.h>`

Nazwy te nie są wbudowanymi słowami kluczowymi języka. Musisz dołączyć odpowiedni nagłówek.

### 18.3. Używanie `%u` dla każdego typu bez znaku

`uint32_t` nie musi być aliasem `unsigned int`. Używaj makr formatów z `<inttypes.h>`.

### 18.4. Mylenie szerokości z endianowością

`uint32_t` mówi o szerokości typu, a nie o kolejności bajtów w transmisji.

### 18.5. Wysyłanie struktury bez kodowania

Struktura może zawierać padding i zależy od ABI. Zdefiniuj format protokołu jawnie.

### 18.6. Używanie `uintptr_t` do dowolnej arytmetyki adresów

Typ ten nie czyni wszystkich operacji na adresach poprawnymi ani przenośnymi.

### 18.7. Używanie `fast` jako automatycznej optymalizacji

Typ `fast` jest wybierany przez implementację, ale nie gwarantuje najlepszego wyniku dla całego programu.

### 18.8. Zakładanie, że operacja na `uint8_t` odbywa się w 8 bitach

Promocje całkowitoliczbowe mogą zmienić typ operandów przed wykonaniem operacji.

### 18.9. Niebezpieczne przesunięcia

Przesunięcie o liczbę bitów równą szerokości typu lub większą prowadzi do niezdefiniowanego zachowania.

### 18.10. Używanie niewłaściwego typu dla rozmiaru bufora

Jeśli reprezentujesz rozmiar obiektu w C, zwykle użyj `size_t`, a nie arbitralnego `uint32_t`.

### 18.11. Zakładanie, że `volatile` wystarcza do obsługi rejestru

`volatile` nie zapewnia atomowości, synchronizacji ani poprawności operacji dla konkretnego peryferium.

### 18.12. Zbyt szeroki typ bez uzasadnienia

`uint64_t` może zwiększyć zużycie pamięci i koszt obliczeń na małym MCU. Wybierz go wtedy, gdy wymagany zakres lub format danych rzeczywiście tego potrzebuje.

---

## 19. Kompletny przykład – diagnostyka typów z `<stdint.h>`

Program wypisuje dostępność typów, ich zakresy oraz wybrane rozmiary.

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
#include <limits.h>

int main(void)
{
    puts("=== Wlasciwosci bajtu C ===");
    printf("CHAR_BIT = %d\n", CHAR_BIT);

#ifdef INT8_MAX
    puts("\n=== Typy 8-bitowe ===");
    printf("int8_t: %d .. %d\n", INT8_MIN, INT8_MAX);
    printf("uint8_t: 0 .. %u\n", (unsigned)UINT8_MAX);
    printf("sizeof(int8_t) = %zu\n", sizeof(int8_t));
#endif

#ifdef INT16_MAX
    puts("\n=== Typy 16-bitowe ===");
    printf("int16_t: %" PRId16 " .. %" PRId16 "\n",
           INT16_MIN, INT16_MAX);
    printf("uint16_t: 0 .. %" PRIu16 "\n", UINT16_MAX);
    printf("sizeof(uint16_t) = %zu\n", sizeof(uint16_t));
#endif

#ifdef INT32_MAX
    puts("\n=== Typy 32-bitowe ===");
    printf("int32_t: %" PRId32 " .. %" PRId32 "\n",
           INT32_MIN, INT32_MAX);
    printf("uint32_t: 0 .. %" PRIu32 "\n", UINT32_MAX);
    printf("sizeof(uint32_t) = %zu\n", sizeof(uint32_t));
#endif

#ifdef INT64_MAX
    puts("\n=== Typy 64-bitowe ===");
    printf("int64_t: %" PRId64 " .. %" PRId64 "\n",
           INT64_MIN, INT64_MAX);
    printf("uint64_t: 0 .. %" PRIu64 "\n", UINT64_MAX);
    printf("sizeof(uint64_t) = %zu\n", sizeof(uint64_t));
#endif

    puts("\n=== Typy maksymalnej szerokosci ===");
    printf("intmax_t max: %jd\n", INTMAX_MAX);
    printf("uintmax_t max: %ju\n", UINTMAX_MAX);

    return 0;
}
```

### 19.1. Co robi program?

- dołącza `<stdint.h>` dla typów i makr limitów;
- dołącza `<inttypes.h>` dla przenośnych specyfikatorów formatów;
- dołącza `<limits.h>` dla `CHAR_BIT`;
- sprawdza dostępność typów dokładnej szerokości przez odpowiadające im makra;
- wypisuje zakresy typów;
- wypisuje rozmiary wybranych typów;
- pokazuje zakresy `intmax_t` i `uintmax_t`.

### 19.2. Dlaczego używamy warunków `#ifdef`?

Nie każda implementacja musi udostępniać każdy typ dokładnej szerokości. Warunki pozwalają skompilować program także wtedy, gdy część nazw nie istnieje.

W projekcie, który wymaga konkretnego typu, lepszym rozwiązaniem może być jawne przerwanie kompilacji, gdy wymaganie nie jest spełnione.

### 19.3. Kompilacja

GCC:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion \
    type_diagnostics.c -o type_diagnostics
```

Clang:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -Wconversion \
      type_diagnostics.c -o type_diagnostics
```

Dla kompilatora MCU należy użyć odpowiedniego toolchaina i opcji targetu. Wynik uruchomiony na komputerze nie opisuje automatycznie właściwości docelowego MCU.

---

## 20. Przykład praktyczny – kodowanie ramki protokołu

W tym przykładzie zbudujemy prosty nagłówek wiadomości i zakodujemy go do tablicy bajtów. Przyjmujemy następujący format:

| Pole | Szerokość | Kodowanie |
|---|---:|---|
| typ wiadomości | 8 bitów | jeden bajt |
| numer sekwencyjny | 16 bitów | big-endian |
| długość payloadu | 32 bity | big-endian |

### 20.1. Kod

```c
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>

#define HEADER_SIZE 7U

typedef struct
{
    uint8_t message_type;
    uint16_t sequence;
    uint32_t payload_length;
} MessageHeader;

bool encode_header(uint8_t *output,
                   size_t output_size,
                   const MessageHeader *header)
{
    if (output == 0 || header == 0) {
        return false;
    }

    if (output_size < HEADER_SIZE) {
        return false;
    }

    output[0] = header->message_type;

    output[1] = (uint8_t)(header->sequence >> 8);
    output[2] = (uint8_t)(header->sequence & UINT16_C(0x00FF));

    output[3] = (uint8_t)(header->payload_length >> 24);
    output[4] = (uint8_t)(header->payload_length >> 16);
    output[5] = (uint8_t)(header->payload_length >> 8);
    output[6] = (uint8_t)(header->payload_length & UINT32_C(0x000000FF));

    return true;
}

bool decode_header(const uint8_t *input,
                   size_t input_size,
                   MessageHeader *header)
{
    if (input == 0 || header == 0) {
        return false;
    }

    if (input_size < HEADER_SIZE) {
        return false;
    }

    header->message_type = input[0];

    header->sequence =
        (uint16_t)(((uint16_t)input[1] << 8) |
                   (uint16_t)input[2]);

    header->payload_length =
        ((uint32_t)input[3] << 24) |
        ((uint32_t)input[4] << 16) |
        ((uint32_t)input[5] << 8) |
        (uint32_t)input[6];

    return true;
}
```

### 20.2. Omówienie

`HEADER_SIZE` określa liczbę bajtów formatu. Nie jest obliczany przez `sizeof(MessageHeader)`, ponieważ format protokołu nie zależy od paddingu struktury C.

`encode_header`:

1. sprawdza wskaźniki;
2. sprawdza długość bufora;
3. zapisuje typ wiadomości;
4. zapisuje numer sekwencyjny w kolejności big-endian;
5. zapisuje długość payloadu w kolejności big-endian.

`decode_header` wykonuje operację odwrotną i sprawdza, czy wejściowy bufor zawiera pełny nagłówek.

### 20.3. Co należałoby dodać w prawdziwym protokole?

W rzeczywistym projekcie warto dodać:

- walidację typu wiadomości;
- limit długości payloadu;
- sprawdzenie, czy długość nie przekracza dostępnego bufora;
- wersję protokołu;
- sumę kontrolną lub mechanizm integralności, jeśli wymaga tego projekt;
- obsługę nieznanych wartości;
- testy dla niepoprawnych i skróconych ramek.

Typy o jawnej szerokości są tutaj podstawą, ale nie zastępują walidacji wejścia.

---

## 21. Ćwiczenia

### Ćwiczenie 1 – rozpoznawanie typów

Dla każdej nazwy określ, czy jest to typ ze znakiem, bez znaku, dokładnej szerokości, co najmniej określonej szerokości czy najszybszy:

```c
int16_t
uint32_t
int_least8_t
uint_fast32_t
uintmax_t
intptr_t
```

### Ćwiczenie 2 – zakresy

Podaj zakres wartości dla:

- `int8_t`;
- `uint8_t`;
- `int16_t`;
- `uint16_t`;
- `int32_t`;
- `uint32_t`.

Następnie wyjaśnij, dlaczego dostępność tych typów jest opcjonalna.

### Ćwiczenie 3 – sprawdzenie dostępności

Napisz program, który sprawdza przez `#ifdef`, czy dostępne są `uint8_t`, `uint16_t`, `uint32_t` i `uint64_t`. Program ma wypisać informację o każdym typie.

### Ćwiczenie 4 – dobór typu

Dobierz typ dla poniższych danych:

- surowy wynik 12-bitowego ADC;
- temperatura w setnych częściach stopnia, także ujemna;
- licznik pakietów o maksymalnej wartości 3 miliardów;
- pole protokołu dokładnie 16-bitowe;
- rozmiar obiektu w pamięci;
- liczba elementów tablicy, która nie może być ujemna.

Uzasadnij wybór, uwzględniając zakres i rolę danych.

### Ćwiczenie 5 – formatowanie

Popraw poniższy program, aby używał przenośnych specyfikatorów formatu:

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint32_t value = 4000000000U;
    printf("%u\n", value);
    return 0;
}
```

### Ćwiczenie 6 – promocje

Przewidź wynik:

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint8_t a = 250U;
    uint8_t b = 10U;

    printf("%d\n", a + b);

    return 0;
}
```

Wyjaśnij, dlaczego wynik nie musi być obliczany jako 8-bitowa suma.

### Ćwiczenie 7 – endianowość

Napisz funkcje kodujące i dekodujące `uint32_t` w kolejności little-endian. Nie używaj rzutowania wskaźnika na `uint32_t *`. Operuj na pojedynczych bajtach.

### Ćwiczenie 8 – bezpieczna maska

Napisz funkcję, która przyjmuje indeks bitu od 0 do 31 i zwraca maskę w `uint32_t`. Funkcja ma odrzucać wartości spoza zakresu.

### Ćwiczenie 9 – audyt struktury

Rozważ:

```c
typedef struct
{
    uint8_t type;
    uint32_t length;
    uint16_t sequence;
} PacketHeader;
```

Wyjaśnij, dlaczego `sizeof(PacketHeader)` nie musi być równe 7. Opisz, jak zaprojektować niezależny od ABI format transmisji.

### Ćwiczenie 10 – `uintptr_t`

Wyjaśnij, kiedy `uintptr_t` może być przydatny. Następnie podaj dwa powody, dla których nie powinno się zastępować zwykłych wskaźników liczbami całkowitymi.

### Ćwiczenie 11 – rejestr sprzętowy

Otrzymujesz dokumentację MCU, w której rejestr kontrolny ma 32 bity. Wypisz listę informacji, które musisz sprawdzić przed napisaniem wskaźnika `volatile uint32_t` na ten rejestr.

### Ćwiczenie 12 – mini-audyt przenośności

Wyszukaj w przykładowym projekcie:

- własne aliasy `u8`, `u16`, `u32`;
- założenia o rozmiarze `long`;
- użycie `%u` dla typów `uintN_t`;
- bezpośredni zapis struktur do transmisji;
- przesunięcia bitowe bez sprawdzenia indeksu.

Zapisz, które miejsca można poprawić za pomocą `<stdint.h>` i `<inttypes.h>`, a które wymagają zmiany projektu formatu danych.

---

## 22. Mini-projekt – przenośny serializer nagłówka

Celem projektu jest przygotowanie modułu, który koduje i dekoduje nagłówek prostej wiadomości komunikacyjnej.

### 22.1. Specyfikacja

Nagłówek zawiera:

| Pole | Typ logiczny | Szerokość | Kolejność |
|---|---|---:|---|
| `message_type` | bez znaku | 8 bitów | pojedynczy bajt |
| `sequence` | bez znaku | 16 bitów | big-endian |
| `payload_length` | bez znaku | 32 bity | big-endian |

Cały nagłówek zajmuje 7 bajtów w formacie transmisji.

### 22.2. Wymagania

Moduł powinien:

1. korzystać z `<stdint.h>`;
2. korzystać z `size_t` do opisu długości bufora;
3. nie wysyłać struktury przez bezpośrednie kopiowanie jej pamięci;
4. jawnie kodować kolejność bajtów;
5. sprawdzać wskaźniki;
6. sprawdzać długość bufora przed odczytem i zapisem;
7. zwracać informację o powodzeniu lub błędzie;
8. mieć testy round-trip: encode, a następnie decode;
9. mieć testy dla zbyt krótkiego bufora;
10. zawierać testy wartości granicznych.

### 22.3. Proponowana struktura projektu

```text
header-serializer/
├── include/
│   └── header_serializer.h
├── src/
│   └── header_serializer.c
├── tests/
│   └── test_header_serializer.c
└── README.md
```

### 22.4. Rozszerzenia

Po ukończeniu podstawowej wersji:

- dodaj wariant little-endian;
- dodaj pole wersji protokołu;
- dodaj walidację maksymalnej długości payloadu;
- dodaj testy dla wszystkich wartości granicznych;
- sprawdź działanie na dwóch różnych kompilatorach;
- skompiluj moduł również dla docelowego toolchaina MCU.

---

## 23. Pytania kontrolne

1. Do czego służy nagłówek `<stdint.h>`?
2. Co oznacza nazwa `uint16_t`?
3. Jaki jest zakres `int8_t`?
4. Jaki jest zakres `uint8_t`?
5. Jaki jest zakres `int16_t`?
6. Jaki jest zakres `uint16_t`?
7. Jaki jest zakres `int32_t`?
8. Jaki jest zakres `uint32_t`?
9. Czy wszystkie typy dokładnej szerokości muszą istnieć na każdej implementacji C?
10. Dlaczego typy `intN_t` i `uintN_t` są opcjonalne?
11. Czym różni się `uint16_t` od `uint_least16_t`?
12. Co oznacza rodzina `fast`?
13. Czy `uint_fast16_t` zawsze ma 16 bitów?
14. Czy typ `fast` zawsze będzie szybszy w każdym programie?
15. Do czego służą `intptr_t` i `uintptr_t`?
16. Czy `uintptr_t` jest obowiązkowy?
17. Czy można bez ograniczeń wykonywać arytmetykę na `uintptr_t`?
18. Do czego służą `intmax_t` i `uintmax_t`?
19. Do czego służą makra `UINT32_MAX` i `INT32_MIN`?
20. Po co istnieją makra `UINT32_C` i `INT64_C`?
21. Do czego służy nagłówek `<inttypes.h>`?
22. Dlaczego `PRIu32` jest bezpieczniejszym wyborem niż zgadywanie `%u`?
23. Czy typ `uint32_t` określa endianowość?
24. Dlaczego struktura zawierająca `uint8_t`, `uint16_t` i `uint32_t` może mieć padding?
25. Czy można bezrefleksyjnie wysłać strukturę C jako ramkę protokołu?
26. Dlaczego typ o jawnej szerokości nie gwarantuje poprawnego dostępu do rejestru MCU?
27. Co zapewnia `volatile`, a czego nie zapewnia?
28. Dlaczego `uint8_t + uint8_t` może być obliczane po promocji do `int`?
29. Dlaczego należy sprawdzać indeks przed wykonaniem przesunięcia bitowego?
30. Kiedy lepiej użyć `size_t` zamiast `uint32_t`?
31. Dlaczego format pamięci trwałej powinien być zdefiniowany niezależnie od układu struktury?
32. Co należy sprawdzić w reference manual przed użyciem wskaźnika do rejestru?

---

## 24. Odpowiedzi do pytań kontrolnych

1. Do deklarowania typów całkowitych o określonej, minimalnej, szybkiej lub maksymalnej szerokości oraz związanych z nimi makr.
2. Jest to typ całkowity bez znaku o dokładnie 16 bitach.
3. Od -128 do 127.
4. Od 0 do 255.
5. Od -32768 do 32767.
6. Od 0 do 65535.
7. Od -2147483648 do 2147483647.
8. Od 0 do 4294967295.
9. Nie.
10. Ponieważ nie każda implementacja musi mieć typ o dokładnie wymaganej szerokości i bez bitów dopełniających.
11. `uint16_t` ma dokładnie 16 bitów, a `uint_least16_t` ma co najmniej 16 bitów.
12. Typ wybrany przez implementację jako szybki spośród typów spełniających minimalną szerokość.
13. Nie. Może być szerszy.
14. Nie. To wybór implementacji, a rzeczywistą wydajność należy ocenić dla konkretnego kodu i targetu.
15. Do określonych konwersji wskaźników do typów całkowitych i z powrotem, jeśli implementacja je udostępnia.
16. Nie.
17. Nie. Typ nie daje ogólnej gwarancji poprawności dowolnych operacji na adresach.
18. Do reprezentowania maksymalnych zakresów odpowiednio typów całkowitych ze znakiem i bez znaku w implementacji.
19. Do sprawdzania granic wartości odpowiednich typów.
20. Do tworzenia stałych o typach odpowiednich dla określonych rodzin szerokości.
21. Do udostępniania makr formatów i skanowania typów z `<stdint.h>`.
22. Ponieważ typ `uint32_t` nie musi być aliasem `unsigned int`, a `PRIu32` dobiera właściwy fragment formatu.
23. Nie. Endianowość określa kolejność bajtów, a nie szerokość typu.
24. Ze względu na wymagania wyrównania i ABI.
25. Nie. Trzeba uwzględnić padding, endianowość i format protokołu.
26. Ponieważ dostęp do rejestru zależy również od adresu, wyrównania, szerokości dostępu i semantyki peryferium.
27. `volatile` informuje kompilator o istotności określonych dostępów do obiektu, ale nie zapewnia automatycznie atomowości ani synchronizacji.
28. Ponieważ małe typy całkowite podlegają promocjom całkowitoliczbowym.
29. Ponieważ przesunięcie o liczbę bitów równą szerokości operandu lub większą jest niezdefiniowanym zachowaniem.
30. Gdy reprezentujemy rozmiar obiektu lub długość w bajtach C.
31. Aby format nie zależał przypadkowo od paddingu, wyrównania, endianowości i ABI.
32. Adres, przesunięcie, szerokość dostępu, wyrównanie, znaczenie bitów, skutki odczytu i zapisu oraz wymagane sekwencje operacji.

---

## 25. Najważniejsze wnioski

- `<stdint.h>` udostępnia standardowe typy całkowite o jawnych wymaganiach dotyczących szerokości.
- `int8_t`, `int16_t`, `int32_t` i `int64_t` są typami ze znakiem o dokładnej szerokości, jeśli implementacja je udostępnia.
- `uint8_t`, `uint16_t`, `uint32_t` i `uint64_t` są ich odpowiednikami bez znaku.
- Typy dokładnej szerokości są opcjonalne.
- `least` oznacza co najmniej wymaganą szerokość.
- `fast` oznacza typ wybrany przez implementację jako szybki spośród typów spełniających minimalną szerokość.
- `intptr_t` i `uintptr_t` są opcjonalnymi typami związanymi z konwersją wskaźników.
- `intmax_t` i `uintmax_t` obejmują maksymalne zakresy odpowiednich typów całkowitych implementacji.
- `<inttypes.h>` udostępnia przenośne makra formatów `printf` i `scanf`.
- Typ o jawnej szerokości nie określa endianowości, paddingu struktury ani formatu protokołu.
- Rejestry MCU wymagają przestrzegania dokumentacji konkretnego układu.
- `volatile` nie gwarantuje atomowości ani poprawności wszystkich operacji sprzętowych.
- Promocje całkowitoliczbowe nadal obowiązują dla typów z `<stdint.h>`.
- Wybór typu powinien wynikać z zakresu danych, formatu interfejsu i wymagań platformy.

---

## 26. Lista kontrolna przed przejściem dalej

Powinieneś umieć:

- [ ] wyjaśnić rolę `<stdint.h>`;
- [ ] rozpoznać typy dokładnej szerokości;
- [ ] podać zakresy typów 8-, 16-, 32- i 64-bitowych;
- [ ] wyjaśnić, dlaczego typy dokładnej szerokości są opcjonalne;
- [ ] odróżnić rodziny `exact`, `least` i `fast`;
- [ ] wyjaśnić zastosowanie `intptr_t` i `uintptr_t`;
- [ ] wyjaśnić zastosowanie `intmax_t` i `uintmax_t`;
- [ ] korzystać z makr limitów i stałych;
- [ ] używać makr formatów z `<inttypes.h>`;
- [ ] rozpoznawać promocje typów o małej szerokości;
- [ ] tworzyć bezpieczne maski bitowe;
- [ ] kodować liczby w kolejności big-endian i little-endian;
- [ ] wyjaśnić, dlaczego struktura C nie jest automatycznie formatem protokołu;
- [ ] wskazać wymagania dotyczące dostępu do rejestrów MCU;
- [ ] odróżnić gwarancje standardu C od właściwości konkretnej platformy.

Jeżeli potrafisz wykonać mini-projekt i wyjaśnić, dlaczego kodowanie pól odbywa się jawnie, rozumiesz najważniejsze zastosowania typów o jawnej szerokości.

---

## Co dalej?

W kolejnej lekcji przejdziemy do **2.4. Stałe, literały i zapis wartości**. Zajmiemy się sposobami zapisu liczb i znaków, typami literałów, sufiksami, stałymi symbolicznymi oraz zasadami bezpiecznego definiowania wartości w kodzie C.


# 2.4. Rozmiary i wyrównanie

## Cel rozdziału

W tym rozdziale nauczysz się odczytywać rzeczywisty rozmiar typów i obiektów w języku C oraz rozumieć, dlaczego sam zapis typu nie wystarcza do przewidzenia liczby zajętych bajtów. Poznasz operator `sizeof`, makro `CHAR_BIT`, nagłówki `<limits.h>` i `<float.h>`, wymagania dotyczące wyrównania, padding w strukturach oraz wpływ ABI na układ danych.

To jeden z najważniejszych rozdziałów dla programisty embedded. Gdy tworzysz strukturę opisującą ramkę komunikacyjną, mapujesz rejestr sprzętowy, zapisujesz dane w pamięci Flash albo przekazujesz strukturę pomiędzy modułami skompilowanymi różnymi narzędziami, rozmiar i układ obiektu przestają być ciekawostką. Stają się częścią poprawności programu.

Po lekturze powinieneś umieć odpowiedzieć między innymi na pytania:

- Czy `sizeof(char)` zawsze wynosi 1?
- Czy 1 bajt w C zawsze ma 8 bitów?
- Czy `sizeof(int)` musi wynosić 4?
- Dlaczego struktura złożona z trzech pól może zajmować więcej pamięci, niż wynika z sumy rozmiarów pól?
- Czy dwa kompilatory mogą nadać tej samej strukturze inny układ?
- Czy `sizeof` zawsze jest obliczane podczas kompilacji?
- Czy wyrównanie obiektu jest tym samym co jego rozmiar?

---

## 1. Bajt w języku C nie musi mieć ośmiu bitów

W codziennym języku słowo „bajt” zwykle oznacza osiem bitów. W języku C termin ten ma jednak precyzyjniejsze znaczenie: bajt jest jednostką pamięci adresowaną przez implementację C. Liczbę bitów w bajcie określa makro `CHAR_BIT`.

Makro znajduje się w nagłówku:

```c
#include <limits.h>
```

Przykład:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("Liczba bitow w bajcie C: %d\n", CHAR_BIT);
    return 0;
}
```

Na typowym komputerze wynik będzie następujący:

```text
Liczba bitow w bajcie C: 8
```

Nie należy jednak traktować wartości 8 jako bezwarunkowej gwarancji języka. Standard C wymaga, aby `CHAR_BIT` wynosiło co najmniej 8. Implementacja może używać bajtów szerszych niż osiem bitów.

### 1.1. Bajt C a ośmiobitowy oktet

Warto rozróżniać dwa pojęcia:

- **bajt C** – jednostka pamięci, której rozmiar w bitach określa `CHAR_BIT`;
- **oktet** – dokładnie osiem bitów.

Na większości współczesnych platform te jednostki mają tę samą szerokość. W dokumentacji protokołów sieciowych i formatów plików często używa się pojęcia oktetu, ponieważ opisuje ono dokładnie osiem bitów niezależnie od modelu bajtu przyjętego przez język C.

Jeżeli program zakłada, że jeden bajt ma osiem bitów, powinien jawnie sprawdzić to założenie:

```c
#include <limits.h>

#if CHAR_BIT != 8
#error "Ten program wymaga 8-bitowych bajtow."
#endif
```

Takie sprawdzenie może być uzasadnione na przykład w kodzie, który bezpośrednio przetwarza format pliku zdefiniowany jako ciąg ośmiobitowych oktetów.

### 1.2. Co właściwie oznacza `sizeof`?

Operator `sizeof` zwraca rozmiar obiektu lub typu wyrażony w bajtach C. Nie zwraca liczby bitów.

```c
#include <stdio.h>

int main(void)
{
    printf("sizeof(char) = %zu\n", sizeof(char));
    return 0;
}
```

Wynik:

```text
sizeof(char) = 1
```

To gwarancja języka: `sizeof(char)` zawsze wynosi 1. Nie oznacza to jednak, że `char` zawsze ma osiem bitów. Oznacza, że `char` zajmuje dokładnie jeden bajt C.

Dlatego do obliczenia liczby bitów zajmowanych przez obiekt można użyć:

```c
sizeof(object) * CHAR_BIT
```

Przykładowo:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    unsigned int value = 0;

    printf("Rozmiar: %zu bajtow C\n", sizeof value);
    printf("Liczba bitow: %zu\n", sizeof value * CHAR_BIT);

    return 0;
}
```

Warto pamiętać, że wynik opisuje rozmiar obiektu w modelu pamięci C. Nie musi odpowiadać liczbie bitów informacji, które program faktycznie wykorzystuje.

---

## 2. Operator `sizeof`

`sizeof` jest operatorem języka C, a nie funkcją biblioteczną. Nie trzeba dołączać żadnego nagłówka, aby z niego korzystać.

Operator przyjmuje:

1. nazwę typu ujętą w nawiasy;
2. wyrażenie opisujące obiekt lub wartość.

Przykłady:

```c
sizeof(int)
sizeof(double)
sizeof(char[20])

int counter = 0;
sizeof counter
sizeof(counter + 1)
```

Wynikiem operatora jest wartość typu `size_t`, zdefiniowanego w `<stddef.h>` i udostępnianego również przez wiele innych nagłówków standardowych.

### 2.1. Dlaczego wynik ma typ `size_t`?

Rozmiar obiektu nie jest liczbą ujemną. Typ `size_t` jest bez znaku i został przeznaczony do reprezentowania rozmiarów obiektów.

Dlatego do wyświetlania wyniku `sizeof` należy używać specyfikatora `%zu`:

```c
#include <stdio.h>

int main(void)
{
    printf("Rozmiar int: %zu\n", sizeof(int));
    return 0;
}
```

Nie należy bezmyślnie zastępować `%zu` przez `%d`:

```c
/* Niepoprawny sposób formatowania wyniku sizeof. */
printf("%d\n", sizeof(int));
```

`%d` oczekuje argumentu typu `int`, natomiast `sizeof` daje `size_t`. Niezgodność typu argumentu z formatem funkcji `printf` powoduje niezdefiniowane zachowanie.

### 2.2. `sizeof` typu

Gdy chcemy poznać rozmiar typu, umieszczamy jego nazwę w nawiasach:

```c
#include <stdio.h>

int main(void)
{
    printf("char:        %zu\n", sizeof(char));
    printf("short:       %zu\n", sizeof(short));
    printf("int:         %zu\n", sizeof(int));
    printf("long:        %zu\n", sizeof(long));
    printf("long long:   %zu\n", sizeof(long long));
    printf("float:       %zu\n", sizeof(float));
    printf("double:      %zu\n", sizeof(double));

    return 0;
}
```

Program jest przenośny, ponieważ nie zakłada konkretnych rozmiarów. Odczytuje je z aktualnej implementacji.

Ważne: wynik `sizeof(int)` mówi, ile bajtów zajmuje obiekt typu `int` na danej implementacji. Nie mówi samodzielnie, ile bitów ma wartość `int`, ponieważ do tego potrzebna jest również wartość `CHAR_BIT`.

### 2.3. `sizeof` obiektu

Można również przekazać istniejący obiekt:

```c
#include <stdio.h>

int main(void)
{
    unsigned long sequence = 123UL;

    printf("Rozmiar typu:   %zu\n", sizeof(unsigned long));
    printf("Rozmiar obiektu: %zu\n", sizeof sequence);

    return 0;
}
```

W tym przypadku oba wyniki będą takie same, ponieważ obiekt `sequence` ma typ `unsigned long`.

Zapis bez nawiasów jest poprawny, gdy argumentem jest wyrażenie:

```c
sizeof sequence
```

Nawiasy są jednak często stosowane dla czytelności:

```c
sizeof(sequence)
```

### 2.4. `sizeof` nie oblicza zwykłego wyrażenia

W przypadku zwykłych, niezmiennowymiarowych typów `sizeof` nie wykonuje wyrażenia przekazanego jako operand. Oblicza jego typ i rozmiar.

```c
#include <stdio.h>

int main(void)
{
    int value = 10;
    int result = sizeof(value++);

    printf("result = %d\n", result);
    printf("value = %d\n", value);

    return 0;
}
```

`value` nadal będzie równe 10. Operator `value++` nie zostanie wykonany, ponieważ jego wartość nie jest potrzebna do ustalenia rozmiaru typu `int`.

To zachowanie jest istotne, ponieważ zapis:

```c
sizeof(expression)
```

nie powinien być traktowany jak wywołanie funkcji, która najpierw wykonuje `expression`, a następnie zwraca rozmiar wyniku.

Istnieje jednak ważny wyjątek dotyczący tablic o zmiennej długości, omówiony niżej.

### 2.5. Rozmiar tablicy

Dla zwykłej tablicy `sizeof` zwraca rozmiar całej tablicy, a nie rozmiar wskaźnika do jej pierwszego elementu.

```c
#include <stdio.h>

int main(void)
{
    int values[10];

    printf("Rozmiar jednego elementu: %zu\n", sizeof values[0]);
    printf("Rozmiar calej tablicy:    %zu\n", sizeof values);

    return 0;
}
```

Liczbę elementów tablicy można obliczyć w miejscu, w którym nadal jest ona tablicą:

```c
size_t count = sizeof values / sizeof values[0];
```

Jest to klasyczny idiom języka C.

Można go zapisać jako makro:

```c
#define ARRAY_COUNT(array) (sizeof(array) / sizeof((array)[0]))
```

Przykład:

```c
#include <stdio.h>

#define ARRAY_COUNT(array) (sizeof(array) / sizeof((array)[0]))

int main(void)
{
    int temperatures[] = { 18, 21, 19, 23, 20 };

    printf("Liczba pomiarow: %zu\n", ARRAY_COUNT(temperatures));

    return 0;
}
```

Makro działa poprawnie dla rzeczywistej tablicy, ale nie dla wskaźnika. Nie należy używać go bezrefleksyjnie w funkcji, do której tablica została przekazana jako parametr.

### 2.6. Tablica przekazana do funkcji

W deklaracji parametru funkcji zapis:

```c
void process(int values[10]);
```

jest dostosowywany do parametru wskaźnikowego. Wewnątrz funkcji `values` jest parametrem typu `int *`, a nie tablicą dziesięciu elementów.

```c
#include <stdio.h>

void process(int values[10])
{
    printf("sizeof values = %zu\n", sizeof values);
}

int main(void)
{
    int data[10];

    printf("sizeof data = %zu\n", sizeof data);
    process(data);

    return 0;
}
```

W `main` operator obejmuje całą tablicę. W `process` obejmuje wskaźnik. Dlatego wyniki mogą być różne.

W praktyce kompilator może również ostrzec, że `sizeof` zastosowano do parametru tablicowego, który w rzeczywistości jest wskaźnikiem.

Jeśli funkcja potrzebuje liczby elementów, przekaż ją jawnie:

```c
#include <stddef.h>
#include <stdio.h>

void process(const int *values, size_t count)
{
    for (size_t i = 0; i < count; ++i) {
        printf("%d\n", values[i]);
    }
}

int main(void)
{
    int data[] = { 4, 8, 15, 16, 23, 42 };
    size_t count = sizeof data / sizeof data[0];

    process(data, count);

    return 0;
}
```

To rozwiązanie jest czytelne i nie zależy od rozmiaru wskaźnika.

### 2.7. `sizeof` a wskaźniki

Rozmiar wskaźnika nie jest rozmiarem obiektu, na który wskazuje.

```c
#include <stdio.h>

int main(void)
{
    int value = 100;
    int *pointer = &value;

    printf("Rozmiar int:      %zu\n", sizeof value);
    printf("Rozmiar wskaznika: %zu\n", sizeof pointer);
    printf("Rozmiar *pointer:  %zu\n", sizeof *pointer);

    return 0;
}
```

- `sizeof pointer` zwraca rozmiar samego wskaźnika.
- `sizeof *pointer` zwraca rozmiar obiektu typu `int`, na który wskazuje wyrażenie `*pointer`.

Nie ma gwarancji, że wskaźnik ma cztery albo osiem bajtów. Jego rozmiar zależy od implementacji, architektury, modelu pamięci i ABI.

Nie należy też zakładać, że wszystkie rodzaje wskaźników muszą mieć identyczny rozmiar. Standard C nie daje uniwersalnej gwarancji, że wskaźnik do funkcji i wskaźnik do obiektu mają ten sam rozmiar lub reprezentację.

### 2.8. `sizeof` struktur i unii

Dla struktury wynik obejmuje nie tylko rozmiary pól, ale również ewentualne bajty dopełniające.

```c
#include <stdio.h>

struct Sample {
    char code;
    int value;
    char status;
};

int main(void)
{
    printf("sizeof(struct Sample) = %zu\n", sizeof(struct Sample));
    return 0;
}
```

Nie wolno obliczać rozmiaru struktury wyłącznie przez dodanie rozmiarów pól. Kompilator może wstawić padding między polami oraz na końcu struktury.

Dla unii rozmiar musi wystarczyć na przechowanie każdego z jej elementów członkowskich. Może również wystąpić dopełnienie wynikające z wymagań wyrównania.

### 2.9. Tablice o zmiennej długości

W implementacjach obsługujących tablice o zmiennej długości (VLA), zgodnych z odpowiednimi wersjami standardu C, rozmiar tablicy może być ustalany podczas wykonywania programu.

```c
#include <stddef.h>
#include <stdio.h>

void show_array_size(size_t count)
{
    int values[count];

    printf("Liczba elementow: %zu\n", count);
    printf("Rozmiar tablicy: %zu bajtow\n", sizeof values);
}

int main(void)
{
    show_array_size(12);
    return 0;
}
```

W tym przypadku rozmiar `values` zależy od wartości `count`. `sizeof values` jest więc obliczane podczas wykonywania programu.

To wyjaśnia wyjątek od reguły, że operand `sizeof` nie jest wykonywany. Dla typu o zmiennej długości wyrażenie określające rozmiar musi zostać uwzględnione.

Obsługa VLA zależy od wersji standardu i implementacji. C11 i C17 pozwalają implementacji nie obsługiwać VLA jako funkcji opcjonalnej. C23 zmienił status niektórych elementów związanych z VLA. W projektach embedded warto sprawdzić dokumentację kompilatora i ustawiony standard języka, zamiast zakładać, że VLA są dostępne.

VLA mogą też powodować problemy, gdy rozmiar jest duży lub pochodzi z niezaufanych danych, ponieważ automatyczna tablica może zużyć znaczną część stosu.

### 2.10. Niekompletne typy

Nie można zastosować `sizeof` do typu niekompletnego, którego rozmiar nie jest jeszcze znany.

```c
struct Node;

int main(void)
{
    /* Błąd: struct Node jest tutaj typem niekompletnym. */
    /* size_t size = sizeof(struct Node); */

    return 0;
}
```

Po zdefiniowaniu struktury jej rozmiar staje się znany:

```c
struct Node {
    int value;
    struct Node *next;
};

size_t node_size = sizeof(struct Node);
```

Wyjątkiem od ogólnej zasady jest `sizeof` zastosowane do typu tablicowego o nieznanym rozmiarze — taki operand również nie daje poprawnego wyniku i nie jest dozwolony.

---

## 3. `<limits.h>` – granice typów całkowitych

Nagłówek `<limits.h>` udostępnia makra opisujące zakresy i właściwości typów całkowitych.

```c
#include <limits.h>
```

Przykładowy program:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("CHAR_BIT  = %d\n", CHAR_BIT);
    printf("CHAR_MIN  = %d\n", CHAR_MIN);
    printf("CHAR_MAX  = %d\n", CHAR_MAX);
    printf("SCHAR_MIN = %d\n", SCHAR_MIN);
    printf("SCHAR_MAX = %d\n", SCHAR_MAX);
    printf("UCHAR_MAX = %u\n", UCHAR_MAX);
    printf("SHRT_MIN  = %d\n", SHRT_MIN);
    printf("SHRT_MAX  = %d\n", SHRT_MAX);
    printf("USHRT_MAX = %u\n", USHRT_MAX);
    printf("INT_MIN   = %d\n", INT_MIN);
    printf("INT_MAX   = %d\n", INT_MAX);
    printf("UINT_MAX  = %u\n", UINT_MAX);
    printf("LONG_MIN  = %ld\n", LONG_MIN);
    printf("LONG_MAX  = %ld\n", LONG_MAX);
    printf("ULONG_MAX = %lu\n", ULONG_MAX);

    return 0;
}
```

Makra te są lepsze niż wpisywanie zakresów na sztywno, ponieważ opisują właściwości aktualnej implementacji.

### 3.1. Najważniejsze makra

| Makro | Znaczenie |
|---|---|
| `CHAR_BIT` | Liczba bitów w bajcie C |
| `CHAR_MIN` | Minimalna wartość typu `char` |
| `CHAR_MAX` | Maksymalna wartość typu `char` |
| `SCHAR_MIN` | Minimalna wartość `signed char` |
| `SCHAR_MAX` | Maksymalna wartość `signed char` |
| `UCHAR_MAX` | Maksymalna wartość `unsigned char` |
| `SHRT_MIN` | Minimalna wartość `short` |
| `SHRT_MAX` | Maksymalna wartość `short` |
| `USHRT_MAX` | Maksymalna wartość `unsigned short` |
| `INT_MIN` | Minimalna wartość `int` |
| `INT_MAX` | Maksymalna wartość `int` |
| `UINT_MAX` | Maksymalna wartość `unsigned int` |
| `LONG_MIN` | Minimalna wartość `long` |
| `LONG_MAX` | Maksymalna wartość `long` |
| `ULONG_MAX` | Maksymalna wartość `unsigned long` |
| `LLONG_MIN` | Minimalna wartość `long long` |
| `LLONG_MAX` | Maksymalna wartość `long long` |
| `ULLONG_MAX` | Maksymalna wartość `unsigned long long` |

### 3.2. Typ `char` i jego znak

Typ `char` jest odrębnym typem, którego zachowanie pod względem znaku zależy od implementacji. Może mieć zakres odpowiadający `signed char` albo `unsigned char`.

Nie należy zakładać, że zwykły `char` jest zawsze ze znakiem.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("CHAR_MIN = %d\n", CHAR_MIN);
    printf("CHAR_MAX = %d\n", CHAR_MAX);
    return 0;
}
```

Jeśli potrzebujesz jednoznacznie określonego zachowania dla wartości ujemnych, użyj `signed char`. Jeśli potrzebujesz typu bez znaku, użyj `unsigned char`.

### 3.3. Zakresy nie są tym samym co rozmiar

Makra z `<limits.h>` opisują wartości, które można reprezentować. `sizeof` opisuje rozmiar obiektu w bajtach C.

Te informacje są powiązane, ale nie są identyczne.

Nie wyciągaj wniosku, że `int` ma dokładnie 32 bity tylko dlatego, że na twoim komputerze `INT_MAX` wynosi 2147483647. To wynik właściwości konkretnej implementacji.

Dla typu bez znaku standard definiuje reprezentowany zakres od zera do wartości maksymalnej. Dla typów ze znakiem standard określa wymagane relacje zakresów, ale nie należy zastępować sprawdzania makr zgadywaniem reprezentacji.

### 3.4. Dlaczego nie obliczać granic ręcznie?

Popularny wzór dla typu bez znaku o `N` bitach to:

\[
2^N - 1
\]

Dla typu ze znakiem w typowym systemie reprezentacji z uzupełnieniem do dwóch często spotyka się zakres:

\[
-2^{N-1} \ldots 2^{N-1}-1
\]

Jednak kod przenośny powinien korzystać z makr standardowych, zamiast zakładać konkretną szerokość i reprezentację.

Przykładowo:

```c
#include <limits.h>

int is_safe_increment(int value)
{
    if (value == INT_MAX) {
        return 0;
    }

    return 1;
}
```

Takie sprawdzenie jest poprawniejsze niż porównywanie wartości z wpisaną na stałe liczbą.

---

## 4. `<float.h>` – właściwości typów zmiennoprzecinkowych

Typy `float`, `double` i `long double` mają właściwości opisane przez implementację. Nagłówek `<float.h>` udostępnia makra określające między innymi precyzję, zakres wykładnika i wartości graniczne.

```c
#include <float.h>
```

Przykład:

```c
#include <float.h>
#include <stdio.h>

int main(void)
{
    printf("FLT_RADIX   = %d\n", FLT_RADIX);
    printf("FLT_MANT_DIG = %d\n", FLT_MANT_DIG);
    printf("DBL_MANT_DIG = %d\n", DBL_MANT_DIG);
    printf("FLT_MIN     = %e\n", FLT_MIN);
    printf("FLT_MAX     = %e\n", FLT_MAX);
    printf("DBL_MIN     = %e\n", DBL_MIN);
    printf("DBL_MAX     = %e\n", DBL_MAX);
    printf("FLT_EPSILON = %e\n", FLT_EPSILON);
    printf("DBL_EPSILON = %e\n", DBL_EPSILON);

    return 0;
}
```

### 4.1. Najważniejsze makra

| Makro | Znaczenie |
|---|---|
| `FLT_RADIX` | Podstawa reprezentacji wykładniczej |
| `FLT_MANT_DIG` | Liczba cyfr podstawy `FLT_RADIX` w mantysie `float` |
| `DBL_MANT_DIG` | Precyzja mantysy typu `double` |
| `LDBL_MANT_DIG` | Precyzja mantysy typu `long double` |
| `FLT_MIN` | Najmniejsza dodatnia znormalizowana wartość `float` |
| `FLT_MAX` | Największa skończona wartość `float` |
| `DBL_MIN` | Najmniejsza dodatnia znormalizowana wartość `double` |
| `DBL_MAX` | Największa skończona wartość `double` |
| `FLT_EPSILON` | Odległość od 1 do następnej większej reprezentowalnej wartości `float` |
| `DBL_EPSILON` | Analogiczna wartość dla `double` |
| `FLT_MIN_EXP` | Minimalny ujemny zakres wykładnika `float` |
| `FLT_MAX_EXP` | Maksymalny zakres wykładnika `float` |

Uwaga: `FLT_MIN` nie oznacza najmniejszej dodatniej wartości, jaką da się przechować w dowolnej sytuacji. W standardowym zestawie makr opisuje najmniejszą dodatnią wartość znormalizowaną. Implementacje obsługujące liczby subnormalne mogą reprezentować dodatnie wartości mniejsze od `FLT_MIN`.

### 4.2. Rozmiar a precyzja

Nie należy utożsamiać liczby bajtów zajmowanych przez `double` z gwarantowaną precyzją dziesiętną.

```c
printf("sizeof(double) = %zu\n", sizeof(double));
printf("DBL_MANT_DIG   = %d\n", DBL_MANT_DIG);
```

Pierwsza informacja dotyczy rozmiaru obiektu. Druga opisuje precyzję mantysy w podstawie `FLT_RADIX`.

Na wielu współczesnych komputerach `double` zajmuje osiem bajtów i odpowiada formatowi binarnemu o precyzji około 15–16 cyfr dziesiętnych. Nie wolno jednak przenosić tego założenia na każdą możliwą implementację C.

### 4.3. `FLT_EPSILON` nie jest uniwersalną tolerancją

Częsty błąd polega na używaniu `FLT_EPSILON` jako tolerancji dla każdego porównania liczb zmiennoprzecinkowych.

`FLT_EPSILON` opisuje odstęp między 1 a następną większą liczbą typu `float`. Nie jest automatycznie odpowiednią tolerancją dla wartości o dowolnej skali.

Przykładowo, porównanie wyników pomiarów wymaga tolerancji dobranej do jednostki, zakresu pomiarowego i wymagań aplikacji. Samo użycie `FLT_EPSILON` nie rozwiązuje tego problemu.

### 4.4. Zastosowanie w embedded

W systemach mikrokontrolerowych właściwości typów zmiennoprzecinkowych mają praktyczne znaczenie:

- niektóre rdzenie nie mają sprzętowej jednostki FPU;
- operacje `float` mogą być realizowane programowo;
- `double` może mieć inną reprezentację lub koszt obliczeniowy niż oczekiwany;
- biblioteka matematyczna może istotnie zwiększać rozmiar firmware;
- wynik obliczeń może zależeć od ustawień kompilatora i sprzętu.

Nie wybieraj typu tylko na podstawie liczby bajtów. Uwzględnij wymaganą precyzję, zakres, czas obliczeń, zużycie pamięci oraz możliwości konkretnego MCU.

---

## 5. Wyrównanie obiektów

Wyrównanie (alignment) określa wymaganie dotyczące adresu, pod którym obiekt może być przechowywany.

Niektóre typy mogą być umieszczane pod dowolnym adresem bajtowym. Inne wymagają adresów spełniających określone ograniczenie.

Przykładowo, na pewnej platformie obiekt typu `int` może wymagać adresu podzielnego przez 4. Oznaczałoby to, że adres obiektu musi być wielokrotnością czterech bajtów C.

To jedynie przykład. Standard C nie nakazuje, aby wyrównanie `int` wynosiło 4. Wartość zależy od implementacji.

### 5.1. Dlaczego wyrównanie istnieje?

Wyrównanie może wynikać z organizacji procesora i systemu pamięci.

Potencjalne powody to:

- łatwiejszy dostęp do danych przez jednostkę wykonawczą;
- ograniczenia instrukcji odczytu i zapisu;
- wydajniejszy dostęp do pamięci;
- wymagania magistrali lub kontrolera pamięci;
- organizacja stosu i ABI;
- sposób przekazywania argumentów i zwracania wartości.

Na jednej architekturze nieprawidłowo wyrównany dostęp może być obsługiwany wolniej. Na innej może powodować wyjątek sprzętowy. Jeszcze inna może obsługiwać go przez kilka operacji.

Nie wolno zakładać, że zachowanie nieprawidłowo wyrównanego dostępu będzie takie samo na wszystkich platformach.

### 5.2. Rozmiar i wyrównanie to dwie różne rzeczy

Rozmiar obiektu odpowiada na pytanie: ile bajtów C zajmuje obiekt?

Wyrównanie odpowiada na pytanie: jakie ograniczenie musi spełniać adres obiektu?

Przykładowo typ może mieć:

- rozmiar 4 bajtów;
- wymagane wyrównanie 4 bajtów.

Ale nie ma ogólnej zasady, że wyrównanie musi być równe rozmiarowi.

Możliwa jest również sytuacja, w której obiekt ma rozmiar 16 bajtów, ale wymagane wyrównanie wynosi 8 bajtów.

### 5.3. Operator `_Alignof`

Od C11 język C udostępnia operator `_Alignof`, który pozwala zapytać o wymaganie wyrównania typu.

```c
#include <stdalign.h>
#include <stdio.h>

int main(void)
{
    printf("alignof(char)   = %zu\n", _Alignof(char));
    printf("alignof(int)    = %zu\n", _Alignof(int));
    printf("alignof(double) = %zu\n", _Alignof(double));

    return 0;
}
```

Operator `_Alignof` przyjmuje nazwę typu, a wynik ma typ `size_t`.

W kodzie C11 i C17 można używać makra `alignof` z `<stdalign.h>`, które jest wygodną nazwą dla `_Alignof`:

```c
#include <stdalign.h>
#include <stdio.h>

int main(void)
{
    printf("Wyrównanie int: %zu\n", alignof(int));
    return 0;
}
```

W C23 `alignof` jest słowem kluczowym języka. Przy pisaniu kodu przeznaczonego dla różnych wersji standardu warto zwracać uwagę na tryb kompilacji i dostępność nagłówka.

### 5.4. Wyrównanie typu a wyrównanie obiektu

Wyrównanie typu określa wymaganie dla obiektów tego typu. W C11 i nowszym można również zadeklarować obiekt z silniejszym wymaganiem wyrównania za pomocą `_Alignas`.

Przykład:

```c
#include <stdalign.h>

_Alignas(16) unsigned char dma_buffer[64];
```

Deklaracja wymaga, aby obiekt `dma_buffer` miał wyrównanie co najmniej takie, jak określone przez argument `_Alignas`, o ile żądanie jest poprawne dla implementacji.

W praktyce można spotkać również zapis:

```c
alignas(16) unsigned char dma_buffer[64];
```

W kodzie wieloplatformowym trzeba sprawdzić, czy kompilator i docelowy standard obsługują używaną postać.

Nie należy mylić `_Alignas` z `_Alignof`:

- `_Alignas` wpływa na wymaganie wyrównania deklarowanego obiektu;
- `_Alignof` odczytuje wymaganie wyrównania typu.

### 5.5. Wyrównanie a DMA

W systemach embedded wyrównanie może mieć znaczenie dla buforów używanych przez DMA.

Kontroler DMA może wymagać, aby bufor:

- zaczynał się pod adresem wyrównanym do określonej granicy;
- znajdował się w odpowiednim obszarze pamięci;
- miał rozmiar będący wielokrotnością określonej jednostki;
- nie przekraczał granicy strony lub obszaru;
- spełniał dodatkowe wymagania cache.

Samo `_Alignas(32)` nie gwarantuje, że bufor będzie dostępny dla danego kontrolera DMA. Nie gwarantuje również spójności cache, odpowiedniej sekcji linkera ani poprawnego adresu fizycznego.

To, czy DMA może używać danego obiektu, wynika z dokumentacji MCU, kontrolera DMA, pamięci i toolchaina.

---

## 6. Padding – bajty dopełniające

Kompilator może wstawiać do obiektów bajty dopełniające (padding), aby spełnić wymagania wyrównania.

Padding nie jest dodatkowym polem zadeklarowanym przez programistę. Jest elementem układu obiektu wynikającym z reguł języka i implementacji.

Najłatwiej zobaczyć to na strukturach.

### 6.1. Przykład struktury

```c
struct Record {
    char code;
    int value;
    char state;
};
```

Na typowej platformie, na której:

- `char` zajmuje 1 bajt;
- `int` zajmuje 4 bajty;
- wyrównanie `int` wynosi 4 bajty;

układ może wyglądać następująco:

```text
Offset  Rozmiar  Zawartość
0       1        code
1       3        padding
4       4        value
8       1        state
9       3        padding końcowy
-------------------------
Razem: 12 bajtów
```

Suma rozmiarów pól wynosi 6 bajtów, ale struktura zajmuje 12 bajtów.

To nie jest błąd kompilatora. Układ pozwala umieścić `value` pod adresem spełniającym jego wymagania wyrównania. Dopełnienie na końcu może z kolei sprawić, że kolejne elementy tablicy struktur również będą prawidłowo wyrównane.

### 6.2. Sprawdź rzeczywisty układ

Nie należy zgadywać paddingu. Można sprawdzić rozmiar i przesunięcia pól za pomocą `sizeof` oraz `offsetof`.

```c
#include <stddef.h>
#include <stdio.h>

struct Record {
    char code;
    int value;
    char state;
};

int main(void)
{
    printf("sizeof(struct Record) = %zu\n", sizeof(struct Record));
    printf("code offset  = %zu\n", offsetof(struct Record, code));
    printf("value offset = %zu\n", offsetof(struct Record, value));
    printf("state offset = %zu\n", offsetof(struct Record, state));

    return 0;
}
```

Makro `offsetof` jest zdefiniowane w `<stddef.h>`. Zwraca przesunięcie pola względem początku obiektu struktury.

To narzędzie jest przydatne przy analizowaniu ABI, ale wynik opisuje konkretną implementację i konfigurację kompilacji.

### 6.3. Padding końcowy

Padding może wystąpić nie tylko między polami, lecz także na końcu struktury.

Dlaczego?

Wyobraź sobie tablicę:

```c
struct Record records[10];
```

Każdy element tablicy zaczyna się po poprzednim. Jeśli rozmiar struktury nie uwzględniałby wymaganego dopełnienia końcowego, początek kolejnego elementu mógłby nie spełniać wymagań wyrównania jego pól.

Dlatego `sizeof(struct Record)` musi uwzględniać taki rozmiar, aby elementy tablicy mogły być rozmieszczone prawidłowo.

### 6.4. Kolejność pól ma znaczenie

Zmiana kolejności pól może zmienić ilość paddingu.

```c
struct First {
    char a;
    int b;
    char c;
};

struct Second {
    int b;
    char a;
    char c;
};
```

Na wielu typowych platformach `Second` może zajmować mniej pamięci niż `First`, ponieważ pola o większych wymaganiach wyrównania znajdują się na początku.

Nie jest to jednak uniwersalna gwarancja konkretnej oszczędności. Ostateczny układ zależy od ABI i kompilatora.

### 6.5. Praktyczny eksperyment

```c
#include <stddef.h>
#include <stdio.h>

struct First {
    char a;
    int b;
    char c;
};

struct Second {
    int b;
    char a;
    char c;
};

int main(void)
{
    printf("First:  %zu bajtow\n", sizeof(struct First));
    printf("Second: %zu bajtow\n", sizeof(struct Second));

    printf("\nFirst offsets:\n");
    printf("a = %zu\n", offsetof(struct First, a));
    printf("b = %zu\n", offsetof(struct First, b));
    printf("c = %zu\n", offsetof(struct First, c));

    printf("\nSecond offsets:\n");
    printf("b = %zu\n", offsetof(struct Second, b));
    printf("a = %zu\n", offsetof(struct Second, a));
    printf("c = %zu\n", offsetof(struct Second, c));

    return 0;
}
```

Uruchom program na kilku platformach lub z różnymi kompilatorami. Zapisz wyniki i porównaj je z wymaganiami wyrównania typów.

### 6.6. Czy padding można odczytywać?

Bajty paddingu nie są zwykłymi polami struktury. Ich wartości mogą być nieokreślone lub nie mieć stabilnego znaczenia dla programu.

Nie należy traktować ich jako danych aplikacji.

Szczególnie niebezpieczny jest kod, który porównuje całe struktury przez `memcmp`:

```c
#include <string.h>

struct User {
    char role;
    int id;
};

int same_user(const struct User *a, const struct User *b)
{
    return memcmp(a, b, sizeof *a) == 0;
}
```

To nie jest ogólnie poprawny sposób porównywania wartości struktur. Nawet jeśli wszystkie pola mają takie same wartości, bajty paddingu mogą być różne.

Porównuj pola jawnie:

```c
int same_user(const struct User *a, const struct User *b)
{
    return a->role == b->role && a->id == b->id;
}
```

Analogiczny problem dotyczy haszowania i wysyłania surowej reprezentacji struktury.

### 6.7. Padding a bezpieczeństwo

Padding może ujawnić dane, których programista nie zamierzał przekazać.

Jeśli program wyśle całą strukturę przez sieć lub zapisze ją do pliku, może przesłać również bajty dopełniające. W zależności od sposobu inicjalizacji i implementacji mogą one zawierać nieprzewidywalną zawartość.

Dlatego nie należy bezpośrednio serializować struktur przez:

```c
send(socket, &message, sizeof message, 0);
```

jeżeli format protokołu nie został specjalnie zdefiniowany jako zgodny z konkretnym ABI i reprezentacją.

Bezpieczniejszym podejściem jest jawne kodowanie każdego pola do bufora o określonym formacie.

---

## 7. Układ struktur, unii i bit-fields

### 7.1. Struktura

W strukturze każdy element członkowski ma własne miejsce w obiekcie. Pola są rozmieszczane w kolejności deklaracji, ale pomiędzy nimi mogą pojawić się obszary paddingu.

Standard gwarantuje określone właściwości kolejności pól, lecz nie definiuje jednego uniwersalnego układu bajtowego dla wszystkich implementacji.

### 7.2. Unia

W unii wszystkie pola współdzielą ten sam obszar pamięci.

```c
union Value {
    unsigned int integer;
    float real;
    unsigned char bytes[8];
};
```

Rozmiar unii jest wystarczający do przechowania największego z jej elementów członkowskich, z uwzględnieniem wymagań wyrównania i ewentualnego dopełnienia.

Nie oznacza to, że wszystkie pola są przechowywane jednocześnie. W danym momencie program zwykle interpretuje wspólny obszar pamięci przez jeden z członków unii, z uwzględnieniem reguł języka dotyczących odczytu i reprezentacji.

### 7.3. Pola bitowe

Pola bitowe pozwalają określić szerokość pola w bitach:

```c
struct Flags {
    unsigned int ready : 1;
    unsigned int error : 1;
    unsigned int mode  : 3;
};
```

Nie oznacza to jednak, że standard gwarantuje identyczny układ bitów na wszystkich platformach.

Między implementacjami mogą różnić się między innymi:

- kolejność przydzielania pól bitowych w jednostce pamięci;
- sposób rozmieszczania pól w jednostkach alokacji;
- zachowanie przy przekraczaniu granicy jednostki;
- wyrównanie i rozmiar jednostki używanej do przechowywania pól.

Pola bitowe mogą być przydatne do reprezentowania flag w lokalnym kodzie, ale nie są automatycznie przenośnym formatem rejestru sprzętowego ani protokołu.

Jeśli dokumentacja MCU definiuje dokładne pozycje bitów rejestru, często bezpieczniej jest użyć maskowania i przesunięć na typie o jawnie dobranej szerokości, z uwzględnieniem wymagań dostępu do rejestru.

---

## 8. ABI – dlaczego dwa programy mogą widzieć inny układ danych?

ABI (Application Binary Interface) opisuje reguły współpracy skompilowanych modułów na poziomie binarnym. Obejmuje między innymi:

- konwencję wywoływania funkcji;
- sposób przekazywania argumentów;
- sposób zwracania wartości;
- rozmiary i wyrównania typów;
- układ struktur i unii;
- reprezentację niektórych typów;
- nazewnictwo symboli i reguły linkowania;
- wykorzystanie rejestrów i stosu.

ABI nie jest tym samym co standard języka C.

Standard C opisuje abstrakcyjne reguły języka. ABI określa wiele szczegółów potrzebnych do tego, aby pliki obiektowe i biblioteki mogły współpracować na konkretnej platformie.

### 8.1. Ten sam kod, różne ABI

Rozważmy:

```c
struct PacketInfo {
    unsigned char type;
    unsigned int length;
    unsigned short checksum;
};
```

Kompilator musi ustalić:

- rozmiar `unsigned int`;
- rozmiar i wyrównanie `unsigned short`;
- przesunięcia pól;
- padding pomiędzy polami;
- końcowe dopełnienie struktury.

Różne ABI mogą przyjąć inne reguły. W konsekwencji `sizeof(struct PacketInfo)` i wartości `offsetof` mogą się różnić.

### 8.2. Dlaczego ma to znaczenie przy bibliotekach?

Wyobraź sobie, że moduł A został skompilowany z jedną konfiguracją ABI, a moduł B z inną. Oba używają deklaracji tej samej struktury, ale inaczej interpretują jej układ.

Moduł A może zapisać `length` pod jednym przesunięciem, podczas gdy moduł B odczyta pod innym. Program może się skompilować, a nawet poprawnie zlinkować, ale działać błędnie.

Dlatego wszystkie moduły, które współdzielą struktury i funkcje na poziomie binarnym, muszą być zgodne pod względem ABI.

### 8.3. ABI a rozmiar `long`

Klasyczny przykład różnic ABI dotyczy typu `long`.

Na wielu systemach spotyka się modele:

| Model | `int` | `long` | wskaźnik |
|---|---:|---:|---:|
| ILP32 | 32 bity | 32 bity | 32 bity |
| LP64 | 32 bity | 64 bity | 64 bity |
| LLP64 | 32 bity | 32 bity | 64 bity |

Tabela przedstawia popularne modele danych, a nie wymagania standardu C.

Przykładowo systemy uniksowe 64-bitowe często używają LP64, a 64-bitowy Windows używa modelu LLP64.

To oznacza, że przejście z jednej platformy na drugą nie musi zmieniać rozmiaru `int`, ale może zmienić rozmiar `long`.

### 8.4. Nie mieszaj plików obiektowych z różnych konfiguracji

W praktyce trzeba zachować zgodność:

- architektury docelowej;
- ABI;
- opcji kompilatora wpływających na układ danych;
- ustawień pakowania struktur;
- wersji i konfiguracji bibliotek;
- deklaracji widocznych dla wszystkich modułów.

Opcje takie jak pakowanie struktur mogą zmienić układ danych. Jeśli jedna część programu używa ustawień domyślnych, a druga wymusza inne pakowanie, wspólna struktura może być interpretowana niezgodnie.

---

## 9. Dlaczego `int` nie zawsze ma 32 bity?

To pytanie warto zapamiętać, ponieważ jest źródłem wielu błędów w kodzie przenośnym.

Standard C nie definiuje `int` jako typu o stałej szerokości 32 bitów. Definiuje minimalne wymagania dotyczące jego zakresu i relacje z innymi typami całkowitymi.

`int` ma być typem naturalnym dla danej implementacji, a jego rozmiar zależy od platformy i ABI.

Na wielu współczesnych komputerach `int` ma 32 bity, ale nie jest to uniwersalna gwarancja.

### 9.1. Historyczne i współczesne platformy

W przeszłości spotykano implementacje, na których `int` miał 16 bitów. W systemach embedded nadal można spotkać architektury i kompilatory z nietypowymi rozmiarami typów.

Na typowym komputerze PC:

```c
sizeof(int) * CHAR_BIT
```

często zwróci 32.

Na innej platformie wynik może być inny.

### 9.2. `int` nie jest synonimem `int32_t`

To dwa różne pojęcia:

- `int` – podstawowy typ całkowity, którego rozmiar i zakres zależą od implementacji;
- `int32_t` – opcjonalny typ z `<stdint.h>`, który istnieje wtedy, gdy implementacja udostępnia dokładnie 32-bitowy typ całkowity ze znakiem bez bitów dopełniających.

Jeśli interfejs wymaga dokładnie 32-bitowej wartości, `int32_t` może być właściwym wyborem, o ile typ jest dostępny.

Jeśli potrzebujesz ogólnego typu całkowitego o co najmniej wymaganym zakresie, typy standardowe lub rodziny `int_leastN_t` mogą być lepsze.

### 9.3. Nie zakładaj rozmiaru przez nazwę

Nazwa `long` nie oznacza „zawsze 64 bity”. Nazwa `short` nie oznacza „zawsze 16 bitów”. Nazwa `int` nie oznacza „zawsze 32 bity”.

Właściwości należy sprawdzać:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("char:      %zu bajtow, zakres %d..%d\n",
           sizeof(char), CHAR_MIN, CHAR_MAX);

    printf("short:     %zu bajtow, zakres %d..%d\n",
           sizeof(short), SHRT_MIN, SHRT_MAX);

    printf("int:       %zu bajtow, zakres %d..%d\n",
           sizeof(int), INT_MIN, INT_MAX);

    printf("long:      %zu bajtow, zakres %ld..%ld\n",
           sizeof(long), LONG_MIN, LONG_MAX);

    printf("long long: %zu bajtow, zakres %lld..%lld\n",
           sizeof(long long), LLONG_MIN, LLONG_MAX);

    return 0;
}
```

W ten sposób program opisuje rzeczywistą implementację, zamiast powielać założenia dotyczące innej platformy.

---

## 10. Układ danych a systemy embedded

Rozmiar i wyrównanie mają szczególne znaczenie w oprogramowaniu mikrokontrolerów.

### 10.1. Ograniczona pamięć RAM

Jeśli mikrokontroler ma niewielką ilość RAM, padding może mieć zauważalny wpływ na zużycie pamięci.

Przykładowo tablica tysiąca struktur, z których każda ma kilka bajtów paddingu, może zużywać znacznie więcej RAM niż wynikałoby z prostego dodania rozmiarów pól.

Warto analizować:

- rozmiar pojedynczej struktury;
- liczbę elementów tablicy;
- wyrównanie;
- padding;
- wymagania DMA;
- koszty dostępu do danych.

### 10.2. Rejestry sprzętowe

W kodzie MCU często spotyka się wskaźniki do rejestrów:

```c
#include <stdint.h>

#define GPIO_STATUS (*(volatile uint32_t *)0x40020010u)
```

Ten przykład jest ilustracyjny. Adres i typ rejestru muszą pochodzić z dokumentacji konkretnego układu.

Przy rejestrach sprzętowych ważne są:

- szerokość rejestru;
- wymagane wyrównanie adresu;
- dozwolona szerokość dostępu;
- semantyka odczytu i zapisu;
- bity tylko do odczytu lub tylko do zapisu;
- skutki uboczne odczytu;
- wymagania dotyczące `volatile` i barier pamięci.

Samo użycie `uint32_t` nie gwarantuje, że każdy dostęp będzie poprawny dla konkretnego rejestru. Typ musi być zgodny z dokumentacją sprzętu i wymaganiami kompilatora.

### 10.3. Struktury mapujące rejestry

Czasami biblioteki producenta opisują blok rejestrów za pomocą struktur. Takie rozwiązanie wymaga kontroli układu danych.

```c
#include <stddef.h>
#include <stdint.h>

typedef struct {
    volatile uint32_t CONTROL;
    volatile uint32_t STATUS;
    volatile uint32_t DATA;
} DeviceRegisters;
```

Jeżeli dokumentacja producenta mówi, że rejestry znajdują się pod określonymi przesunięciami, należy zweryfikować je przez `offsetof`:

```c
_Static_assert(offsetof(DeviceRegisters, CONTROL) == 0,
               "Nieprawidlowe przesuniecie CONTROL");

_Static_assert(offsetof(DeviceRegisters, STATUS) == 4,
               "Nieprawidlowe przesuniecie STATUS");

_Static_assert(offsetof(DeviceRegisters, DATA) == 8,
               "Nieprawidlowe przesuniecie DATA");
```

`_Static_assert` jest dostępny od C11. Pozwala przerwać kompilację, jeśli założenie dotyczące układu nie jest spełnione.

W prawdziwym projekcie trzeba dodatkowo uwzględnić:

- bazowy adres bloku rejestrów;
- wymagane wyrównanie;
- zarezerwowane obszary;
- szerokość dostępu;
- specyfikę kompilatora;
- dokumentację producenta.

Nie należy tworzyć mapowania rejestrów wyłącznie na podstawie przypuszczeń.

### 10.4. Pamięć trwała i format pliku

Zapisanie struktury bezpośrednio do Flash lub pliku:

```c
fwrite(&record, sizeof record, 1, file);
```

zapisuje reprezentację obiektu danej implementacji, a nie automatycznie przenośny format danych.

Problemem mogą być:

- padding;
- kolejność bajtów;
- rozmiary typów;
- reprezentacja liczb zmiennoprzecinkowych;
- zmiany układu po aktualizacji firmware;
- zmiany ABI między wersjami;
- różnice kompilatorów.

Dla trwałego formatu danych lepiej zdefiniować jawny układ bajtów, wersję formatu i sposób kodowania każdego pola.

### 10.5. Bufory i wyrównanie

Przykład bufora:

```c
#include <stdalign.h>
#include <stdint.h>

alignas(16) uint8_t receive_buffer[128];
```

Wyrównanie może być przydatne, jeśli wymagają go instrukcje procesora, kontroler DMA lub biblioteka kryptograficzna.

Nie zakładaj jednak, że `alignas(16)` rozwiązuje wszystkie wymagania platformy. Może być konieczne umieszczenie obiektu w określonej sekcji pamięci za pomocą rozszerzenia kompilatora lub skryptu linkera.

---

## 11. Jak diagnozować rozmiary i wyrównanie?

Zamiast zgadywać, przygotuj mały program diagnostyczny.

```c
#include <limits.h>
#include <stddef.h>
#include <stdalign.h>
#include <stdio.h>

struct Diagnostic {
    char tag;
    int counter;
    double measurement;
    char state;
};

int main(void)
{
    printf("CHAR_BIT = %d\n", CHAR_BIT);

    printf("\nRozmiary:\n");
    printf("char   = %zu\n", sizeof(char));
    printf("short  = %zu\n", sizeof(short));
    printf("int    = %zu\n", sizeof(int));
    printf("long   = %zu\n", sizeof(long));
    printf("float  = %zu\n", sizeof(float));
    printf("double = %zu\n", sizeof(double));

    printf("\nWyrownania:\n");
    printf("char   = %zu\n", alignof(char));
    printf("int    = %zu\n", alignof(int));
    printf("double = %zu\n", alignof(double));

    printf("\nStruktura Diagnostic:\n");
    printf("sizeof = %zu\n", sizeof(struct Diagnostic));
    printf("tag offset         = %zu\n",
           offsetof(struct Diagnostic, tag));
    printf("counter offset     = %zu\n",
           offsetof(struct Diagnostic, counter));
    printf("measurement offset = %zu\n",
           offsetof(struct Diagnostic, measurement));
    printf("state offset       = %zu\n",
           offsetof(struct Diagnostic, state));

    return 0;
}
```

Program wykorzystuje `alignof` z `<stdalign.h>`. Dla C11/C17 można też zapisać `_Alignof`.

Uruchom go z różnymi kompilatorami i dla różnych architektur docelowych. Porównuj wyniki, ale nie traktuj wyniku z komputera PC jako specyfikacji mikrokontrolera.

### 11.1. Przydatne opcje kompilatora

Warto włączyć ostrzeżenia:

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic -Wconversion -Wshadow diagnostic.c -o diagnostic
```

Dla Clang można użyć podobnego zestawu:

```sh
clang -std=c11 -Wall -Wextra -Wpedantic -Wconversion -Wshadow diagnostic.c -o diagnostic
```

Dostępność i znaczenie poszczególnych opcji zależą od kompilatora.

W projektach embedded sprawdzaj również dokumentację toolchaina i opcje określające architekturę oraz ABI. Samo uruchomienie programu na komputerze hosta nie opisuje automatycznie układu danych na MCU.

---

## 12. Najczęstsze błędy

### Błąd 1: założenie, że `sizeof(char)` wynosi osiem bitów

`sizeof(char)` wynosi 1 bajt C. Liczbę bitów w tym bajcie opisuje `CHAR_BIT`.

### Błąd 2: założenie, że `sizeof(int)` zawsze wynosi 4

Rozmiar `int` zależy od implementacji. Sprawdzaj `sizeof(int)` i `INT_MAX`.

### Błąd 3: używanie `%d` do wyświetlania `sizeof`

Wynik `sizeof` ma typ `size_t`. Używaj `%zu`.

### Błąd 4: liczenie rozmiaru struktury jako sumy pól

Struktura może zawierać padding pomiędzy polami i na końcu.

### Błąd 5: używanie `sizeof` na parametrze tablicowym

Parametr zadeklarowany jako tablica jest dostosowywany do wskaźnika. Przekazuj liczbę elementów osobno.

### Błąd 6: porównywanie struktur przez `memcmp`

Padding może mieć różną zawartość. Porównuj pola, a nie surową reprezentację całej struktury.

### Błąd 7: wysyłanie struktury jako protokołu

Układ struktury może zależeć od ABI, paddingu, kolejności bajtów i reprezentacji typów. Serializuj pola jawnie.

### Błąd 8: utożsamianie rozmiaru z wyrównaniem

To różne właściwości. `sizeof` odpowiada na pytanie o rozmiar, `_Alignof` o wymaganie wyrównania typu.

### Błąd 9: zakładanie, że wyrównanie 16 bajtów gwarantuje poprawność DMA

DMA może mieć dodatkowe wymagania dotyczące obszaru pamięci, cache, granic transferu i dostępności adresu.

### Błąd 10: traktowanie wyniku z jednej platformy jako reguły C

Wynik `sizeof` i układ struktur należy interpretować w kontekście konkretnej implementacji, ABI i opcji kompilacji.

---

## 13. Dobre praktyki

1. Używaj `sizeof` zamiast wpisywać na sztywno rozmiary obiektów.
2. Do wyświetlania `size_t` stosuj `%zu`.
3. Używaj `CHAR_BIT`, gdy liczba bitów w bajcie ma znaczenie.
4. Korzystaj z `<limits.h>` i `<float.h>` zamiast wpisywać granice typów na stałe.
5. Sprawdzaj układ struktur za pomocą `offsetof`.
6. Używaj `_Alignof` lub `alignof`, gdy wymagane jest poznanie wyrównania.
7. Stosuj `_Static_assert` do sprawdzania krytycznych założeń kompilacyjnych.
8. Nie serializuj struktur przez kopiowanie ich surowej pamięci, jeśli format nie jest ściśle związany z konkretnym ABI.
9. Nie porównuj całych struktur przez `memcmp`, jeśli mogą zawierać padding.
10. W kodzie embedded sprawdzaj wymagania DMA i rejestrów w dokumentacji konkretnego MCU.
11. Nie zakładaj, że host i target mają ten sam model danych.
12. Traktuj opcje pakowania struktur jako część kontraktu ABI.

---

## 14. Ćwiczenia

### Ćwiczenie 1 – rozmiary typów

Napisz program, który wyświetli rozmiary:

- `char`;
- `short`;
- `int`;
- `long`;
- `long long`;
- `float`;
- `double`;
- `long double`.

Nie wpisuj oczekiwanych rozmiarów na sztywno.

### Ćwiczenie 2 – liczba bitów w bajcie

Wyświetl `CHAR_BIT`. Następnie oblicz liczbę bitów zajmowanych przez obiekt typu `unsigned long`.

### Ćwiczenie 3 – tablica

Zadeklaruj tablicę 25 elementów typu `int`. Oblicz:

- rozmiar jednego elementu;
- rozmiar całej tablicy;
- liczbę elementów na podstawie `sizeof`.

### Ćwiczenie 4 – pułapka wskaźnika

Przekaż tablicę do funkcji. Wyświetl `sizeof` tablicy w `main` oraz `sizeof` parametru w funkcji. Wyjaśnij różnicę.

### Ćwiczenie 5 – granice typów

Wyświetl minimalne i maksymalne wartości `short`, `int`, `long` oraz `long long`, korzystając z `<limits.h>`.

### Ćwiczenie 6 – właściwości `double`

Wyświetl `sizeof(double)`, `DBL_MANT_DIG`, `DBL_MIN`, `DBL_MAX` i `DBL_EPSILON`. Wyjaśnij, dlaczego te wartości opisują różne właściwości.

### Ćwiczenie 7 – padding

Zdefiniuj trzy struktury zawierające pola `char`, `int` i `short`, ale w innej kolejności. Porównaj ich rozmiary i przesunięcia pól.

### Ćwiczenie 8 – `offsetof`

Dla wybranej struktury wypisz przesunięcie każdego pola. Spróbuj przewidzieć układ przed uruchomieniem programu, a następnie porównaj przewidywania z wynikiem.

### Ćwiczenie 9 – wyrównanie

Wyświetl `_Alignof` dla podstawowych typów. Porównaj wartości z ich rozmiarami. Czy zawsze są równe?

### Ćwiczenie 10 – kontrola ABI

Skompiluj program diagnostyczny dla dwóch dostępnych konfiguracji, na przykład 32-bitowej i 64-bitowej, jeśli twój toolchain je obsługuje. Porównaj `sizeof`, `alignof` i `offsetof`.

### Ćwiczenie 11 – błąd `memcmp`

Napisz funkcję porównującą dwie struktury przez `memcmp`, a następnie zastąp ją porównaniem pól. Wyjaśnij, dlaczego druga wersja jest właściwsza.

### Ćwiczenie 12 – format protokołu

Zdefiniuj strukturę zawierającą identyfikator, długość i flagi. Nie wysyłaj jej bezpośrednio. Zapisz każde pole do tablicy bajtów według jawnie ustalonego formatu.

---

## 15. Mini-projekt: diagnostyka układu pamięci

Celem projektu jest przygotowanie programu, który raportuje właściwości typów i wybranych struktur. Program ma być możliwy do uruchomienia na komputerze hosta oraz, po dostosowaniu środowiska wejścia/wyjścia, na platformie embedded.

### Wymagania

Program powinien:

1. wypisać `CHAR_BIT`;
2. wypisać rozmiary podstawowych typów;
3. wypisać wyrównania wybranych typów;
4. wypisać zakresy typów całkowitych;
5. wypisać wybrane właściwości `float` i `double`;
6. zdefiniować co najmniej dwie struktury o różnej kolejności pól;
7. wypisać rozmiary tych struktur;
8. wypisać przesunięcia pól za pomocą `offsetof`;
9. sprawdzić wybrane założenia przez `_Static_assert`.

### Przykładowy kod

```c
#include <float.h>
#include <limits.h>
#include <stddef.h>
#include <stdalign.h>
#include <stdio.h>

struct LayoutA {
    char kind;
    int value;
    short status;
};

struct LayoutB {
    int value;
    short status;
    char kind;
};

_Static_assert(sizeof(char) == 1,
               "sizeof(char) musi wynosic 1");

int main(void)
{
    printf("=== Model pamieci ===\n");
    printf("CHAR_BIT: %d\n", CHAR_BIT);

    printf("\n=== Typy calkowite ===\n");
    printf("char:      size=%zu align=%zu\n",
           sizeof(char), alignof(char));
    printf("short:     size=%zu align=%zu\n",
           sizeof(short), alignof(short));
    printf("int:       size=%zu align=%zu\n",
           sizeof(int), alignof(int));
    printf("long:      size=%zu align=%zu\n",
           sizeof(long), alignof(long));
    printf("long long: size=%zu align=%zu\n",
           sizeof(long long), alignof(long long));

    printf("\n=== Typy zmiennoprzecinkowe ===\n");
    printf("float:  size=%zu mantissa=%d\n",
           sizeof(float), FLT_MANT_DIG);
    printf("double: size=%zu mantissa=%d\n",
           sizeof(double), DBL_MANT_DIG);

    printf("\n=== Zakres int ===\n");
    printf("INT_MIN = %d\n", INT_MIN);
    printf("INT_MAX = %d\n", INT_MAX);

    printf("\n=== LayoutA ===\n");
    printf("size   = %zu\n", sizeof(struct LayoutA));
    printf("kind   = %zu\n", offsetof(struct LayoutA, kind));
    printf("value  = %zu\n", offsetof(struct LayoutA, value));
    printf("status = %zu\n", offsetof(struct LayoutA, status));

    printf("\n=== LayoutB ===\n");
    printf("size   = %zu\n", sizeof(struct LayoutB));
    printf("value  = %zu\n", offsetof(struct LayoutB, value));
    printf("status = %zu\n", offsetof(struct LayoutB, status));
    printf("kind   = %zu\n", offsetof(struct LayoutB, kind));

    return 0;
}
```

### Rozszerzenia

- Dodaj kolejne struktury i porównaj ich rozmiary.
- Dodaj strukturę z tablicą elementów i oblicz całkowity rozmiar.
- Dodaj `_Alignas` do wybranego obiektu.
- Zbuduj program dla innego ABI.
- Zapisz wyniki w raporcie i opisz, które właściwości są gwarantowane przez C, a które zależą od implementacji.

---

## 16. Pytania kontrolne

1. Co zwraca operator `sizeof`?
2. Jaki typ ma wynik operatora `sizeof`?
3. Jakiego specyfikatora formatu należy użyć do wyświetlania `size_t`?
4. Czy `sizeof(char)` może być większe niż 1?
5. Czy jeden bajt C musi mieć osiem bitów?
6. Do czego służy `CHAR_BIT`?
7. W jakim nagłówku znajdują się makra `INT_MAX` i `LONG_MIN`?
8. Do czego służy `<float.h>`?
9. Czy `sizeof` zwykłego wyrażenia musi wykonać to wyrażenie?
10. Jaki jest wyjątek związany z tablicami o zmiennej długości?
11. Dlaczego `sizeof` tablicy i `sizeof` wskaźnika mogą dawać różne wyniki?
12. Co się dzieje z parametrem tablicowym funkcji?
13. Co oznacza wyrównanie obiektu?
14. Czym różni się rozmiar od wyrównania?
15. Do czego służy `_Alignof`?
16. Do czego służy `_Alignas`?
17. Czym jest padding?
18. Dlaczego padding może występować na końcu struktury?
19. Do czego służy `offsetof`?
20. Dlaczego `memcmp` nie jest ogólnie bezpiecznym sposobem porównywania struktur?
21. Dlaczego nie należy bezrefleksyjnie wysyłać całej struktury przez sieć?
22. Czym jest ABI?
23. Jakie elementy ABI mogą wpływać na układ danych?
24. Czym różnią się modele ILP32, LP64 i LLP64?
25. Dlaczego `long` może mieć 32 bity na jednej platformie, a 64 na innej?
26. Czy `int` musi mieć 32 bity?
27. Czym różni się `int` od `int32_t`?
28. Czy `_Alignas(16)` gwarantuje, że bufor może być używany przez DMA?
29. Dlaczego struktura mapująca rejestry powinna być kontrolowana przez `offsetof` i `_Static_assert`?
30. Dlaczego wyniki programu diagnostycznego z komputera hosta nie muszą opisywać mikrokontrolera?

### Odpowiedzi

1. Rozmiar obiektu lub typu wyrażony w bajtach C.
2. `size_t`.
3. `%zu`.
4. Nie. `sizeof(char)` zawsze wynosi 1.
5. Nie. Liczbę bitów w bajcie określa `CHAR_BIT`.
6. Do określenia liczby bitów w bajcie C.
7. W `<limits.h>`.
8. Do udostępniania właściwości typów zmiennoprzecinkowych.
9. Nie, z wyjątkiem szczególnych reguł dotyczących VLA.
10. Rozmiar VLA może być obliczany w czasie wykonywania programu, a wyrażenie określające jego długość jest wtedy istotne.
11. Tablica obejmuje wszystkie elementy, a wskaźnik jest osobnym obiektem przechowującym adres.
12. Parametr zadeklarowany jako tablica jest dostosowywany do typu wskaźnikowego.
13. Jest to wymaganie dotyczące adresu, pod którym obiekt może być przechowywany.
14. Rozmiar określa zajętą przestrzeń, wyrównanie ogranicza dopuszczalny adres.
15. Do odczytania wymaganego wyrównania typu.
16. Do określenia wymaganego wyrównania deklarowanego obiektu.
17. To bajty dopełniające wstawiane w układzie obiektu.
18. Aby kolejne elementy tablicy struktur mogły spełniać wymagania wyrównania.
19. Do odczytania przesunięcia pola względem początku struktury.
20. Padding może mieć różne wartości mimo identycznych wartościach pól.
21. Ponieważ układ struktury, padding, kolejność bajtów i reprezentacje mogą zależeć od implementacji.
22. To interfejs binarny określający reguły współpracy skompilowanych modułów.
23. Między innymi rozmiary, wyrównania, układ struktur, wywoływanie funkcji i przekazywanie argumentów.
24. Różnią się szerokością typów `int`, `long` i wskaźników.
25. Rozmiar `long` jest określany przez implementację i ABI.
26. Nie.
27. `int` ma rozmiar zależny od implementacji, a `int32_t` oznacza dokładnie 32-bitowy typ ze znakiem, jeśli implementacja go udostępnia.
28. Nie. DMA może wymagać także określonego obszaru pamięci, obsługi cache i dodatkowych warunków.
29. Aby wykryć niezgodność układu z wymaganiami sprzętu już podczas kompilacji.
30. Host i MCU mogą używać innych architektur, ABI, rozmiarów typów i reguł wyrównania.

---

## 17. Podsumowanie

Najważniejsze wnioski z rozdziału:

- `sizeof` zwraca rozmiar w bajtach C, a nie bezpośrednio w bitach.
- `sizeof(char)` zawsze wynosi 1, ale `CHAR_BIT` określa liczbę bitów w tym bajcie.
- Wynik `sizeof` ma typ `size_t`; do `printf` używaj `%zu`.
- `sizeof` tablicy obejmuje całą tablicę, ale parametr tablicowy funkcji jest w praktyce wskaźnikiem.
- `<limits.h>` opisuje zakresy typów całkowitych.
- `<float.h>` opisuje właściwości typów zmiennoprzecinkowych.
- Wyrównanie określa wymagania dotyczące adresu obiektu.
- `_Alignof` odczytuje wymagane wyrównanie typu, a `_Alignas` pozwala zażądać określonego wyrównania obiektu.
- Padding może występować pomiędzy polami i na końcu struktury.
- `offsetof` pomaga sprawdzać rzeczywiste przesunięcia pól.
- Surowa reprezentacja struktury nie jest automatycznie przenośnym formatem danych.
- ABI wpływa na rozmiary, wyrównania i układ danych.
- `int` nie musi mieć 32 bitów. Właściwości typów trzeba sprawdzać na docelowej implementacji.

W programowaniu embedded nie wystarczy wiedzieć, że zmienna ma typ `int`. Trzeba wiedzieć, jak ten typ jest reprezentowany na konkretnej platformie, jakie ma wymagania wyrównania i jak jego obiekt zostanie rozmieszczony w pamięci.

To właśnie odróżnia kod, który przypadkiem działa na jednym komputerze, od kodu świadomie zaprojektowanego z myślą o konkretnej architekturze i wymaganiach przenośności.
