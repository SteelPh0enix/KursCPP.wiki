# Część #0: Hello, world

Ta część kursu jest poświęcona opisowi języka, oraz ustawieniu środowiska do jego nauki oraz programowania. Zawiera również krótkie FAQ dotyczące zarówno języka, jak i samego kursu.

## Krótkie FAQ na start

### Dla kogo przeznaczony jest kurs

Kurs jest przeznaczony dla osób, które zaczynają zabawę z C++em, lub też ją zaczęli i chcą się doszkolić oraz powtórzyć informacje, ewentualnie - być może - nauczyć czegoś nowego. Nie daję jednak gwarancji, że osoba nie mająca wcześniej styczności z programowaniem zrozumie ten kurs za pierwszym razem w stu procentach.

### Dla kogo jest przeznaczony C++

Zacznijmy od tego, że C++ jest jednym z trudniejszych języków, z jakimi można się spotkać - głównie ze względu na jego filozofię, polegającą na tym, że język daje nam na bardzo dużo kontroli - co wiąże się z tym, że nie jest trudno strzelić sobie w stopę. Jest to język dość ogólnego zastosowania - możemy w nim pisać wiele rzeczy na wiele różnych platform. Jeśli sami z siebie nie mamy powodu żeby uczyć się C++'a, lub też zaczynamy dopiero programowanie, sugeruję przemyśleć opcję nauki innego, prostszego języka - na przykład Pythona.
Jeśli jednak miałeś już styczność z programowaniem, lub chcesz rzucić się na głębokie wody, potrzebujesz szybkiego i wydajnego języka dającego ci dużą kontrolę nad kodem, jednocześnie pozwalającego pisać wieloparadygmatowo oraz jesteś gotowy spędzić duuużo czasu na jego naukę - ten język może być dla ciebie.

## Słowem wstępu

Tworzę ten kurs głównie ze względu na to, że brakuje w internecie porządnych kursów nowoczesnego języka C++, które byłyby przeznaczone dla szerokiej grupy odbiorców. Oczywistą alternatywą są kursy angielskie, strony z referencjami oraz książki, lecz nie każdy chce od razu wydawać pieniądze (ze względu na to, że język może mu po prostu nie przypaść do gustu), a kurs w ojczystym języku zawsze będzie trochę bardziej zrozumiały. Uprzedzam, że mimo tego że kurs jest stricte polski, mogę używać w nim terminów angielskich ponieważ są one niekiedy ładniejsze oraz bardziej zrozumiałe od polskich translacji. Jeśli nie znasz w tej chwili angielskiego na poziomie, który pozwoli ci czytać bez większych problemów – sugeruję zacząć się go uczyć (albo praktykować skillsy w używaniu Google Translate), bo większość materiałów, dokumentacji i poradników jest anglojęzyczna.

Będę starał się tłumaczyć wszystko tak łopatologicznie jak to tylko możliwe, używając dużej ilości przykładów i kodu. Jeśli uważasz że coś pominąłem, niejasno wytłumaczyłem, lub czegoś nie rozumiesz – [skontaktuj się ze mną](https:/fb.com/steelph0enix), chętnie pomogę i ewentualnie poprawię kurs.

## O formie kursu

Kurs postaram się prowadzić w dość dowolnej i luźnej formie – taka wydaje mi się najbardziej stosowna dla większości osób. Będę starał się tłumaczyć zagadnienia tak szeroko, jak to możliwe – oczywiście w granicach rozsądku, używając terminologii programistycznej, lecz dla rzeczy które mogą nie być do końca zrozumiałe na pierwszy rzut oka będę starał się również dopisywać uproszczenia. Mogę też nawiązywać do rzeczy, które niekoniecznie są ściśle związane z tematem danej części kursu, niemniej jednak warto wiedzieć w momencie czytania jej, o co z nimi chodzi – przynajmniej pobieżnie. Takiego typu informacje będę umieszczał w osobnych mini-akapitach, lub spoilerach, a w przypadku rzeczy których opisy w momencie czytania mogą nie być w pełni zrozumiałe, będę wstawiał opis *tl;dr*, który w jednym zdaniu powie o sensie istnienia lub użycia danego elementu języka. Do każdej części kursu postaram się dodawać ćwiczenia, które pomogą utrwalić wiedzę z danej części, oraz części poprzednich. Przykłady kodu oraz ćwiczenia będą umieszczanie (ze względu na wygodę i walory wizualne) jako Gisty.

## Opis języka

Zakładam, że jeśli czytasz ten kurs, chcesz się nauczyć nie tylko samego języka, lecz również programowania. Jednak, żeby programować trzeba znać język w jakim piszemy kod. C++ jest językiem stworzonym w latach 80 przez Bjarne’a Strostrupa, jako obiektowy następca języka C. Język żyje po dziś dzień, nadal rozwijany – wprowadzane są coraz to nowsze standardy, dające więcej możliwości i aktualizujące język. Najnowszym standardem jest C++17, aktualnie jest on w stanie finalizacji standardu (od marca 2017 roku, został zatwierdzony około września). Z racji tego, że kompilatorów języka jest kilka, standaryzacja pozwala na zachowanie spójności między nimi – jeśli piszemy kod na jeden kompilator, to na 99% będziemy w stanie go skompilować na innym, chyba ze korzystamy z featuresów dostępnych wyłącznie na danym kompilatorze.

Z głównych cech C++’a chciałbym wyróżnić:

* **Wieloparadygmatowość**: paradygmat to pewien wzorzec programowania jakim się posługujemy pisząc kod. C++ obsługuje kilka paradygmatów, takich jak na przykład programowanie strukturalne, obiektowe czy też generyczne (o czym powiem później), co pozwala nam uzyskać swobodę w pisaniu kodu.

