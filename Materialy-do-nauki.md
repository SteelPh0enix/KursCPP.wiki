# Wstęp

Materiałów do nauki języka C++ jest mnóstwo, zarówno polskich, jak i anglojęzycznych. Nie jest trudno znaleźć rekomendację, czy od kolegi, czy biorąc pod lupę najpopularniejsze kursy/poradniki/książki, ale znaczna większość osób które zaczynają dopiero z programowaniem nie bierze pod uwagi jednej, bardzo ważnej rzeczy - jakości.

Jakość powinna być głównym czynnikiem (tuż obok grupy docelowej dla której dany kurs jest przeznaczony) na podstawie którego chcemy wybrać kurs. I z przykrością stwierdzam że najbardziej polecane w Polsce kursy (przez losowe osoby) mają niewiele wspólnego z jakością.

W tym artykule przedstawię moją, subiektywną charakterystykę dobrego kursu C++ w roku 2018, materiały na podstawie których warto się aktualnie uczyć języka oraz takie których należy unikać.

## Charakterystyka dobrego kursu

Tutaj należy rozdzielić temat na dwie części - materiały dla początkującego powinny być inaczej napisane, niż te przeznaczone dla osób kontynuujących naukę. Początkująca osoba musi wyrobić sobie pewien sposób myślenia, który pozwoli jej kontynuować na własną rękę. Jeśli taki efekt nie został osiągnięty po ukończeniu kursu, wtedy zawiodły materiały lub dana osoba odpowiednio się nie przyłożyła do nauki (opcjonalnie, programowanie lub dany język nie jest dla niej).

Kurs dla początkującego powinien:

- **Być napisany prostym i zrozumiałym językiem.** Osoba która nie miała wcześniej styczności z programowaniem nie zrozumie typowo programistycznych terminów
- **Przedstawiać uproszczone koncepcje, bez wprowadzania w błąd.** Łatwo jest coś uprościć, ale równie łatwo jest to zrobić do takiego stopnia, że powstałe uproszczenie wprowadza w błąd. Takich sytuacji należy zdecydowanie unikać, ponieważ znacznie ciężej jest oduczyć się czegoś błędnego i nauczyć tego ponownie, niż rozszerzać definicję danej koncepcji.
- **Nie wprowadzać rzeczy które w danym etapie kursu nie są wymagane.** Nawiązując do poprzedniego podpunktu, nie powinniśmy wprowadzać czegoś co w danej części kursu nie jest ważne, ponieważ narzut informacji może spowodować trudności w jej przyswojeniu. Lepiej przedstawić najpierw absolutne podstawy, a potem wprowadzać dodatkowe elementy.
- **Zawierać opisy i przykłady znacznie dłuższe niż definicje.** Nawiązując do pierwszego podpunktu, nie wolno oczekiwać że newbie zrozumie coś na podstawie definicji. Każda rzecz która zostaje wprowadzona powinna zostać dość wyczerpująco (i nie przesadnie, nikt nie lubi czytać o tej samej rzeczy 3 razy) wyjaśniona, żeby mieć pewność że czytelnik ją rozumie. Dodatkowe przykłady są również wyjątkowo ważne i powinny iść w parze z opisem.
- **Nie mieszać języka C z C++.** C++ w absolutnie żadnym wypadku nie powinien być traktowany jako rozszerzenie C, jedyne co ma wspólnego z nim to składnia i wsteczna kompatybilność C++'a z C (w dużym stopniu). Są to dwa diametralnie różne od siebie języki. Uczenie C (używanie praktyk z niego oraz bibliotek przeznaczonych pod ten język) w kursie poświęconym C++owi bez żadnego wspomnienia o tym dyskwalifikuje kurs z miejsca.

Powyższych podpunktów (może oprócz czwartego) nie musi spełniać kurs dla kontynuujących naukę, lub zorientowany pod specyficzne rozwiązania i elementy języka, ale zawsze jest milej jeśli jest przystosowany dla ludzi, a nie tylko dla programistów.

