# C – notatki teoretyczne

## Lekcja 1. Typy danych

### 1.1. Rola typu danych
Typ danych określa zakres wartości, sposób interpretacji bitów, dozwolone operacje oraz — zależnie od implementacji — ilość pamięci zajmowanej przez obiekt.

```c
int temperature = 25;
char letter = 'A';
float voltage = 3.3f;
```

### 1.2. Podstawowe typy
| Typ | Typowy rozmiar | Przykład |
|---|---:|---|
| `char` | 1 bajt | `'A'` |
| `short` | 2 bajty | `1200` |
| `int` | 4 bajty | `100000` |
| `long` | 4 lub 8 bajtów | `100000L` |
| `long long` | 8 bajtów | `100000LL` |
| `float` | 4 bajty | `3.14f` |
| `double` | 8 bajtów | `3.14159` |

Podane rozmiary są typowe, a nie uniwersalnie gwarantowane przez standard C. Zależą od implementacji, kompilatora i ABI. Operator `sizeof` zwraca rozmiar obiektu lub typu w bajtach; do wypisywania wyniku używa się specyfikatora `%zu`.

```c
#include <stdio.h>

int main(void) {
    printf("char: %zu\n", sizeof(char));
    printf("int: %zu\n", sizeof(int));
    printf("float: %zu\n", sizeof(float));
    return 0;
}
```

### 1.3. Typy signed i unsigned
- `signed` reprezentuje wartości ujemne i nieujemne.
- `unsigned` reprezentuje wyłącznie wartości nieujemne.

Dla typów 8-bitowych:
| Typ | Zakres |
|---|---:|
| `int8_t` | −128 do 127 |
| `uint8_t` | 0 do 255 |

Nagłówek `<stdint.h>` udostępnia typy o jawnie określonej szerokości, jeśli implementacja je obsługuje. Są przydatne m.in. przy obsłudze rejestrów i protokołów sprzętowych.

```c
#include <stdint.h>

int8_t temperature = -20;
uint8_t brightness = 255;
int16_t motor_speed = -1500;
uint16_t sensor_value = 4095;
int32_t counter = -100000;
uint32_t timer = 100000;
```

### 1.4. Przepełnienie
Dla typu unsigned arytmetyka jest wykonywana modulo \(2^N\), gdzie N oznacza szerokość typu. Dlatego zwiększenie `uint8_t` o 1 po osiągnięciu 255 daje 0:

```c
#include <stdint.h>
#include <stdio.h>

int main(void) {
    uint8_t value = 255;
    value++;
    printf("%u\n", (unsigned)value); // 0
    return 0;
}
```

Przepełnienie typu signed integer jest niezdefiniowanym zachowaniem (undefined behavior). Przepełnienie unsigned jest zdefiniowane przez standard C.

---

## Lekcja 2. Zmienne, zakres i czas życia

### 2.1. Deklaracja, inicjalizacja i przypisanie
- **Deklaracja** informuje kompilator o nazwie i typie obiektu.
- **Inicjalizacja** nadaje obiektowi wartość początkową podczas jego tworzenia.
- **Przypisanie** zapisuje nową wartość do już istniejącego obiektu.

```c
#include <stdint.h>

int main(void) {
    uint8_t temperature;       // deklaracja
    temperature = 25;          // przypisanie
    uint8_t humidity = 60;     // deklaracja i inicjalizacja
    return 0;
}
```

Nieinicjalizowana lokalna zmienna automatyczna ma nieokreśloną wartość. Nie wolno zakładać, że zostanie automatycznie wyzerowana.

### 2.2. Obszary pamięci programu
Typowy obraz pamięci programu może obejmować:
| Obszar | Zastosowanie |
|---|---|
| Flash / sekcja kodu | instrukcje programu i dane stałe, zależnie od platformy |
| RAM | dane używane podczas działania programu |
| Stack (stos) | m.in. obiekty automatyczne, parametry i dane sterujące wywołaniami |
| Heap (sterta) | pamięć przydzielana dynamicznie |
| `.data` | globalne i statyczne obiekty zainicjalizowane niezerową wartością |
| `.bss` | globalne i statyczne obiekty inicjalizowane zerem |

