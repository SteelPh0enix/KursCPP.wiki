# Część #1: Zmienne

W tej części kursu opiszę zmienne.
Zmienna służy do przechowywania danych i odwoływania się do nich. Jest to najprościej mówiąc kawałek pamięci, do którego możemy się odnieść, zapisać w nim dane, lub te dane z niego odczytać. Jest to jeden z najczęściej wykorzystywanych elementów języka, oraz wiążę się z nim kilka pojęć oraz zasad ich używania. Nie jestem w stanie opisać wszystkich na raz w tej chwili, ponieważ wtedy ta część rozrosła by się do niebotycznych rozmiarów, dlatego opiszę je ogólnie, pokażę najprostsze przykłady ich wykorzystania, a ewentualne dodatkowe informacje na ich temat będą pojawiać się w trakcie kursu.

Oprócz tego w tym rozdziale przedstawię również najbardziej podstawowe koncepcje i składnię języka C++. Uznałem że nie ma sensu pisać osobnego rozdziału w celu wytłumaczenia tych rzeczy, ponieważ bardziej zrozumiale będzie wprowadzać je krok po kroku.

## Jak tworzyć zmienne

Przykładowym stworzeniem zmiennej jest poniższy zapis:

```cpp
int x;
```

W tym zapisie, tworzymy zmienną typu `int` o nazwie `x`. Szczegółem wartym zapamiętania jest to, że na końcu tego **wyrażenia** dajemy średnik `;`.
**Wyrażeniem**, ogólnie mówiąc, jest kawałek kodu wykonujący pewną czynność. Na przykład stworzenie zmiennej. Wyrażenia w języku C++ oddzielamy za pomocą średników, dlatego można (*ale niekoniecznie trzeba*) na przykład umieszczać kilka wyrażeń w jednej linijce kodu.

Każda zmienna w języku C++ - z racji, że jest to język *statycznie typowany* - musi mieć swój określony typ. W tym przypadku jest to `int`, czyli *typ całkowitoliczbowy ze znakiem*, co oznacza że zmienna tego typu może trzymać wartości liczbowe bez przecinka - na przykład `12` lub `24952`, albo `-245`. O typach powiem w kolejnej części kursu.

### Zasady nazywania zmiennych

1. **Nazwa zmiennej nie może zaczynać się od cyfry**. Nazwy w stylu `0zmienna` albo `21x` nie są dozwolone.
1. **Nazwa zmiennych może składać się jedynie ze znaków A-Z, a-z, 0-9 oraz `-` i `_`**. Nie wolno używać w nich innych znaków, na przykład spacji, ani specjalnych liter (typu `ąłęćźż`).
1. **Nazwy zmiennych są *case-sensitive***. Czyli, zmienna o nazwie ``Var`` i zmienna o nazwie ``var`` to dwie różne zmienne. Wielkość liter ma znaczenie.

### Terminologia tworzenia zmiennych

Powyższy napis nazwałem prawidłowo, lecz potocznie, *stworzeniem* zmiennej. Tak na prawdę zachodzą tu dwie rzeczy.

1. **Deklaracja zmiennej** - Deklaracja jest to wprowadzenie nowej nazwy do kodu. Mówiąc potocznie, mówimy kompilatorowi "Ej, patrz - masz tutaj nazwę `x` i będzie to zmienna typu `int`". W momencie deklaracji, kompilator wie że ta nazwa będzie *gdzieś* **zdefiniowana**.
1. **Definicja zmiennej** - To właśnie ona *tworzy* nam daną zmienną. Definiujemy tą zmienną i od tego momentu ona fizycznie istnieje w pamięci, możemy jej normalnie używać.

W większości przypadków będziemy się posługiwać terminem **definicja**, ponieważ łączy on dwie powyższe czynności. Szczegółowe różnice dotyczące deklaracji i definicji opiszę *kiedyś*, ponieważ jest to wchodzenie w szczegóły języka, których przez większość czasu nie będziemy potrzebowali. Możesz potraktować to jako ciekawostkę.

