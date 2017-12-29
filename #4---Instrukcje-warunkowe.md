# Instrukcje warunkowe

Instrukcje warunkowe są nam potrzebne do określania tego, w jaki sposób nasz program ma działać oraz reagować w zależności od sytuacji. W tej części kursu omówię instrukcje warunkowe `if` i `switch` - oraz to, kiedy ich używać.

## `if`...`else if`...`else`

Instrukcja warunkowa `if` jest najbardziej podstawową instrukcją warunkową jakiej możemy użyć. Podstawowa składnia wygląda tak:

```cpp
if (warunek) {
    instrukcje
}
```

Jeśli `warunek` jest prawdziwy (ściślej mówiąc, jeśli wartość wyrażenia w nawiasach może zostać rzutowana do wartości typu `bool` i przyjmuje wartość `true`) to `instrukcje` się wykonają, jeśli nie - to nie.

Przykładowo:

```cpp
#include <iostream>

int main() {
    int x = 10;
    if (x == 10) {
        std::cout << "x jest rowne 10!\n";
    }
}
```

W tym wypadku, jeśli wartość zmiennej `x` jest równa 10, to zostanie wypisane `x jest rowne 10!`, jeśli nie - to nic nie zostanie wypisane. **Następne kawałki kodu będą kodem który powinien znaleźć się w funkcji `main`**

*`\n` to znak nowej linii - szybszy odpowiednik `std::endl`*

*Zwróć uwagę na to, że do porównania został wykorzystany operator `==` a nie `=`*

A co, jeśli chcemy żeby coś zostało wypisane kiedy x nie jest równe 10, i tylko wtedy? Możemy rozszerzyć naszego `if`a o `else`:

```cpp
int x = 11;
if (x == 10) {
    std::cout << "x jest rowne 10!\n";
} else {
    std::cout << "x nie jest rowne 10!\n";
}
```

W tym wypadku x nie jest równe 10, więc zostanie wypisana druga wiadomość - `x nie jest rowne 10!`

Ale to nie wszystko - możemy jeszcze użyć połączenia `else if` w celu sprawdzenia innych warunków w jednej instrukcji warunkowej!

Weźmy ten przykładowy kod:

```cpp
int x = 7;
if (x < 3) {
    std::cout << "x jest mniejsze od 3!\n";
} else if (x > 5) {
    std::cout << "x jest wieksze od 5!\n";
} else {
    std::cout << "x wynosi 3, 4 albo 5\n";
}
```

W tym wypadku, wyświetli się wiadomość `x jest wieksze od 5!`. Możemy tego `if`a przetłumaczyć na pseudokod:

```text
jeśli x jest mniejsze od 3, wyświetl "x jest mniejsze od 3!"
jeśli nie, oraz jeśli x jest większe od 5, wyświetl "x jest większe od 5!"
jeśli żaden warunek nie jest spełniony, wyświetl "x wynosi 3, 4 albo 5"
```

### Dodatek: wczytywanie liczb z konsoli

Jeśli chcemy wczytać coś z konsoli, używamy do tego obiektu `std::cin`. Przykładowo, powiedzmy że chcemy przerobić naszego powyższego `if`a tak, żeby reagował na to co wpisze user

```cpp
int x{}; // {} oznacza że inicjalizujemy zmienną domyślną wartością
std::cin >> x; //wczytujemy dane do zmiennej `x`

if (x < 3) {
    std::cout << "x jest mniejsze od 3!\n";
} else if (x > 5) {
    std::cout << "x jest wieksze od 5!\n";
} else {
    std::cout << "x wynosi 3, 4 albo 5\n";
}
```

`cin` i `cout` używa się bardzo podobnie - `cin` "wrzuca" nam dane ze standardowego wejścia do zmiennych, `cout` "wyrzuca" nam dane z kodu/zmiennych do standardowego wyjścia (które zazwyczaj jest konsolą). Możemy określić tą analogię na podstawie kierunku "strzałek"

*Jeśli przeczytałeś rozdział o operatorach, to pewnie widziałeś że `>>` i `<<` to operatory przesunięcia bitowego - zgadza się, ale dla obiektów operatory mogą działać inaczej niż dla zmiennych.*

