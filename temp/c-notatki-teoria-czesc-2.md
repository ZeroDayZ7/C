# C – notatki teoretyczne, część 2

Kontynuacja materiału z pliku `c-notatki-teoria.md`. Ta część obejmuje lekcje 6–10 i rozwija podstawy języka C z naciskiem na programowanie embedded.

---

## Lekcja 6. Struktury (`struct`)

### 6.1. Czym jest struktura?

Struktura grupuje kilka pól, które mogą mieć różne typy, w jeden obiekt. Pozwala reprezentować dane opisujące jeden element systemu, np. czujnik, silnik, pakiet komunikacyjny lub konfigurację urządzenia.

```c
struct Sensor {
    int temperature;
    int humidity;
    unsigned int status;
};
```

`struct Sensor` jest typem strukturalnym, a `temperature`, `humidity` i `status` są jego polami.

### 6.2. Deklarowanie i inicjalizowanie struktury

Obiekt struktury można utworzyć tak samo jak zmienną innego typu. Wartości pól można podać podczas inicjalizacji:

```c
struct Sensor sensor = {
    .temperature = 25,
    .humidity = 60,
    .status = 1
};
```

Inicjalizatory oznaczone nazwami pól (`.temperature`) są czytelniejsze i mniej podatne na pomyłki niż inicjalizacja pozycyjna. Pola pominięte w inicjalizatorze są inicjalizowane zerem.

### 6.3. Dostęp do pól – operator kropki

Operator `.` umożliwia odczyt lub modyfikację pola bezpośrednio przez obiekt struktury:

```c
sensor.temperature = 28;
sensor.humidity = 55;

int current_temperature = sensor.temperature;
```

Każde pole zachowuje własny typ. Kompilator kontroluje zgodność typów przy przypisywaniu wartości do pól.

### 6.4. Wskaźniki do struktur – operator `->`

Jeżeli dysponujemy wskaźnikiem do struktury, do pól można dostać się przez operator `->`:

```c
struct Sensor sensor = {
    .temperature = 25,
    .humidity = 60,
    .status = 1
};

struct Sensor *ptr = &sensor;

ptr->temperature = 30;
ptr->status = 0;
```

Zapis `ptr->temperature` jest równoważny `(*ptr).temperature`. Nawiasy są konieczne, ponieważ operator `.` ma wyższy priorytet niż operator dereferencji `*`.

### 6.5. Przekazywanie struktur do funkcji

Struktura przekazana jako zwykły argument funkcji jest kopiowana. Modyfikacja parametru nie zmienia wtedy oryginalnego obiektu:

```c
void reset_sensor(struct Sensor sensor) {
    sensor.temperature = 0;
}
```

Aby uniknąć kopiowania i umożliwić modyfikację oryginału, można przekazać wskaźnik:

```c
void reset_sensor(struct Sensor *sensor) {
    if (sensor != NULL) {
        sensor->temperature = 0;
        sensor->humidity = 0;
        sensor->status = 0;
    }
}
```

Jeżeli funkcja ma tylko odczytywać strukturę, warto użyć wskaźnika do `const`:

```c
int get_temperature(const struct Sensor *sensor) {
    return sensor->temperature;
}
```

`const struct Sensor *` chroni pola przed modyfikacją przez ten wskaźnik.

### 6.6. Rozmiar struktury i padding

Rozmiar struktury nie musi być równy sumie rozmiarów jej pól. Kompilator może dodawać bajty wypełnienia (*padding*), aby pola były odpowiednio wyrównane w pamięci.

```c
#include <stdio.h>

struct Example {
    char state;
    int value;
};

int main(void) {
    printf("%zu\n", sizeof(struct Example));
    return 0;
}
```

Dokładny wynik zależy od implementacji, ABI i reguł wyrównania. Nie należy zakładać, że układ struktury w pamięci jest identyczny na każdej platformie.

W systemach embedded układ struktur ma znaczenie przy mapowaniu rejestrów i interpretowaniu danych protokołów. W takich zastosowaniach trzeba opierać się na dokumentacji kompilatora i mikrokontrolera, a nie na założeniu, że kompilator nie doda paddingu.

---

## Lekcja 7. `enum`, `typedef` i `union`

### 7.1. Typ wyliczeniowy (`enum`)