Dodatkowo, każdy dobry kurs powinien

- **Być jak najbardziej aktualny w momencie tworzenia go.** Moim zdaniem, wprowadzanie przestarzałych rozwiązań bez konkretnych powodów (a takie mogą się pojawić, na przykład brak wsparcia kompilatora dla danego rozwiązania w danym momencie) jest co najmniej niepoprawne. Jeśli już coś tworzymy, postarajmy się pisać o rzeczach rekomendowanych oraz stosunkowo nowych.
- **Nie wprowadzać w błąd.** Na to narażeni są głównie newbies, którzy w 99% nie będą weryfikować poprawności materiałów tylko ślepo im uwierzą. Popełnianie jawnych błędów jest złe, nie poprawianie ich po dostaniu feedbacku jest jeszcze gorsze. Kardynalne błędy merytoryczne dyskwalifikują materiały pod względem jakościowym. Rzecz jasna, każdy popełnia błędy - nie mówię tu o ekstremiźmie w postaci dyskwalifikacji na podstawie niedomówienia, literówki czy też niedopatrzenia autora. Mówię tutaj na przykład o nadmiernym upraszczaniu do momentu w którym zmieniamy sens danej rzeczy, lub rekomendowaniu przestarzałych/niepoprawnych rozwiązań. Oduczenie się niepoprawnego rozwiązania i nauczenie się go od nowa, w poprawny sposób skutecznie hamuje rozwój.
- **Być aktualizowany.** Oczywiście nie wszystko da się aktualizować, niektóre rozwiązania nie będą się zmieniać przez lata, ale jeśli piszemy coś co w pewnym momencie otrzymuje aktualizację, warto wydać poprawkę lub nową wersję materiałów z jej opisem.
- **Brać pod uwagę feedback czytających.** To jest raczej oczywiste, przykładowo jeśli ludzie nie rozumieją pewnej części, lub chcą dokładniejszego opisu, należy wziąć to pod uwagę.

## Materiały do nauki

Czas na meritum tego artykułu. Poniżej przedstawiam listę moich ulubionych materiałów dotyczących języka C++

### Książki

Książka jest najlepszym źródłem informacji, jeśli zaczynamy z programowaniem w danym języku lub potrzebujemy rozległego źródła informacji

#### Dla początkujących

- **Bjarne Strostrup - Programowanie. Teoria i praktyka z wykorzystaniem C++ *(oryginalny tytuł: Programming: Principles and Practice Using C++)*, 2 edycja (2014).** Przyznam się szczerze - akurat tej pozycji (jeszcze) nie przeczytałem (a powinienem!), ale jestem w stanie z czystym sumieniem ją polecić. Książka jednego z twórców języka C++ stanowi genialne wprowadzenie zarówno do programowania jak i samego języka, bardzo dokładnie go opisując (włącznie ze standardami C++11 oraz C++14). Nie ogranicza czytelnika do samego działania w konsoli, ponieważ zawiera kilka rozdziałów przeznaczonych bibliotece FLTK (międzyplatformowej biblioteki pozwalającej tworzyć w prosty sposób GUI). Prowadzi nas od podstaw języka, przez podstawowe biblioteki, do bardziej zaawansowanych elementów STLa (Standard Template Library) oraz algorytmów i kontenerów.

- **Bjarne Strostrup - Język C++, Kompendium Wiedzy *(oryginalny tytuł: The C++ Programming Language)*, wydanie 4 (2013).** Tą pozycję przerobiłem i absolutnie ją polecam osobom które miały wcześniej jakikolwiek kontakt z programowaniem. Jest to trochę bardziej technicznie napisana książka, która skupia się tylko i wyłącznie na samym języku stanowiąc jednocześnie jedno z najdokładniejszych źródeł wiedzy o nim. Minimalnym mankamentem jest brak opisu standardu C++14, ale nie był on tak rewolucyjny jak C++11, więc można to tej książce wybaczyć. Zawiera pełny opis języka, najważniejszych części biblioteki standardowej oraz technik i idiomów stosowanych w tym języku. Osoby które są kompletnie zielone w programowaniu nie powinny koniecznie sięgać po tą książkę jako pierwszą, ponieważ techniczny język może zniechęcić - ale jeśli ktoś taki woli, to jest to idealna pozycja.