### Inicjalizacja, czyli co dalej

Zadajmy sobie pytanie - jaką wartość ma zmienna po jej stworzeniu? Odpowiedź brzmi - w przypadku zmiennych podstawowych typów, takich jak `int`, `char` albo `double` - w większości przypadków, nie wiemy. Bierze się to stąd, że taka zmienna nie ma z automatu przypisanej żadnej wartości - w procesie *definiowania* zmiennej, zostaje zarezerwowana pamięć dla niej, ale ta pamięć nie zostaje w żaden sposób nadpisana. To co tam było, nadal tam jest, a my nie jesteśmy w stanie przewidzieć jaka to będzie wartość. Jest to tak zwany **undefined behaviour**, jeden z bardziej przykrych problemów z jakimi będzie dane się nam spotkać podczas programowania w C++ie. Jak ten problem rozwiązać? Poprzez *inicjalizację* zmiennej!

Inicjalizacja to, innymi słowy, przypisanie zmiennej jej pierwszej wartości. Jak możemy zainicjalizować zmienną? Na trzy różne sposoby!

1. **Przypisanie wartości**: `int x = 10;`. Jest to chyba najpopularniejsza metoda, a na pewno najbardziej *naturalna*. Zmienną możemy oczywiście inicjalizować nie tylko wartością liczbową, ale również wartością innej zmiennej (`int x = y;`) albo funkcji (`int x = pow(2, 4);`), lub też listą inicjalizacyjną (`int x = {10};`). Ten sposób inicjalizacji nazywany jest również *inicjalizacją kopiującą* (*copy-initialization*).
1. **Bezpośrednia inicjalizacja**: `int x(10);`. W tym wypadku, inicjalizujemy zmienną bezpośrednio, za pomocą *konstruktora* typu. Na razie załóżmy że nie różni się ona od inicjalizacji kopiującej, ponieważ w praktyce zazwyczaj robi to samo, oprócz jednego przypadku - nie należy inicjalizować zmiennej z użyciem nawiasów, jeśli nic w nich nie podamy, ponieważ wtedy inicjalizacja zostanie potraktowana jako deklaracja funkcji!
1. **Bezpośrednia inicjalizacja listą**: ``int x{10};``. Ta inicjalizacja również wykorzystuje konstruktor typu, tak jak bezpośrednia inicjalizacja, ale dodatkowo sprawdza również czy typ wartości, którą inicjalizujemy naszą zmienną, jest prawidłowy - w przeciwnym wypadku, spowoduje błąd kompilacji. Ten kij ma dwa końce, ponieważ z jednej strony pozwala nam unikać dziwnych zachowań związanych z niejawnymi konwersjami typów, ale z drugiej czasami zmniejsza czytelność kodu - ponieważ musimy jawnie konwertować typy.

*Notka: powyższe sposoby opisują konstruowanie typów prostych. W przypadku typów złożonych, takich jak klasy, inicjalizacja może być niekiedy nieco bardziej skomplikowana, co opiszę w kolejnych częściach. Na razie nie masz się czym przejmować :ok_hand:*

Tak więc, warto zapamiętać sobie zasadę, że **każdą zmienną należy zainicjalizować przed jej pierwszym użyciem**. Dzięki temu, unikniemy wielu trudno wykrywalnych błędów, które na pewno będą mogły się wkraść do naszego kodu. Przykładowo, ja zazwyczaj inicjalizuję zmienne w ten sposób:

```cpp
int x{};
```

Ponieważ inicjalizacja z użyciem klamr bez argumentów automatycznie inicjalizuje mi zmienną jej wartością domyślną - w tym wypadku, jest to ``0``. Tutaj ponownie zaznaczam, że - jak opisałem to w punkcie 2. powyższej listy - ``int x();`` nie będzie inicjalizacją, tylko deklaracją funkcji - dlatego unikajmy używania tego typu inicjalizacji, dla bezpieczeństwa.

## Używanie zmiennych - odczyt i zapis

Dużo teorii za nami, teraz czas na odrobinę praktyki. Przyjmijmy następujący kod:

