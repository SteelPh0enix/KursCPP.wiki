# Kurs C++

Witaj na moim GitHubie. W wiki tego repozytorium będę zamieszczał kolejne rozdziały mojego kursu, jak i również losowe artykuły na temat różnych aspektów tego języka oraz biblioteki standardowej, pisane w tak zwanym międzyczasie. Poniżej znajdziesz listę z rozdziałami kursu, oraz pojedynczymi artykułami. W [repozytorium](https://github.com/SteelPh0enix/KursCPP) znajdziesz kod do poszczególnych części kursu oraz artykułów.
*Jeśli dana część kursu nie istnieje w wersji PDF lub nie ma do niej linku, to znaczy że jeszcze nie jest napisana, lub jest nieukończona.*
*Poniższy spis treści może ulec zmianie.*

## Kurs języka C++ - podstawy

Poniższe rozdziały dotyczą absolutnych podstaw języka - składni, podstawowych wyrażeń i narzędzi.

[Część 0: Hello, world!](./%230---Hello,-world!) [**(PDF)**](../blob/master/PDF/Kurs%20C%2B%2B%20%230%20-%20Hello%2C%20world!.pdf) - Opis języka C++ oraz prezentacja kilku środowisk programistycznych, których możesz używać do pisania kodu.

[Część 1: Zmienne](./%231---Zmienne) [**(PDF)**](../blob/master/PDF/Kurs%20C%2B%2B%20%231%20-%20Zmienne.pdf)- Opis pojęcia zmiennej, oraz przykładowe zastosowania.

[Część 2: Podstawowe typy](./%232---Podstawowe-typy) [**(PDF)**](../blob/master/PDF/Kurs%20C%2B%2B%20%232%20-%20Podstawowe%20typy.pdf) - Lista podstawowych typów, jakie oferuje standard języka.

[Część 3: Operatory](./%233---Operatory) - Lista operatorów arytmetycznych oraz logicznych, wraz z przykładami ich użycia

Część 4: Instrukcje warunkowe - Opis instrukcji warunkowych `if` oraz `switch`.

Część 5: Pętle - Opis podstawowych pętli: `while`, `do` i `for`.

Część 6: Funkcje - Podstawowe informacje na temat funkcji, oraz przykłady ich zastosowania

Część 7: Tablice - O tym co to są tablice oraz jak się ich używa.

Część 8: Referencje - Czyli dość prosta droga do optymalizacji kodu

Część 9: Łańcuchy znaków - ``std::string`` - Bezbolesna obsługa tekstu

Część 10: Enumeracje - Proste narzędzie do wyliczania i nie tylko

Część 11: Rzutowania - Czyli jak zamieniać jeden typ, na drugi

Część 12: ``const`` - Bezpieczeństwo i szybkość w jednym

Podsumowanie I - Kalkulator - wykorzystując poznane do tej pory elementy języka, stworzymy kalkulator

Podsumowanie II - Kółko i krzyżyk - wykorzystując poznane elementy języka, napiszemy proste kółko i krzyżyk w konsoli

## Kurs języka C++ - poziom drugi

W tej części opiszę więcej narzędzi udostępnianych przez bibliotekę standardową, oraz nieco bardziej zaawansowane aspekty języka - między innymi podstawy OOP oraz szablonów

Część 13: Wyjątki - O obsłudze błędów słów kilka

Część 14: Struktury i klasy - Podstawy - Wprowadzenie do obiektowej zabawy

Część 15: Struktury i klasy - Dziedziczenie i wirtualność - Czyli o interfejsach oraz dziedziczeniu.

Część 16: Struktury i klasy - Przeładowywanie operatorów - Jak sprawić, żeby nasz typ zachowywał się jak typ

Część 17: Szablony - podstawy -  Potężne narzędzie zwiększające elastyczność

Część 18: Lambdy - Takie funkcje, tylko bez nazwy.

Część 19: Dynamiczne zarządzanie pamięcią - new/delete i raw pointery - Jak pisać kod, żeby strzelić sobie w kolano

Część 20: Dynamiczne zarządzanie pamięcią - smart pointery i RAII - Jak pisać kod, żeby nie strzelić sobie w kolano

Część 21: Struktury i klasy - Specjalne konstruktory oraz zasada trzech/pięciu - Czyli o tworzeniu wydajnych, bezpiecznych i działających poprawnie klas

Podsumowanie III - Swój własny vector - Wykorzystując poznane elementy języka, napiszemy własną, podstawową implementację tablicy dynamicznej

## [Biblioteka standardowa C++](http://en.cppreference.com/w/cpp/header)[†](#adnotacje)

### [Łańcuchy znaków](http://en.cppreference.com/w/cpp/header/string)

[`std::string`](http://en.cppreference.com/w/cpp/string/basic_string) - Typ łańcucha znaków typu `char`

[`std::to_string`](http://en.cppreference.com/w/cpp/string/basic_string/to_string) - Funkcja konwertująca typ liczbowy na `std::string`

[Konwersja `std::string` na typ liczbowy](http://en.cppreference.com/w/cpp/string/basic_string/stol) - Lista i opis funkcji przeznaczonych do konwersji z `std::string` do typu liczbowego

### [Strumienie I/O](http://en.cppreference.com/w/cpp/io)

[`std::fstream`](http://en.cppreference.com/w/cpp/io/basic_fstream) - Strumień I/O dla plików

[`std::stringstream`](http://en.cppreference.com/w/cpp/io/basic_stringstream) - Strumień I/O dla `string`ów

[`std::iostream`](http://en.cppreference.com/w/cpp/io/basic_iostream) - Bazowa klasa dla strumieni I/O

[Manipulatory](http://en.cppreference.com/w/cpp/io/manip) - Opis manipulatorów dla strumieni

### [Kontenery](http://en.cppreference.com/w/cpp/container)

[`std::array`](http://en.cppreference.com/w/cpp/container/array) - Tablica statyczna

[`std::vector`](http://en.cppreference.com/w/cpp/container/vector) - Tablica dynamiczna

[`std::deque`](http://en.cppreference.com/w/cpp/container/deque) - Podwójnie zakończona kolejka

[`std::forward_list`](http://en.cppreference.com/w/cpp/container/forward_list) - Pojedynczo linkowana lista

[`std::list`](http://en.cppreference.com/w/cpp/container/list) - Linkowana lista

[`std::set`](http://en.cppreference.com/w/cpp/container/set)/[`std::unordered_set`](http://en.cppreference.com/w/cpp/container/unordered_set) - Posortowany/nieposortowany zbiór unikalnych wartości

[`std::map`](http://en.cppreference.com/w/cpp/container/map)/[`std::unordered_map`](http://en.cppreference.com/w/cpp/container/unordered_map) - Posortowany/nieposortowany zbiór elementów klucz-wartość z unikalnym kluczem

[`std::multiset`](http://en.cppreference.com/w/cpp/container/multiset)/[`std::unordeded_multiset`](http://en.cppreference.com/w/cpp/container/unordered_multiset) - Posortowany/nieposortowany Zbiór wartości

[`std::multimap`](http://en.cppreference.com/w/cpp/container/multimap)/[`std::unordered_multimap`](http://en.cppreference.com/w/cpp/container/unordered_multimap) - Posortowany/nieposortowany zbiór elementów klucz-wartość

[`std::stack`](http://en.cppreference.com/w/cpp/container/stack) - Adaptacja stosu

[`std::queue`](http://en.cppreference.com/w/cpp/container/queue) - Adaptacja kolejki

[`std::priority_queue`](http://en.cppreference.com/w/cpp/container/priority_queue) - Adaptacja priorytetowej kolejki

### [Narzędzia](http://en.cppreference.com/w/cpp/utility)

[`std::initializer_list`](http://en.cppreference.com/w/cpp/utility/initializer_list) - Lista inicjalizacyjna

[`std::tuple`](http://en.cppreference.com/w/cpp/utility/tuple) - Krotka, zbiór wartości różnych typów

[`std::pair`](http://en.cppreference.com/w/cpp/utility/pair) - Para wartości tego samego typu

[`std::swap`](http://en.cppreference.com/w/cpp/algorithm/swap) - Zamienia wartości dwóch obiektów

[`std::move`](http://en.cppreference.com/w/cpp/utility/move) oraz prawostronne referencje - Uzyskuje prawostronną referencję

[`std::hash`](http://en.cppreference.com/w/cpp/utility/hash) - Funkcja hashująca

### [Dynamiczne zarządzanie pamięcią](http://en.cppreference.com/w/cpp/memory)

[`std::unique_ptr`](http://en.cppreference.com/w/cpp/memory/unique_ptr) - Smart pointer dla obiektu z pojedynczym właścicielem

[`std::shared_ptr`](http://en.cppreference.com/w/cpp/memory/shared_ptr) - Smart pointer dla obiektu z wieloma właścicielami

[`std::weak_ptr`](http://en.cppreference.com/w/cpp/memory/weak_ptr) - Słaby wskaźnik do obiektu

### [Wyjątki](http://en.cppreference.com/w/cpp/error)

[`std::exception`](http://en.cppreference.com/w/cpp/error/exception) - Bazowa klasa dla wyjątku

[`std::terminate`](http://en.cppreference.com/w/cpp/error/terminate) - Funkcja wywoływana w momencie wystąpienia nieobsłużonego wyjątku, lub w celu zamknięcia programu

### [Zarządzanie czasem](http://en.cppreference.com/w/cpp/chrono)

[Biblioteka `<chrono>`](http://en.cppreference.com/w/cpp/header/chrono) - Biblioteka do obsługi czasu

[Biblioteka `<ctime>`](http://en.cppreference.com/w/cpp/chrono/c) - Biblioteka języka C do obsługi czasu

### [Pseudolosowe liczby](http://en.cppreference.com/w/cpp/numeric/random)

[Biblioteka `<random>`](http://en.cppreference.com/w/cpp/numeric/random) - Generowanie liczb pseudolosowych

### [Współbieżność](http://en.cppreference.com/w/cpp/thread)

[`std::thread`](http://en.cppreference.com/w/cpp/thread/thread) - Wątek

[`std::sleep_for`](http://en.cppreference.com/w/cpp/thread/sleep_for) - Funkcja usypiająca wątek na dany okres

[Mutexy](http://en.cppreference.com/w/cpp/thread/mutex) i [zamki](http://en.cppreference.com/w/cpp/thread/lock_guard) - Obiekty będące w stanie zabezpieczyć wątki przed wyścigiem do danych (*data race*)

[Asynchroniczność](http://en.cppreference.com/w/cpp/thread/async) - Bezpieczniejsza alternatywa dla wątków

## Artykuły

[Dlaczego `using namespace` to zła praktyka?](./Dlaczego-using-namespace-jest-złe) [**(PDF)**](../blob/master/PDF/Dlaczego%20%60using%20namespace%60%20jest%20złą%20praktyką.pdf) - Opis niebezpieczeństw związanych z nieświadomym używaniem `using namespace`, oraz alternatywy.

[Porównanie szybkości silników generowania liczb pseudolosowych z C++11](./Porównanie-szybkości-silników-generowania-liczb-pseudolosowych-z-CPP11) [**(PDF)**](../blob/master/PDF/Porównanie%20szybkości%20silników%20generowania%20liczb%20pseudolosowych%20z%20C%2B%2B11.pdf) - Benchmark silników generowania liczb pseudolosowych z biblioteki ``<random>``, porównanie ich ze starym ``std::rand`` i przykład użycia.

O iteratorach i `range-based for` słów kilka - Korzyści płynące z używania standardowych kontenerów oraz iteratorów, oraz przykłady ich użycia

Pisanie kodu bez IDE - Jak zacząć tworzenie programów w języku C++ z użyciem kompilatora GCC/MinGW używając jedynie edytora tekstu, terminala i opcjonalnie systemu budowania.

## Adnotacje

† Poniższy spis przedstawia listę najbardziej użytecznych (według mnie) rzeczy ze standardu języka. Linki prowadzą na zewnętrzny serwis [cppreference.com](http://en.cppreference.com/), który jest chyba najsensowniejszą referencją języka C++ dostępną online.