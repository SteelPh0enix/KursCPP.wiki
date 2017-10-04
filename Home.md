# Kurs C++

Witaj na moim GitHubie. W wiki tego repozytorium będę zamieszczał kolejne rozdziały mojego kursu, jak i również losowe artykuły na temat różnych aspektów tego języka oraz biblioteki standardowej, pisane w tak zwanym międzyczasie. Poniżej znajdziesz listę z rozdziałami kursu, oraz pojedynczymi artykułami. W [repozytorium](https://github.com/SteelPh0enix/KursCPP) znajdziesz kod do poszczególnych części kursu oraz artykułów.
*Jeśli któraś część kursu nie ma wersji PDF lub linku, to znaczy że nie istnieje lub jest nieukończona.*
*Poniższy spis treści może ulec zmianie.*

## Kurs języka C++ - podstawy

[Część 0: Hello, world!](./%230---Hello,-world!) [**(PDF)**](../blob/master/PDF/Kurs%20C%2B%2B%20%230%20-%20Hello%2C%20world!.pdf) - Opis języka C++ oraz prezentacja kilka środowisk programistycznych, których możesz używać do pisania kodu.

[Część 1: Zmienne](./%231---Zmienne) - Opis pojęcia zmiennej, oraz przykładowe zastosowania.

Część 2: Podstawowe typy - Lista podstawowych typów, jakie oferuje standard języka.

Część 3: Operatory arytmetyczne - Lista operatorów arytmetycznych, wraz z przykładami ich użycia

Część 4: Operatory logiczne - Lista operatorów logicznych, wraz z przykładami ich użycia

Część 5: Instrukcje warunkowe - Opis instrukcji warunkowych `if` oraz `switch`.

Część 6: Pętle - Opis podstawowych pętli: `while`, `do` i `for`.

Część 7: Funkcje - Podstawowe informacje na temat funkcji, oraz przykłady ich zastosowania

Część 8: Tablice statyczne - Informacje na temat statycznych tablic w języku C++.

Część 9: Wskaźniki oraz referencje - Dłuższy rozdział, dotyczący wskaźników oraz referencji. Wyjaśnienie ich działania, przykładowe wykorzystanie oraz wady i zalety ich używania.

Część 10: Dynamiczne zarządanie pamięcią - Kontynuacja poprzedniego rozdziału, tym razem opis dynamicznego zarządzania pamięcią z użyciem operatorów `new`/`delete`, oraz niebezpieczeństwa z tym związane.

## Biblioteka standardowa C++[†](#Adnotacje)

### Łańcuchy znaków

`std::string` - Typ łańcucha znaków typu `char`

`std::to_string` - Funkcja konwertująca typ liczbowy na `std::string`

Konwersja `std::string` na typ liczbowy - Lista i opis funkcji przeznaczonych do konwersji z `std::string` do typu liczbowego

### Strumienie

`std::fstream` - Strumień I/O dla plików

`std::stringstream` - Strumień I/O dla `string`ów

`std::iostream` - Bazowa klasa dla strumieni I/O

Manipulatory - Opis manipulatorów dla strumieni

### Kontenery

`std::array` - Tablica statyczna

`std::vector` - Tablica dynamiczna

`std::deque` - Podwójnie zakończona kolejka

`std::forward_list` - Pojedynczo linkowana lista

`std::list` - Linkowana lista

`std::set`/`std::unordered_set` - Posortowany/nieposortowany zbiór unikalnych wartości

`std::map`/`std::unordered_map` - Posortowany/nieposortowany zbiór elementów klucz-wartość z unikalnym kluczem

`std::multiset`/`std::unordeded_set` - Posortowany/nieposortowany Zbiór wartości

`std::multimap`/`std::unordered_multimap` - Posortowany/nieposortowany zbiór elementów klucz-wartość

`std::stack` - Adaptacja stosu

`std::queue` - Adaptacja kolejki

`std::priority_queue` - Adaptacja priorytetowej kolejki

### Narzędzia

`std::initializer_list` - Lista inicjalizacyjna

`std::tuple` - Krotka, zbiór wartości różnych typów

`std::swap` - Zamienia wartości dwóch obiektów

`std::move` - Uzyskuje prawostronną referencję

`std::hash` - Funkcja hashująca

### Dynamiczne zarządzanie pamięcią

`std::unique_ptr` - Smart pointer dla obiektu z pojedynczym właścicielem

`std::shared_ptr` - Smart pointer dla obiektu z wieloma właścicielami

`std::weak_ptr` - Słaby wskaźnik do obiektu

### Wyjątki

`std::exception` - Bazowa klasa dla wyjątku

`std::terminate` - Funkcja wywoływana w momencie wystąpienia nieobsłużonego wyjątku, lub w celu zamknięcia programu

### Zarządzanie czasem

Biblioteka `<chrono>` - Biblioteka do obsługi czasu

Biblioteka `<ctime>` - Biblioteka języka C do obsługi czasu

### Pseudolosowe liczby

Biblioteka `<random>` - Generowanie liczb pseudolosowych

## Artykuły

[Dlaczego `using namespace` to zła praktyka?](./Dlaczego-using-namespace-jest-złe) [**(PDF)**](../blob/master/PDF/Dlaczego%20%60using%20namespace%60%20jest%20złą%20praktyką.pdf)

## Adnotacje

† Akapit to lista - artykuły na temat poszczególnych jej elementów mogą się pojawić, ale raczej "na żądanie", lub jeśli będzie taka potrzeba. Domyślnie, linki będą prowadzić do zewnętrznego serwisu (na przykład referencji języka). Jeśli pojawi się wersja PDF, to znaczy że dany artykuł istnieje na tej wiki. Kolejność jest czysto losowa. Lista może być niepełna (np. może zawierać tylko część funkcji z danej biblioteki, ze względu na to że nie jestem jeszcze w stanie potencjalnie opisać ich wszystkich)