* **Kompilowalność bezpośrednio do kodu maszynowego**: Innymi słowy, żeby uruchomić program, musimy go przepuścić przez kompilator który nam przetłumaczy kod z języka C++ na język komputera, co pozwala na uruchomienie go. Wiąże się to też z tym, że C++ jest dość wydajny – nie mamy tutaj żadnych pośredników, pokroju interpreterów *(co występuje w językach interpretowanych)*, ani wirtualnych maszyn *(które występują w językach typu C# i Java)*, z drugiej strony jednak mamy troszkę ostrzejsze zasady pisania kodu i nieco mniejszą elastyczność.

* **Statyczne typowanie**: Temat ten rozwinę w następnej części kursu, ale teraz warto o tym wspomnieć – statyczne typowanie oznacza że wszystko w C++ (zmienne, obiekty) musi mieć swój określony z góry typ – czyli podczas pisania kodu musimy określić że ta zmienna trzyma w sobie liczby, ta tekst, a ta wartości logiczne i nie można tego potem zmienić. Innym rodzajem typowania, występującym na przykład w Pythonie jest typowanie dynamiczne – tworzymy zmienną, ustawiamy jej wartość, i automatycznie jest ustawiany jej typ. Przy zmianie wartości typ może się zmienić. Z jednej strony to wygodne, a z drugiej może prowadzić do nieprzewidzianych konsekwencji i troszkę zmniejsza wydajność. Co prawda, od C++11 można nieco nagiąć zasady statycznego typowania, ale nadal jest ono statyczne na poziomie kompilacji. Ale – o tym później.

* **Wysokopoziomowość**: C++ to język wysokiego poziomu – oznacza to, że jego składnia jest stosunkowo prosta dla programisty, posługujemy się głównie słówkami w języku angielskim i nie musimy się martwić o bezpośrednią obsługę sprzętu (chyba że koniecznie chcemy, architektura C++’a daje nam możliwość ingerencji w fizyczny sprzęt do pewnego stopnia!) kompilator robi niskopoziomową robotę za nas.

* **Wieloplatformowość**: Sam język *(włącznie z biblioteką standardową)* jest wieloplatformowy. Oznacza to, że dopóki nie używamy bibliotek, które są zależne od systemu, nasz kod powinien bezproblemowo wykonać się na dowolnej platformie *(Windowsie, Linuxie, iOSie, Androidzie, Arduino, itd.)* oraz architekturze *(i386, amd64, AVR, i686, armv6/7/8, itd.)*, o ile istnieje pod nią kompilator naszego języka. Można śmiało stwierdzić że C++ jest jednym z najbardziej wieloplatformowych języków jaki istnieją (razem z C).

## Wybór środowiska

Okej, znamy zarys języka, teraz potrzebujemy miejsca w którym będziemy mogli wygodnie tworzyć nas kod, oraz go uruchamiać. Najwygodniejszym narzędziem będzie **IDE** *(Integrated Development Environment)* – narzędzie, które typowo zawiera w sobie edytor kodu, wsparcie dla kompilatora i systemu budowania *(build system)*, oraz debugera i ewentualnych wtyczek, ułatwiających integrację środowiska z zewnętrznymi narzędziami. Poniżej przedstawię i opiszę krótko kilka darmowych środowisk, które mogą cię zainteresować

### Code::Blocks

Code::Blocks jest sympatycznym, multiplatformowym IDE, dobrym dla początkujących. Wygląda nieco topornie, ale jest prosty w obsłudze i działa out-of-the-box. Bardzo popularny wybór wśród początkujących.

*Uwaga: Jeśli chcesz z niego skorzystać, upewnij się że pobierasz wersję z MinGW, ponieważ jeśli pobierzesz czystą i nie masz na komputerze żadnego kompilatora, nie będziesz mógł niczego skompilować*
![alt-text](./codeblocks_with_compiler.png "Wybór prawidłowej wersji Code::Blocks")

#### Zalety

* **Wieloplatformowe oraz open-source** – działa na Windowsie, Linuxie oraz iOSie, jeśli nie ma go na nasz system/dystrybucję można go bez problemu skompilować.

* **Proste w użyciu** – nie ma zbędnych fajerwerków, działa od razu po instalacji, konfiguracja projektów i kompilatora jest uproszczona do granic możliwości.

* **Posiada szablony projektów dla wielu bibliotek** – jeśli kiedyś zechcemy tworzyć coś, wykorzystując zewnętrzne biblioteki to Code::Blocks ułatwia konfigurację projektu pod daną bibliotekę, poprzez szablony. Niestety, niektóre są już przestarzałe, dlatego warto tak czy inaczej zajrzeć do dokumentacji danej biblioteki przed rozpoczęciem pracy z nią.

* **Wsparcie dla wtyczek** – jeśli nie mamy jakiejś funkcjonalności, zawsze możemy poszukać wtyczki która nam tą funkcjonalność zaoferuje.

#### Wady

* **Toporny wygląd** – Wygląd, oraz standardowe ułożenie toolbarów, zakładek i okienek pozostawia trochę do życzenia i nie daje nam maksymalnego pola pracy, ale zawsze można to przekonfigurować.

* **Brak wbudowanego ciemnego motywu** – ciemny motyw to dar z niebios, który powoduje że oczy męczą się znacznie mniej podczas programowania. Niestety, Code::Blocks o nim nie słyszał, i żeby mieć ciemny motyw trzeba trochę pobawić się z konfiguracją