`enum` definiuje zestaw nazwanych stałych całkowitych. Zamiast używać nieczytelnych wartości liczbowych, można nadać stanom lub trybom opisowe nazwy.

```c
enum MotorState {
    MOTOR_STOPPED,
    MOTOR_STARTING,
    MOTOR_RUNNING,
    MOTOR_ERROR
};
```

Jeśli wartości nie zostaną podane jawnie, pierwsza stała ma wartość `0`, a kolejne są zwiększane o jeden.

Można również przypisać wartości samodzielnie:

```c
enum ErrorCode {
    ERROR_NONE = 0,
    ERROR_SENSOR = 10,
    ERROR_TIMEOUT = 20,
    ERROR_COMMUNICATION = 30
};
```

Typy wyliczeniowe są przydatne do reprezentowania stanów maszyny, trybów pracy, kodów błędów i wyników operacji.

```c
enum MotorState state = MOTOR_STOPPED;

if (state == MOTOR_ERROR) {
    // Obsługa błędu silnika.
}
```

W C typ wyliczeniowy jest typem całkowitym, ale konkretna reprezentacja i rozmiar mogą zależeć od implementacji oraz opcji kompilatora. Nie należy bez sprawdzenia traktować `enum` jako gwarantowanego typu o określonej szerokości.

### 7.2. Alias typu (`typedef`)

`typedef` nadaje istniejącemu typowi dodatkową nazwę. Nie tworzy nowego, odrębnego typu — tworzy alias.

```c
typedef unsigned int uint;

uint counter = 100;
```

Często używa się go razem ze strukturami:

```c
typedef struct {
    int temperature;
    int humidity;
} Sensor;

Sensor sensor = {
    .temperature = 25,
    .humidity = 60
};
```

Dzięki aliasowi nie trzeba za każdym razem pisać `struct Sensor`. Nazwa `Sensor` jest aliasem typu strukturalnego.

`typedef` jest również używany do tworzenia nazw typów zależnych od platformy lub interfejsu. W przypadku typów o określonej szerokości należy preferować standardowe definicje z `<stdint.h>`, np. `uint32_t`.

### 7.3. Unia (`union`)

Unia przypomina strukturę, ale jej pola współdzielą ten sam obszar pamięci. W danej chwili zapis jednego pola może zastąpić reprezentację przechowywaną wcześniej przez inne pole.

```c
union Data {
    uint32_t number;
    float measurement;
    uint8_t bytes[4];
};
```

Rozmiar unii jest wystarczający do przechowania jej największego pola, z uwzględnieniem wymagań wyrównania.

```c
union Data data;

data.number = 100;
data.measurement = 3.14f;
```

Po zapisaniu `data.measurement` nie należy zakładać, że `data.number` nadal przechowuje wcześniejszą wartość. Pola unii korzystają z tego samego obszaru pamięci.

### 7.4. Unia jako sposób interpretacji danych

Unie bywają używane do pracy z bajtami, formatami danych i sprzętem. Trzeba jednak pamiętać, że interpretowanie zapisu jednego pola przez odczyt innego może zależeć od reprezentacji typów i reguł języka C.

Do przenośnego kopiowania reprezentacji obiektu do tablicy bajtów można użyć `memcpy`:

```c
#include <stdint.h>
#include <string.h>

uint32_t value = 0x12345678u;
uint8_t bytes[sizeof value];

memcpy(bytes, &value, sizeof value);
```

Kolejność bajtów w tablicy zależy od *endianness* platformy. Nie należy zakładać, że każda architektura zapisuje wielobajtowe liczby w tej samej kolejności.

### 7.5. Struktura czy unia?

| Cecha | `struct` | `union` |
|---|---|---|
| Pamięć pól | Każde pole ma własne miejsce | Pola współdzielą obszar pamięci |
| Dostęp do pól | Wszystkie pola mogą przechowywać wartości jednocześnie | Zapis jednego pola nadpisuje wspólny obszar |
| Typowe zastosowanie | Rekord danych, konfiguracja, opis urządzenia | Oszczędzanie pamięci, alternatywne reprezentacje danych |

---

## Lekcja 8. Tablice, tekst i bufory

### 8.1. Tablice jednowymiarowe

Tablica przechowuje określoną liczbę elementów tego samego typu w ciągłym obszarze pamięci. Liczba elementów jest częścią typu tablicowego.