Więcej przykładów użycia wyrażenia `if` pojawi się w trakcie kursu.

### Kiedy używać instrukcji `if`

- Jeśli chcemy sprawdzić dowolny warunek i chcemy wykonać akcję na podstawie jego wartości

I w sumie tyle. To jest najogólniejsza definicja. `if` powinien być naszym podstawowym wyborem, jeśli chodzi o kontrolę działania programu.

## `switch`

`switch` jest drugą z podstawowych instrukcji warunkowych, jakie mamy do dyspozycji.
Wykonuje nam ona dany kod na podstawie wartości zmiennej **prostego typu** - czyli na przykład `int`, albo `char` (lub enumeracji, o których powiem w przyszłości).

Wygląda on następująco:

```cpp
switch (zmienna) {
    case wartosc:
        instrukcje;
        break;

    case inna_wartosc:
        inne_instrukcje;
        break;
}
```

Powyższy pseudokod działa tak - jeśli wartość zmiennej `zmienna` będzie wynosić `wartosc`, zostaną wykonane `instrukcje`. Natomiast jeśli wartość zmiennej `zmienna` będzie wynosić `inna_wartosc`, zostaną wykonane `inne_instrukcje`.

Przykładowo:

```cpp
int x = 10;

switch (x) {
    case 5:
        std::cout << "x wynosi 5\n";
        break;

    case 10:
        std::cout << "x wynosi 10\n";
        break;

    case 15:
        std::cout << "x wynosi 15\n";
        break;
}
```

W tym wypadku, kod będzie działać następująco:

```text
Jeśli wartość x będzie wynosić 5, to zostanie wyświetlone "x wynosi 5"
Jeśli wartość x będzie wynosic 10, to zostanie wyświetlone "x wynosi 10"
Jeśli wartość x będzie wynosić 15, to zostanie wyświetlone "x wynosi 15"
W każdym innym przypadku nic się nie stanie
```

Więc, w tym wypadku zostanie wyświetlone `x wynosi 10`. Proste, prawda?

Ale - do czego służy `break`?
`break` wychodzi nam ze `switch`a. Czyli, załóżmy że zapomnieliśmy o nim:

```cpp
int x = 10;

switch (x) {
    case 5:
        std::cout << "x wynosi 5\n";

    case 10:
        std::cout << "x wynosi 10\n";

    case 15:
        std::cout << "x wynosi 15\n";
}
```

Jeśli mamy włączone ostrzeżenia w kompilatorze, to przy próbie kompilacji tego kodu powinno się pojawić `warning: this statement may fall through`. Jest to jedynie ostrzeżenie, więc program się skompiluje i będzie działać. Ale niekoniecznie tak, jak oczekujemy. Mianowicie, jeśli zapomnimy o `break`u, to w momencie kiedy wykonają się instrukcje z jakiegoś case'a, `switch` na tym nie poprzestanie - będą wykonywać się instrukcje z kolejnych case'ów, po kolei, do momentu napotkania `break`a lub skończenia się `switch`a.

Czyli program wyświetli to:

```text
x wynosi 10
x wynosi 15
```

Okej, a co jeśli potrzebujemy odpowiednika `else` dla `switch`a, czyli kiedy chcemy wykonać coś kiedy żaden `case` nie będzie pasował? Mamy do tego `default`.

```cpp
int x = 12;

switch (x) {
    case 5:
        std::cout << "x wynosi 5\n";
        break;

    case 10:
        std::cout << "x wynosi 10\n";
        break;

    case 15:
        std::cout << "x wynosi 15\n";
        break;

    default:
        std::cout << "x nie wynosi ani 5, ani 10, ani 15\n";
}
```

Jak zauważyłeś, przy `default` nie dałem `break`a, ponieważ w tym wypadku jest to opcjonalne - jest to ostatnia instrukcja w `switch`u, więc `break` nie ma tu sensu. Ale nic się nie stanie jeśli go tam wrzucimy.

Oczywiście, powyższy kod wyświetli nam `x nie wynosi ani 5, ani 10, ani 15`.