```c
#include <stdint.h>

uint32_t counter = 100; // zwykle .data
uint32_t errors;        // zwykle .bss

int main(void) {
    uint16_t temperature = 25; // zwykle obiekt automatyczny, często na stosie
    return 0;
}
```

Dokładne rozmieszczenie zależy od architektury, kompilatora, linkera i skryptu linkera. Optymalizator może przechowywać wartość w rejestrze procesora, a nie w pamięci stosu.

### 2.3. Zakres (scope)
Zakres określa, w której części kodu nazwa obiektu jest widoczna.

**Zmienna lokalna** jest widoczna w obrębie bloku, w którym ją zadeklarowano:

```c
void read_sensor(void) {
    uint16_t temperature = 250;
    temperature++;
}
```

**Zmienna globalna** jest zadeklarowana poza funkcjami. Jej widoczność w innych plikach zależy m.in. od deklaracji i specyfikatora `static`:

```c
#include <stdint.h>

uint32_t system_counter = 0;

void timer_interrupt(void) {
    system_counter++;
}

int main(void) {
    system_counter = 100;
    return 0;
}
```

**Zakres blokowy** powstaje również wewnątrz dodatkowych nawiasów klamrowych:

```c
int main(void) {
    int a = 10;
    {
        int b = 20;
        a = b;
    }
    // b nie jest już widoczne
    return 0;
}
```

### 2.4. Czas życia (storage duration)
Zakres i czas życia to różne pojęcia. Zakres opisuje widoczność nazwy w kodzie, a czas życia — okres istnienia obiektu.

| Rodzaj obiektu | Czas życia |
|---|---|
| Automatyczny lokalny | od wejścia w blok do opuszczenia bloku |
| Globalny | przez cały czas działania programu |
| Lokalny `static` | przez cały czas działania programu |
| Dynamiczny (`malloc`) | od udanej alokacji do zwolnienia przez `free` |

Lokalna zmienna `static` zachowuje wartość pomiędzy wywołaniami funkcji:

```c
#include <stdio.h>

void counter(void) {
    static int value = 0;
    value++;
    printf("%d\n", value);
}

int main(void) {
    counter(); // 1
    counter(); // 2
    counter(); // 3
    return 0;
}
```

### 2.5. Dynamiczna alokacja pamięci
Funkcje `malloc` i `free` z `<stdlib.h>` umożliwiają przydzielanie i zwalnianie pamięci podczas działania programu.

```c
#include <stdint.h>
#include <stdlib.h>

int main(void) {
    uint8_t *buffer = malloc(128);

    if (buffer == NULL) {
        return 1;
    }

    buffer[0] = 100;
    free(buffer);
    return 0;
}
```

`malloc(128)` prosi o 128 bajtów i zwraca wskaźnik do przydzielonego obszaru albo `NULL`, jeśli alokacja się nie powiedzie. Pamięć należy zwolnić dokładnie wtedy, gdy nie jest już potrzebna. W systemach embedded i czasu rzeczywistego dynamiczna alokacja bywa ograniczana ze względu na fragmentację, nieprzewidywalny czas działania, ryzyko wycieków i ograniczoną ilość RAM. Często stosuje się statyczne bufory o znanym rozmiarze.

---

## Lekcja 3. Operatory bitowe

Operatory bitowe działają na reprezentacji całkowitej wartości w bitach. W embedded są używane m.in. do konfiguracji rejestrów, GPIO, flag, przerwań i statusów urządzeń.

### 3.1. System binarny
Bit może przyjmować wartość 0 lub 1. Każda pozycja ma wagę będącą potęgą liczby 2. Dla 8 bitów wagi od bitu 0 do 7 wynoszą: 1, 2, 4, 8, 16, 32, 64, 128.

Przykład: `13` dziesiętnie to `00001101` binarnie, ponieważ \(8 + 4 + 1 = 13\).