- **Stanley Lippman, Josée Lajoie i Barbara E. Moo - C++ Primer, wydanie 5 (2012).** Niedostępna niestety w języku polskim (na tyle wykazało moje googlowanie, ale nie dam sobie ręki uciąć) gorąco polecana przez środowisko Stack Overflow książka, która *"jest bardzo szczegółowym wprowadzeniem do języka C++, która oferuje przystępne i szczegółowe wyjaśnienie wszystkiego co znajduje się w tym języku"*. Jeśli ktoś umie czytać w miarę płynnie po angielsku i nie przypadną mu do gustu powyższe pozycje, to warto po nią sięgnąć.

#### Dla kontynuujących naukę, chcących podszlifować swoje umiejętności

- **Scott Meyers - C++. 50 efektywnych sposobów na udoskonalenie Twoich programów *(oryginalny tytuł: Effective C++)* (2008).** Troszkę stara książka, która mimo swojego wieku jest nadal aktualna. Przedstawia 55 praktyk które pomogą nam tworzyć elastyczniejszy i wydajniejszy kod. Warto ją przeczytać po przerobieniu dobrego kursu podstaw.
- **Scott Meyers - Skuteczny nowoczesny C++. 42 sposoby lepszego posługiwania się językami C++11 i C++14 *(oryginalny tytuł: Effective Modern C++)* (2014).** Druga, nowsza wersja powyższej książki która skupia się na elementach nowych standardów które można zastosować żeby nasz kod był lepszy. Tak jak wyżej, polecam każdemu kto przerobił kurs podstaw języka.

Jest ogromna ilość książek które są przeznaczone pod konkretne elementy języka, ja przedstawiłem krótką listę tych najbardziej ogólnych. Pełną listę na której bazowałem można znaleźć [tutaj, w tym legendarnym wątku na StackOverflow](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list).

### Strony i kursy internetowe

Tutaj dla początkujących mam tylko jedną pozycję, pozostałe będą suplementami, referencjami oraz poradnikami dotyczącymi języka. I od razu uprzedzam - wszystkie pozycje będą po angielsku. Nie znam w tej chwili żadnego ukończonego i dobrego kursu C++ po polsku, a stron poświęconych temu językowi w jezyku polskim nie przeglądam na tyle żeby je tu świadomie polecać.

- **[LearnCpp.com](http://www.learncpp.com/).** Najlepszy darmowy i ogólnodostępny kurs języka C++ jaki w tym momencie znam. Bardzo dokładnie opisuje elementy języka oraz techniki w nim stosowane, jak również podstawy STLa. Świetna pozycja na start, żeby przekonać się czy ten język danej osobie się podoba.
- **[C++ Super-FAQ](https://isocpp.org/faq).** Bardzo dobrze napisane FAQ języka C++ które odpowiada na ogromną ilość pytań i niejasności związanych z językiem oraz dobrymi praktykami.
- **[C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md).** Prowadzone przez (między innymi) Bjarne Strostrup'a guideline'y, BARDZO szczegółowo opisujące zarówno sam język jak i wiele praktyk stosowanych w nim (lub takich, które powinno się stosować)
- **[CppCon](https://www.youtube.com/user/CppCon).** YouTube'owy kanał na którym zamieszczane są nagrania z konferencji CppCon, na której poruszane są przeróżne tematy dotyczące C++a.
- **[Bjarne Stroustrup's C++ Style and Technique FAQ](http://www.stroustrup.com/bs_faq2.html).** FAQ stworzone przez Bjarne Strostrupa dotyczące stylu języka C++ oraz technik w nim wykorzystywanych. Warto przeczytać przy migracji z innego języka.