```cpp
#include <iostream>

int main() {
  int a{};

  std::cout << "Enter a number: ";
  std::cin >> a;

  std::cout << "You have entered " << a << '!' << std::endl;
}
```

Okej, pojawiło się nagle dużo kodu. Przeanalizujmy go, linijka po linijce.

``#include <iostream>`` - instrukcje zaczynające się od ``#`` to *dyrektywy prekompilatora*. Prekompilator to narzędzie wykorzystywane podczas kompilacji - na przykład do dołączania bibliotek do kodu, tak jak w tym przypadku. My dołączamy do naszego kodu bibliotekę ``iostream`` która zawiera narzędzia pozwalające nam między innymi na odczyt i wypisywanie tekstu z terminala.

``int main()`` - jest to deklaracja funkcji ``main``. Funkcja ``main`` to tak zwany *entry point* każdego C++'owego programu. Przy uruchomieniu go, zostaje ona automatycznie wywołana. Kod funkcji należy umieszczać w klamrach.

``int a{};`` - deklaracja naszej zmiennej.

``std::cout << "Enter a number: ";`` - to wyrażenie, ogólnie mówiąc, wrzuca nam tekst do standardowego wyjścia - zazwyczaj jest to terminal, dzięki czemu zostaje on wyświetlony.

``std::cin >> a;`` - a to wyrażenie odczytuje nam tekst ze standardowego wejścia do zmiennej ``a``.

``std::cout << "You have entered " << a << '!' << std::endl;`` - tutaj, wypisujemy komunikat ``"You have entered "``, następnie wartość zmiennej i znak ``!`` oraz *manipulator* nowej linii.

Zauważ różnicę między tekstem w ``""`` a znakiem w ``''``. W języku C++, możemy trzymać łańcuchy znaków w podwójnych apostrofach, a pojedynczy znak pomiędzy pojedynczymi. Próba umieszczenia łańcucha znaków w ``''`` skończy się błędem kompilacji.

Natomiast manipulator jest to specjalna funkcja, którą można umieścić w strumieniu. W przypadku ``std::endl``, ten manipulator umieszcza w strumieniu znak nowej linii i powoduje ``flush`` strumienia, czyli czeka z wykonaniem następnej instrukcji do momentu w którym wszystko co zostało umieszczone w strumieniu zostanie zapisane (w naszym przypadku - wyświetlone). Szybszą alternatywą jest po prostu użycie znaku nowej linii - ``'\n'`` i sugeruję używać ``std::endl`` tylko na końcu umieszczania dużej ilości danych w strumieniu, a w reszcie przypadków ``'\n'``.

``std::cin`` i ``std::cout`` to obiekty standardowego wejścia i wyjścia. Pozwalają one na interakcję programu z terminalem, tak jak to wyżej zademonstrowałem. Będziesz ich bardzo często używać podczas nauki języka.

## Stałe

Jeśli mamy zmienne, to mamy również stałe. Stałe, naprościej mówiąc, są zmiennymi które się nie zmieniają. Stałą może w naszym programie być na przykład liczba π lub e, albo dowolna inna stała matematyczna, lub jakieś stałe z wartościami konfiguracyjnymi programu. Mamy dwa sposoby na tworzenie stałych w programie - używając specyfikatora `const` lub `constexpr`.

### `const`

Specyfikator `const` (od angielskiego *constant*) mówi, że wartość danej zmiennej ma być stała. Z tego też powodu, musimy przypisać wartość od razu przy stworzeniu takiej zmiennej.

```cpp
const int x; // To zwróci nam błąd o niezainicjalizowanej stałej
const int y{10}; // To jest okej
```

Stałe mogą się pojawić praktycznie wszędzie, używanie ich bezpośrednio jako stałych wartości - tak jak to pokazałem wyżej - to tylko ułamek ich zastosowań. Używanie ich jest wskazane, jeśli jest możliwe, ponieważ im więcej mamy stałych, tym mniej mamy zmiennych - a im mniej zmiennych, tym łatwiej zarządzać kodem (mniejsze ryzyko przypadkowego nadpisania sobie wartości zmiennej, której nie chcemy zmieniać na przykład) i tym lepiej może on zostać zoptymalizowany przez kompilator.