```c
#include <stdint.h>

uint16_t samples[4] = {120, 125, 118, 130};
```

Elementy są indeksowane od zera. Dla tablicy czteroelementowej poprawne indeksy to `0`, `1`, `2` i `3`.

```c
uint16_t first = samples[0];
samples[2] = 140;
```

Dostęp do elementu poza zakresem tablicy powoduje niezdefiniowane zachowanie. Język C nie wykonuje automatycznej kontroli granic tablic.

### 8.2. Rozmiar tablicy

Dla tablicy zadeklarowanej w tym samym zakresie można obliczyć liczbę elementów przez podzielenie jej całkowitego rozmiaru przez rozmiar pojedynczego elementu:

```c
#include <stddef.h>

int values[] = {10, 20, 30, 40, 50};

size_t count = sizeof values / sizeof values[0];
```

To wyrażenie działa, gdy `values` jest rzeczywistą tablicą. Po przekazaniu tablicy do funkcji parametr tablicowy jest dostosowywany do typu wskaźnikowego. Wewnątrz takiej funkcji `sizeof parameter` zwraca rozmiar wskaźnika, a nie całej tablicy.

Dlatego funkcja przyjmująca tablicę zwykle otrzymuje również jej długość:

```c
void process_samples(const uint16_t *samples, size_t count);
```

### 8.3. Tablice wielowymiarowe

Tablica dwuwymiarowa może reprezentować np. tabelę, macierz lub zestaw kanałów pomiarowych:

```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

int value = matrix[1][2]; // 6
```

Elementy są przechowywane w pamięci wierszami (*row-major order*). W przypadku tablic wielowymiarowych przekazywanych do funkcji kompilator musi znać rozmiary dalszych wymiarów, aby prawidłowo obliczać adres elementu.

```c
void process_matrix(int matrix[][3], size_t rows);
```

### 8.4. Tablice znaków i łańcuchy tekstowe

W C łańcuch znaków jest tablicą elementów `char` zakończoną znakiem null `'\0'`. Ten dodatkowy znak wskazuje koniec tekstu.

```c
char name[] = "Sensor";
```

Tablica zawiera znaki `S`, `e`, `n`, `s`, `o`, `r` oraz końcowe `'\0'`. Jej rozmiar wynosi więc 7 bajtów, jeśli `char` ma standardowy rozmiar jednego bajtu.

Tablica znaków nie musi być łańcuchem tekstowym. Jeśli nie zawiera końcowego `'\0'`, funkcje oczekujące łańcucha mogą czytać poza jej zakresem.

### 8.5. Pojemność bufora i bezpieczeństwo

Bufor to obszar pamięci przeznaczony do przechowywania danych, np. odebranych bajtów UART, pakietu sieciowego lub tekstu.

```c
char buffer[16] = {0};
```

Pojemność bufora określa maksymalną liczbę bajtów, które można w nim przechować. Dla łańcucha tekstowego trzeba uwzględnić miejsce na końcowe `'\0'`.

Zapis poza zakresem bufora może uszkodzić inne dane, spowodować awarię programu albo stworzyć podatność bezpieczeństwa. Każda operacja kopiowania i formatowania tekstu powinna uwzględniać rzeczywistą pojemność obszaru docelowego.

Przydatne funkcje biblioteki standardowej obejmują m.in. `memcpy`, `memmove`, `memset`, `strlen` i `snprintf`. Wymagają one odpowiednich nagłówków i poprawnego przekazania rozmiarów. Samo użycie funkcji bibliotecznej nie gwarantuje bezpieczeństwa, jeśli podane długości są błędne.

### 8.6. Bufory w systemach embedded

W systemach embedded tablice są często wykorzystywane jako bufory o stałym rozmiarze:

- bufor odbiorczy UART,
- bufor nadawczy SPI lub I²C,
- bufor próbek z ADC,
- bufor pakietu komunikacyjnego,
- bufor danych przekazywanych między przerwaniem a kodem głównym.

Stały rozmiar ułatwia kontrolę zużycia RAM i przewidywanie zachowania programu. Należy jednak jawnie obsługiwać sytuację, w której przychodzi więcej danych, niż bufor może pomieścić.

---

## Lekcja 9. Preprocesor, pliki nagłówkowe i moduły

### 9.1. Etap preprocesora