### 3.2. AND (`&`)
Wynik bitu wynosi 1 tylko wtedy, gdy oba bity wejściowe są równe 1.

| A | B | A & B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

```c
uint8_t a = 12; // 00001100
uint8_t b = 10; // 00001010
uint8_t result = a & b; // 00001000 = 8
```

AND z maską służy m.in. do sprawdzania, czy wskazany bit jest ustawiony:

```c
if ((register_value & (1u << 3)) != 0u) {
    // Bit 3 jest ustawiony.
}
```

### 3.3. OR (`|`)
Wynik bitu wynosi 1, jeśli przynajmniej jeden z bitów wejściowych jest równy 1.

```c
uint8_t a = 12; // 00001100
uint8_t b = 10; // 00001010
uint8_t result = a | b; // 00001110 = 14
```

OR z maską ustawia wybrany bit, nie zmieniając pozostałych:

```c
register_value |= (1u << 3);
```

### 3.4. XOR (`^`)
Wynik bitu wynosi 1, gdy bity wejściowe są różne.

```c
uint8_t a = 12; // 00001100
uint8_t b = 10; // 00001010
uint8_t result = a ^ b; // 00000110 = 6
```

XOR z maską przełącza stan wybranego bitu (toggle):

```c
register_value ^= (1u << 3);
```

### 3.5. NOT (`~`)
Operator NOT odwraca wszystkie bity argumentu: 0 zmienia na 1, a 1 na 0.

```c
uint8_t value = 5;                 // 00000101
uint8_t result = (uint8_t)~value;  // 11111010 = 250
```

Przy małych typach całkowitych zachodzi promocja całkowita (integer promotion), dlatego wynik `~` może mieć szerszy typ niż operand. Jawne rzutowanie może być potrzebne przy zapisie wyniku do węższego typu.

### 3.6. Przesunięcia bitowe (`<<`, `>>`)
`<<` przesuwa bity w lewo, a `>>` w prawo. Dla wartości unsigned przesunięcie w prawo wstawia z lewej strony zera.

```c
uint8_t a = 1u << 3;  // 00001000 = 8
uint8_t b = 16u >> 2; // 00000100 = 4
```

Przesunięcie o wartość ujemną albo o liczbę bitów równą szerokości promowanego lewego argumentu lub większą powoduje niezdefiniowane zachowanie. Operacje przesunięcia na typach signed, szczególnie na wartościach ujemnych, wymagają dodatkowej ostrożności.

### 3.7. Maski i operacje na bitach
Maska to wartość, w której ustawione bity wskazują pozycje podlegające operacji. Wyrażenie `1u << n` tworzy maskę z ustawionym bitem n.

| Operacja | Wyrażenie | Działanie |
|---|---|---|
| SET | `REG |= MASK` | ustawia wskazane bity |
| CLEAR | `REG &= ~MASK` | zeruje wskazane bity |
| TOGGLE | `REG ^= MASK` | odwraca wskazane bity |
| CHECK | `(REG & MASK) != 0u` | sprawdza, czy którykolwiek wskazany bit jest ustawiony |

Przykład symulacji rejestru GPIO z trzema diodami LED:

```c
#include <stdint.h>
#include <stdio.h>

int main(void) {
    uint8_t gpio = 0;

    gpio |= (1u << 0);  // czerwona LED ON
    gpio |= (1u << 1);  // zielona LED ON
    gpio &= ~(1u << 0); // czerwona LED OFF
    gpio ^= (1u << 2);  // niebieska LED toggle

    printf("GPIO: %u\n", (unsigned)gpio); // 6
    return 0;
}
```

Przesunięcie `<<` tworzy maskę bitową; dopiero operacja, np. `|=`, ustawia wskazany bit w rejestrze. W rzeczywistym sprzęcie sposób dostępu do rejestrów zależy od dokumentacji mikrokontrolera i może wymagać użycia odpowiednich kwalifikatorów, np. `volatile`.

---

## Lekcja 4. Wskaźniki (pointers)