Więcej przykładów używania specyfikatora `const` pojawi się w kolejnych rozdziałach (między innymi w roździale o funkcjach). Będę pokazywać jak pisać bezpieczny i optymalny kod z użyciem tego magicznego słówka.

### `constexpr` (od C++11)

`constexpr` (od *constant expression*) różni się trochę od `const` zarówno działaniem i przypadkami użycia. Konkretne działanie tego specyfikatora jest takie, że wszystko co jest nim oznaczone musi być możliwe do obliczenia lub użycia podczas kompilacji. Innymi słowy, to co umieścimy w stałej `constexpr` musi być możliwe do ogarnięcia przez kompilator w czasie kompilacji. Dlatego nie możemy używać tego zamiennie z `const`, ale daje nam to ciekawe możliwości optymalizacji kodu, ze względu na to że wszystko co jest *constant expression* (stałym wyrażeniem) zostaje zazwyczaj wykonane/obliczone przy kompilacji, a wynik działania takiego wyrażenia lub wartość takiej stałej jest typowo wklejany bezpośrednio do kodu w którym tego używamy.

Stałe z takim specyfikatorem muszą mieć typ prosty - takimi typami są wszystkie typy wbudowane (`int`, `bool`, `char` itp.), wskaźniki, referencje, oraz niektóre typy z biblioteki standardowej (na ten moment wiem że `std::array`, o którym będę mówił w rozdziale o tablicach, jest takim typem). Takimi typami **nie są** na przykład `std::string` oraz `std::vector`.

Jest jeszcze jedna własność `constexpr` która wynika z jego natury, mianowicie - musimy dodać specyfikator `static` do stałej `constexpr` jeśli chcemy takową mieć w klasie lub strukturze, ale o tym powiem dokładniej w rozdziale im przeznaczonym.

Jeśli chodzi o deklarację takiej stałej, to tak samo jak przy `const` - musi być od razu inicjalizowana

```cpp
constexpr int x{10};
```

## Czas życia zmiennych

Czas życia danych to dość ważna kwestia, szczególnie w języku C++, więc będę ten temat poruszał kilkukrotnie i do niego wracał. Otóż, czas życia zmiennej zależy  między innymi od *zakresu* w jakim ją stworzyliśmy, oraz specyfikatora czasu życia. W języku C++ zakresy są oznaczane klamrami `{}`.

### Zmienne globalne

Weźmy przykładowy kod:

```cpp
int x;

int main() {
  // Zrób coś, wywołaj jakąś funkcję, policz jakieś rzeczy
}
```

W powyższym kodzie, zmienna ``x`` jest globalna. Jest stworzona w zakresie *globalnym*, czyli poza wszelkimi zakresami i klamrami. Będzie ona *żyć* (istnieć) przez cały okres działania programu.
I tutaj z góry zaznaczam - jeśli nie mamy przymusu tworzenia i używania takich zmiennych, to nie róbmy tego. Jest to nie tylko marnowanie zasobów (co prawda na znikomą skalę w tym przypadku, bo jedna zmienna nie zrobi nam w tej chwili żadnej różnicy), ale również często wprowadzanie sobie zamieszania do kodu. Konkretniej, wyobraźmy sobie że chcemy z kilku miejsc odwołać się do takiej zmiennej i korzystać z tego co w niej mamy. Jeśli jest to stała, to nie będzie nam to sprawiać takiego problemu - stałe globalne są rozsądne, bo zazwyczaj są optymalizowane przez kompilator. Natomiast, mając do czynienia ze zmienną, musimy pilnować tak zwanych *wyścigów do danych* (jeśli piszemy wielowątkowo), lub pilnować żeby wartość tej zmiennej była prawidłowa (jak przypadkiem w pewnym momencie ją sobie zmodyfikujemy to może z tego wyniknąć błąd działania programu). I oczywiście, oprócz tego, musimy pilnować żeby nie wykorzystać zmiennej o tej nazwie przez przypadek po raz drugi, bo jest dostępna w każdej funkcji w naszym pliku.
Generalnie, starajmy się trzymać zmienne w miarę lokalnie. Jest to na pewno lepsza praktyka niż globalizacja.