Przed właściwą kompilacją kod przechodzi przez preprocesor. Obsługuje on dyrektywy zaczynające się od `#`, m.in. dołączanie plików, definiowanie makr i kompilację warunkową.

Najczęściej spotykane dyrektywy:

| Dyrektywa | Zastosowanie |
|---|---|
| `#include` | dołącza zawartość pliku nagłówkowego |
| `#define` | definiuje makro |
| `#if`, `#ifdef`, `#ifndef` | steruje kompilacją warunkową |
| `#elif`, `#else`, `#endif` | tworzy pozostałe gałęzie warunkowe |
| `#undef` | usuwa definicję makra |

### 9.2. Makra

Makro obiektowe podstawia określony tekst w miejscu użycia:

```c
#define BUFFER_SIZE 128u
```

Można też definiować makra funkcyjne:

```c
#define SQUARE(x) ((x) * (x))
```

Makra są rozwijane przez preprocesor, a nie wywoływane jak zwykłe funkcje. Mogą powodować trudne do zauważenia błędy związane z priorytetem operatorów lub wielokrotną ewaluacją argumentu.

Przykładowo `SQUARE(i++)` jest niebezpieczne, ponieważ argument zostanie podstawiony w makrze więcej niż raz. Tam, gdzie to możliwe, należy preferować funkcje lub funkcje `static inline`, które zapewniają kontrolę typów i jednoznaczne reguły ewaluacji.

### 9.3. Makra warunkowe

Kompilacja warunkowa pozwala włączać kod tylko dla określonych konfiguracji:

```c
#define DEBUG_MODE 1

#if DEBUG_MODE
    #define LOG_ENABLED 1
#else
    #define LOG_ENABLED 0
#endif
```

Można również sprawdzać, czy makro zostało zdefiniowane:

```c
#ifdef DEBUG
    // Kod diagnostyczny.
#endif
```

Mechanizm ten jest często wykorzystywany do rozdzielania konfiguracji debug i release, obsługi różnych mikrokontrolerów oraz wyboru implementacji zależnej od platformy.

### 9.4. Pliki nagłówkowe (`.h`)

Plik nagłówkowy udostępnia deklaracje potrzebne innym plikom źródłowym: prototypy funkcji, definicje typów, deklaracje struktur, stałe i makra.

Przykładowy `sensor.h`:

```c
#ifndef SENSOR_H
#define SENSOR_H

#include <stdint.h>

typedef struct {
    uint16_t temperature;
    uint16_t humidity;
} SensorData;

void sensor_init(void);
uint8_t sensor_read(SensorData *data);

#endif
```

Para `#ifndef`, `#define` i `#endif` tworzy tzw. include guard. Zapobiega wielokrotnemu przetwarzaniu zawartości nagłówka w obrębie jednej jednostki translacji.

### 9.5. Pliki źródłowe (`.c`)

Plik źródłowy zawiera definicje funkcji i obiektów. Może korzystać z deklaracji udostępnionych przez nagłówek:

```c
#include "sensor.h"

void sensor_init(void) {
    // Inicjalizacja urządzenia.
}

uint8_t sensor_read(SensorData *data) {
    if (data == NULL) {
        return 0;
    }

    data->temperature = 25;
    data->humidity = 60;
    return 1;
}
```

Inny plik może dołączyć `sensor.h` i wywoływać funkcje modułu bez znajomości szczegółów jego implementacji.

### 9.6. Deklaracja, definicja i `extern`

Deklaracja informuje kompilator o istnieniu funkcji lub obiektu i jego typie. Definicja dostarcza implementację funkcji albo tworzy obiekt.

```c
/* counter.h */
#ifndef COUNTER_H
#define COUNTER_H

extern unsigned int system_counter;
void counter_increment(void);

#endif
```

```c
/* counter.c */
#include "counter.h"

unsigned int system_counter = 0;

void counter_increment(void) {
    system_counter++;
}
```

`extern` deklaruje obiekt zdefiniowany w innym miejscu. Zmienna globalna powinna mieć jedną definicję w całym programie, a deklaracje udostępnia się przez nagłówek. Umieszczanie zwykłej definicji globalnej zmiennej w nagłówku dołączanym przez wiele plików może prowadzić do błędów linkera.

### 9.7. `static` na poziomie pliku