Wskaźnik jest obiektem przechowującym adres obiektu lub funkcji. W embedded jest używany m.in. do dostępu do rejestrów, pracy z RAM i Flash, obsługi buforów UART/SPI/I²C, tablic, struktur oraz przekazywania danych do funkcji.

### 4.1. Adres zmiennej
Każdy obiekt ma adres, pod którym można uzyskać do niego dostęp. Operator `&` pobiera adres obiektu. Specyfikator `%p` służy do wyświetlania adresu; argument należy rzutować na `void *`.

```c
#include <stdio.h>

int main(void) {
    int temperature = 25;
    printf("Value: %d\n", temperature);
    printf("Address: %p\n", (void *)&temperature);
    return 0;
}
```

Wartość adresu zależy od uruchomienia, środowiska i architektury.

### 4.2. Deklaracja wskaźnika
Wskaźnik ma typ określający typ obiektu, na który wskazuje.

```c
int temperature = 25;
int *ptr = &temperature;
```

`int` oznacza typ wskazywanego obiektu, `*` deklaruje wskaźnik, `ptr` jest nazwą wskaźnika, a `&temperature` pobiera adres zmiennej. Wskaźnik przechowuje adres, a nie samą wartość `25`.

### 4.3. Dereferencja (`*`)
Operator `*` użyty na wskaźniku odczytuje lub modyfikuje obiekt znajdujący się pod wskazywanym adresem.

```c
int temperature = 25;
int *ptr = &temperature;

int copy = *ptr; // odczyt: 25
*ptr = 30;       // zapis; temperature ma teraz wartość 30
```

Gwiazdka w deklaracji (`int *ptr`) oznacza typ wskaźnikowy, a w wyrażeniu (`*ptr`) — dereferencję.

### 4.4. Pusty wskaźnik (`NULL`)
`NULL` jest makrem reprezentującym stałą wskaźnikową null. Wskaźnik o takiej wartości nie wskazuje na żaden obiekt ani funkcję i nie wolno go dereferencjonować.

```c
int *ptr = NULL;

if (ptr == NULL) {
    // Wskaźnik nie wskazuje na obiekt.
}
```

Dereferencja pustego wskaźnika, np. `*ptr = 10`, powoduje niezdefiniowane zachowanie. Na mikrokontrolerze błędny dostęp do pamięci może doprowadzić m.in. do wyjątku procesora, takiego jak HardFault.

### 4.5. Wskaźniki i tablice
W większości wyrażeń nazwa tablicy jest konwertowana na wskaźnik do jej pierwszego elementu. Tablica nie jest jednak tym samym co wskaźnik — m.in. `sizeof(tablica)` zwraca rozmiar całej tablicy, a `sizeof(wskaźnik)` rozmiar samego wskaźnika.

```c
int numbers[4] = {10, 20, 30, 40};
int *ptr = numbers;

int first  = *ptr;       // 10
int second = *(ptr + 1); // 20
int third  = *(ptr + 2); // 30
int fourth = *(ptr + 3); // 40
```

Arytmetyka wskaźników uwzględnia rozmiar wskazywanego typu. `ptr + 1` wskazuje na następny element, a nie na adres przesunięty zawsze o jeden bajt. Arytmetyka wskaźników jest zdefiniowana w granicach tej samej tablicy oraz jeden element za jej końcem; nie wolno dereferencjonować wskaźnika „za końcem”.

### 4.6. Rozmiar wskaźnika
Rozmiar wskaźnika zależy od architektury i ABI, a nie od rozmiaru wskazywanego typu. Na typowym 64-bitowym Windowsie wskaźnik ma 8 bajtów, a `int` zwykle 4 bajty, ale należy sprawdzać to przez `sizeof`.

```c
#include <stdio.h>

int main(void) {
    int number = 100;
    int *ptr = &number;

    printf("int: %zu bytes\n", sizeof(int));
    printf("pointer: %zu bytes\n", sizeof(ptr));
    return 0;
}
```

---