### Zmienne lokalne

Skoro mamy zmienne globalne, to mamy też zmienne lokalne. Zmienne lokalne istnieją w jakichś zakresach określanych przez klamry (mała uwaga: przestrzenie nazw nie do końca aplikują się do tej zasady, na razie się tym nie przejmuj). Istnieją od momentu ich stworzenia, do napotkania klamry zamykające w której zostały stworzone. Istnieją one również w zakresach zagnieżdżonych w tym, w które zostały stworzone. Na przykład:

```cpp
int main() {
  y = 10; // Błąd: zmienna y nie istnieje
  int x; // Tworzymy zmienną x
  int y; // Tworzymy zmienną y

  x = 12; // OK: zmienna x istnieje
  { // Tworzymy jakiś zakres zagnieżdżony
    y = 10; // OK: zmienna y istnieje
    int z = 4; // Tworzymy zmienną z
  }

  z = 12; // Błąd: zmienna z już nie istnieje
  // x jest równe 12 a y jest równe 10 w tej chwili
}

// Tutaj nie istnieje już żadna ze zmiennych
```

Takie zakresy tworzymy typowo przy używaniu funkcji, pętli, instrukcji warunkowych, klas, praktycznie wszędzie i ciągle. Możemy nie widzieć ich na pierwszy rzut oka, ale warto pamiętać o tym kiedy takie zmienne istnieją.

### Zmienne statyczne

Mamy jeszcze jeden specyfikator czasu życia, `static`. Na razie, do momentu w którym nie zaczniemy się zajmować programowaniem obiektowym, raczej się nie przyda - więc traktuj to jako ciekawostkę, lub pomiń, bo użyję tu rzeczy których jeszcze nie opisywałem. Zmienne statyczne istnieją, podobnie jak zmienne globalne, przez cały okres działania programu. Różnią się one od zmiennych globalnych między innymi tym, że są lokalne w danej jednostce translacji (uogólniając, pliku z kodem), czyli - przykładowo - nie powodują kolizji nazw, jeśli mamy dwie zmienne statyczne nazwane tak samo w dwóch plikach, a potem je zlinkujemy ze sobą.
Dodatkowo, istnieje tylko jeden egzemplarz zmiennej statycznej. Nawet jeśli zmienna statyczna istnieje lokalnie, na przykład w jakiejś funkcji, to przy jej kolejnym wywołaniu będzie miała wartość z poprzedniego wywołania. Na przykład:

```cpp
#include <iostream>

void f(int arg) {
  static int X{10};
  if (arg > 10) {
    X = arg;
  }
  std::cout << X << ' ';
}

int main() {
  f(4);
  f(12);
  f(5);
  f(16);
  f(0);
}
```

Powyższy kod wypisze nam `10 12 12 16 16`, ponieważ zmienna `X` jest statyczna, czyli mimo tego że na pierwszy rzut oka wygląda jak lokalna, to nadal sobie istnieje w pamięci po zakończeniu wykonywania funkcji `f`. Funkcja się tylko do niej odwołuje.

Nie są to wszystkie modyfikatory czasu życia jakie mamy dostępne (bo nie ma na razie sensu opisywać ich wszystkich), a to co opisałem jest uproszczonym opisem, ale na razie wystarczającym żeby pojąć same zasady działania zmiennych.

## Podsumowanie

Oczywiście zmiennych możemy wykorzystywać na wiele innych sposobów, niż zwykły odczyt wartości z wejścia i wypisanie go. Ich możliwości będę pokazywał stopniowo. Zacznę od typów, jakie istnieją w języku C++, które opiszę w następnej części kursu.
[**Następna część - Podstawowe typy**](./%232---Podstawowe-typy)