Globalna funkcja lub zmienna zadeklarowana z `static` ma wewnętrzne powiązanie (*internal linkage*). Jest dostępna tylko w danej jednostce translacji, czyli zasadniczo w jednym pliku źródłowym po przetworzeniu jego nagłówków.

```c
static unsigned int error_count = 0;

static void update_error_count(void) {
    error_count++;
}
```

`static` na poziomie pliku pomaga ukrywać szczegóły implementacji modułu i ogranicza przypadkowe zależności między plikami.

### 9.8. Kompilacja wielu plików

Program podzielony na moduły składa się z wielu plików `.c` i odpowiadających im nagłówków. Każdy plik źródłowy jest kompilowany do osobnego pliku obiektowego, a linker łączy je w program wykonywalny.

Przykładowa komenda GCC:

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic main.c sensor.c -o app
```

Taki podział poprawia organizację kodu, umożliwia ponowne wykorzystanie modułów i oddziela publiczny interfejs od implementacji.

---

## Lekcja 10. `volatile`, rejestry sprzętowe i przerwania

### 10.1. Kwalifikator `volatile`

`volatile` informuje kompilator, że wartość obiektu może zmieniać się w sposób niewidoczny dla zwykłego przepływu programu albo że dostęp do obiektu ma znaczenie obserwowalne dla środowiska.

```c
volatile unsigned int status_register;
```

Kompilator musi uwzględnić wymagane dostępy do obiektu `volatile` i nie może traktować ich tak samo jak zwykłych dostępów do pamięci, których wynik może być bezpiecznie przechowywany lub pomijany.

Kwalifikator jest często używany przy:

- rejestrach sprzętowych,
- zmiennych współdzielonych z procedurami obsługi przerwań,
- pamięci zmienianej przez sprzęt lub inne mechanizmy poza zwykłym przepływem programu.

### 10.2. `volatile` nie jest mechanizmem synchronizacji

`volatile` nie zapewnia atomowości, blokad ani synchronizacji między wątkami. Nie gwarantuje również, że operacja złożona z kilku instrukcji będzie niepodzielna.

```c
volatile unsigned int counter = 0;

counter++;
```

Operacja `counter++` może obejmować odczyt, zwiększenie i zapis. Jeżeli inny kontekst wykonania zmodyfikuje wartość w trakcie tej sekwencji, aktualizacja może zostać utracona.

Do synchronizacji między wątkami w środowisku obsługującym model pamięci C11 służą m.in. atomiki z `<stdatomic.h>`. W systemach embedded sposób synchronizacji z przerwaniami zależy również od architektury procesora i mechanizmów dostarczonych przez platformę.

### 10.3. Rejestry memory-mapped I/O

W mikrokontrolerach rejestry peryferiów są często udostępniane pod określonymi adresami przestrzeni adresowej. Taki mechanizm nazywa się *memory-mapped I/O*.

Program może uzyskać dostęp do rejestru przez wskaźnik o odpowiednim typie:

```c
#include <stdint.h>

#define GPIO_OUTPUT (*(volatile uint32_t *)0x40020014u)
```

Wyrażenie `GPIO_OUTPUT` reprezentuje dostęp do obiektu pod wskazanym adresem. `volatile` jest istotne, ponieważ rejestr może zmieniać się pod wpływem sprzętu, a zapis lub odczyt ma rzeczywisty efekt na urządzeniu.

Powyższy adres jest wyłącznie przykładem. W prawdziwym projekcie adresy, szerokość rejestru, wymagane wyrównanie i znaczenie bitów muszą pochodzić z dokumentacji konkretnego mikrokontrolera. Nie wolno kopiować adresów między różnymi układami bez weryfikacji.

### 10.4. Ustawianie i odczytywanie bitów rejestru

Operacje bitowe z poprzednich lekcji są często wykorzystywane do konfiguracji rejestrów:

```c
#define GPIO_PIN_3 (1u << 3)