## Lekcja 5. Wskaźniki zaawansowane i pamięć

### 5.1. Wskaźniki do wskaźników
Wskaźnik może przechowywać adres innego wskaźnika. Każdy dodatkowy `*` oznacza kolejny poziom pośrednictwa.

```c
int temperature = 25;
int *ptr = &temperature;
int **ptr2 = &ptr;
```

| Wyrażenie | Znaczenie |
|---|---|
| `temperature` | wartość zmiennej |
| `&temperature` | adres zmiennej |
| `ptr` | adres `temperature` |
| `*ptr` | wartość `temperature` |
| `ptr2` | adres wskaźnika `ptr` |
| `*ptr2` | wartość wskaźnika `ptr`, czyli adres `temperature` |
| `**ptr2` | wartość `temperature` |

```c
#include <stdio.h>

int main(void) {
    int temperature = 25;
    int *ptr = &temperature;
    int **ptr2 = &ptr;

    printf("temperature = %d\n", temperature);
    printf("*ptr = %d\n", *ptr);
    printf("**ptr2 = %d\n", **ptr2);

    **ptr2 = 100;
    printf("Po zmianie: %d\n", temperature);
    return 0;
}
```

### 5.2. Wskaźniki i funkcje
W języku C argumenty funkcji są przekazywane przez wartość — funkcja otrzymuje kopię argumentu. Jeśli przekażemy zwykłą zmienną, zmiana parametru nie zmieni oryginału:

```c
void change(int value) {
    value = 100;
}
```

Aby funkcja mogła zmienić oryginalny obiekt, przekazuje się jego adres:

```c
void change(int *value) {
    *value = 100;
}

int main(void) {
    int number = 10;
    change(&number);
    // number == 100
    return 0;
}
```

C nadal przekazuje argument przez wartość — kopiowany jest adres. Funkcja może zmodyfikować oryginalny obiekt przez dereferencję otrzymanego wskaźnika.

### 5.3. `const` i wskaźniki
`const` określa, czego nie wolno modyfikować przez dany zapis. Położenie `const` względem `*` ma znaczenie:

| Deklaracja | Znaczenie |
|---|---|
| `const int *ptr` | wskaźnik do stałego `int`; przez `ptr` nie można zmieniać wartości |
| `int *const ptr` | stały wskaźnik do `int`; można zmieniać wartość obiektu, ale nie adres przechowywany we wskaźniku |
| `const int *const ptr` | stały wskaźnik do stałego `int`; nie można zmieniać ani adresu, ani wartości przez ten wskaźnik |

`const` nie oznacza automatycznie, że obiekt znajduje się we Flash ani że jest niezmienny dla całego programu — ogranicza modyfikację przez dany typ dostępu.

### 5.4. Wskaźnik `void *`
`void *` jest wskaźnikiem ogólnym, który może przechowywać adres obiektu dowolnego typu. Nie można go bezpośrednio dereferencjonować, ponieważ nie określa typu ani rozmiaru obiektu. Przed dereferencją należy przekonwertować go na odpowiedni typ wskaźnikowy.

```c
int value = 42;
void *generic_ptr = &value;

int *int_ptr = generic_ptr; // konwersja z void* w C
int copy = *int_ptr;        // 42
```

Wskaźniki `void *` są używane m.in. w ogólnych interfejsach funkcji i funkcjach alokujących pamięć, takich jak `malloc`.

### 5.5. Wskaźniki do struktur
Operator `->` służy do dostępu do pola struktury przez wskaźnik. Jest równoważny zapisowi `(*ptr).field`.

```c
struct Sensor {
    int temperature;
    int humidity;
};

int main(void) {
    struct Sensor sensor = {25, 60};
    struct Sensor *ptr = &sensor;

    ptr->temperature = 30;
    ptr->humidity = 55;
    return 0;
}
```

Wskaźnik do struktury pozwala przekazywać obiekt do funkcji bez kopiowania całej struktury i umożliwia modyfikację oryginalnego obiektu, jeśli wskaźnik nie wskazuje na `const`.