*Protip: W przypadku wartości typu `char`, możemy sprawdzać zarówno wartości liczbowe, jak i poszczególne literki:*

```cpp
char x = 'x';

switch (x) {
    case 'a':
        std::cout << "Dostalem 'a'!\n";
        break;

    case 'b':
        std::cout << "Dostalem 'b'!\n";
        break;

    case 'x':
        std::cout << "Dostalem 'x'!\n";
        break;
}
```

I jeszcze jedna rzecz na koniec - możemy tworzyć zakresy dla case'ów switcha. Może się to okazać przydatne, jeśli będziemy chcieli stworzyc jakieś zmienne lokalne dla danego przypadku.

```cpp
char x = 'q';
switch (x) {
    case 'q': {
        int a, b; // Tworzymy sobie tutaj jakieś zmienne
        break;
    }
    // Od tego momentu te zmienne już nie istnieją - są lokalne dla `case 'q'`.
    case 'w':
        // ...
        break;
}
```

### Kiedy używać instrukcji `switch`

- Kiedy mamy do sprawdzenia kilka różnych, konkretnych wartości prostego typu
- Kiedy operujemy na enumeracjach - przykłady pokażę w rozdziale im przeznaczonym

## Dodatek: Unarny `if`

Na koniec, dorzucę jeszcze małą ciekawostkę.
Jeśli chcemy w prosty sposób wybrać jedną z dwóch wartości na podstawie warunku, to nie musimy robić tego w taki sposób:

```cpp
int x, y = 12;
if (y > 10) x = y;
else x = y + 5;
```

Możemy użyć w tego typu sytuacji unarnego `if`a. Wygląda on tak:

```cpp
warunek ? jeśli_prawda : jeśli_fałsz
```

Całe to wyrażenie zwróci wartość wyrażenia `jeśli_prawda` jeśli warunek będzie prawdziwy, lub `jeśli_fałsz` w drugim wypadku. Czyli, powyższy kod można zapisać tak:

```cpp
int y = 12;
int x = (y > 10 ? y : y + 5);
```

Oczywiście, możemy to stosować gdziekolwiek, nie tylko do ustawiania wartości zmiennych.

## Podsumowanie

Mimo że C++ oferuje nam jedynie dwie instrukcje warunkowe, to jest to wystarczająco dużo żeby móc napisać wszystko co chcemy. Następny rozdział będzie przeznaczony pętlom `do`, `while` oraz `for`.

### Ćwiczenia

1. Stwórz program który będzie wypisywał jaką mamy porę dnia po wpisaniu godziny. Załóż, że między 21 a 6 jest noc, między 6 a 11 jest poranek, między 11 a 13 jest południe, między 14 a 17 jest popołudnie a między 17 a 21 jest wieczór.
1. Analogicznie do poprzedniego zadania, stwórz program który będzie wypisywał porę roku po wpisaniu numeru miesiąca.
1. Zakładając że stworzyłeś dwa poprzednie programy używając instrukcji `if`, przepisz je teraz na `switch`e. W przeciwnym wypadku, zrób na odwrót.
1. Stwórz program z menu, który na podstawie wybranego znaku (lub cyfry, ale sugeruję spróbować zrobić to na znaku) będzie miał opcje wyświetlania wymyślonego przez ciebie tekstu, wyświetlenia autora, dodania dwóch liczb oraz będzie kończył swoje działanie jeśli nie została wybrana żadna z poprzednich opcji.
1. Stwórz program który wyświetli wiek użytkownika po wpisaniu przez niego daty urodzenia. Dane mają być wprowadzanie w formie `DD MM RRRR` gdzie `DD` to dzień, `MM` to miesiąc a `RRRR` to rok, na przykład `01 02 1993` lub `2 3 2003`. Podstawowa funkcjonalność to wyświetlenie lat, dodatkowo warto obliczyć i wypisać ilość miesięcy oraz dni. *Dzisiejszą datę wprowadź z klawiatury, na tym poziomie nie będziemy się zagłębiać w funkcje do obsługi czasu*

- *Protip: Zajrzyj do poprzednich rozdziałów w razie wątpliwości*
- *Rozwiązania do powyższych ćwiczeń znajdziesz tutaj* (in work)