GPIO_OUTPUT |= GPIO_PIN_3;  // ustawienie bitu
GPIO_OUTPUT &= ~GPIO_PIN_3; // wyzerowanie bitu
```

Takie operacje są poprawne tylko wtedy, gdy dokumentacja danego rejestru dopuszcza odczyt i zapis w ten sposób. Niektóre rejestry mają specjalne reguły, np. zapis jedynki kasuje flagę albo zapis do osobnego rejestru ustawia lub zeruje bity. W takich przypadkach zwykłe `|=` lub `&=` może być niewłaściwe.

### 10.5. Przerwania (interrupts)

Przerwanie to mechanizm, dzięki któremu procesor może wstrzymać aktualnie wykonywany kod i obsłużyć zdarzenie wymagające reakcji. Źródłem przerwania może być np. timer, odbiornik UART, kontroler DMA lub zewnętrzny pin.

Po obsłużeniu przerwania procesor zwykle wraca do wcześniej przerwanego kodu. Szczegóły zapisu kontekstu, priorytetów i powrotu zależą od architektury oraz środowiska uruchomieniowego.

### 10.6. ISR – Interrupt Service Routine

Procedura obsługi przerwania (ISR) wykonuje kod przypisany do danego źródła przerwania. Jej deklaracja i sposób rejestracji zależą od mikrokontrolera, kompilatora i frameworka.

ISR powinna być możliwie krótka i przewidywalna. Zwykle wykonuje minimalną pracę: odczytuje status, zapisuje dane do bufora, ustawia flagę lub potwierdza obsługę zdarzenia. Dłuższe operacje lepiej wykonywać w kodzie głównym.

```c
#include <stdint.h>

volatile uint8_t data_ready = 0;
volatile uint8_t received_byte = 0;

/* Nazwa i składnia ISR zależą od platformy. */
void uart_receive_handler(void) {
    received_byte = 0x41u;
    data_ready = 1u;
}
```

Przykład pokazuje ideę przekazania informacji z ISR do kodu głównego. Nie jest to kompletna obsługa UART — rzeczywisty handler musi korzystać z rejestrów lub API konkretnego urządzenia.

### 10.7. Współdzielenie danych między ISR a kodem głównym

Jeżeli ISR i kod główny korzystają z tych samych obiektów, trzeba określić zasady dostępu. `volatile` może być potrzebne, aby kompilator wykonywał wymagane odczyty i zapisy, ale samo nie rozwiązuje wszystkich problemów współbieżności.

Należy uwzględnić:

- czy odczyt lub zapis danego typu jest atomowy na użytym procesorze,
- czy operacja może zostać przerwana w połowie,
- czy kilka pól musi być odczytanych jako spójny zestaw,
- czy dostęp wymaga krótkiego wyłączenia przerwań lub innego mechanizmu synchronizacji,
- czy bufor jest bezpiecznie współdzielony między producentem i konsumentem danych.

Szczegóły zależą od architektury i platformy. Kod obsługi przerwań powinien korzystać z mechanizmów opisanych w dokumentacji mikrokontrolera i kompilatora.

### 10.8. Polling a interrupts

| Cecha | Polling | Przerwania |
|---|---|---|
| Sposób działania | Program cyklicznie sprawdza stan | Sprzęt sygnalizuje zdarzenie |
| Obciążenie CPU | Może być wysokie przy częstym sprawdzaniu | Zwykle mniejsze przy rzadkich zdarzeniach |
| Reakcja | Zależy od częstotliwości sprawdzania | Może być szybka, zależnie od priorytetów i opóźnień |
| Złożoność | Zwykle prostszy | Wymaga kontroli współdzielonych danych i priorytetów |

Polling bywa wystarczający dla prostych lub bardzo szybkich operacji. Przerwania są przydatne, gdy procesor może wykonywać inne zadania i reagować dopiero po wystąpieniu zdarzenia.

---

## Podsumowanie części 2

Po lekcjach 6–10 znasz kolejne elementy języka C ważne w programowaniu systemowym i embedded:

- `struct` — grupowanie powiązanych danych w jeden obiekt.
- `enum`, `typedef`, `union` — nazwanie stanów, tworzenie aliasów typów i współdzielenie pamięci.
- Tablice i bufory — przechowywanie ciągów danych oraz kontrolowanie ich rozmiaru.
- Preprocesor i moduły — dzielenie programu na pliki źródłowe i nagłówkowe.
- `volatile`, rejestry i przerwania — podstawy komunikacji kodu ze sprzętem.

Wraz z pierwszą częścią materiał obejmuje lekcje 1–10. Kolejnym naturalnym krokiem jest pogłębienie tematów związanych z kompilacją, linkowaniem, mapą pamięci mikrokontrolera, UART/SPI/I²C oraz obsługą timerów i DMA.
