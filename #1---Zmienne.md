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
**Wyrażeniem** jest kawałek kodu wykonujący pewną czynność. Na przykład stworzenie zmiennej. Wyrażenia w języku C++ oddzielamy za pomocą średników, dlatego można (*ale niekoniecznie trzeba*) na przykład umieszczać kilka wyrażeń w jednej linijce kodu.

Każda zmienna w języku C++ - z racji, że jest to język *statycznie typowany* - musi mieć swój określony typ. W tym przypadku jest to `int`, czyli *typ całkowitoliczbowy ze znakiem*, co oznacza że zmienna tego typu może trzymać wartości liczbowe bez przecinka - na przykład `12` lub `24952`, albo `-245`. O typach powiem w którejś z kolejnych części kursu, a niektóre z nich będę wprowadzał w międzyczasie.

### Zasady nazywania zmiennych

1. **Nazwa zmiennej nie może zaczynać się od cyfry**. Nazwy w stylu `0zmienna` albo `21x` nie są dozwolone.
1. **Nazwa zmiennych może składać się jedynie ze znaków A-Z, a-z, 0-9 oraz `-` i `_`**. Nie wolno używać w nich innych znaków, na przykład spacji, ani specjalnych liter (typu `ąłęćźż`).
1. **Nazwy zmiennych są case-sensitive**. Czyli, zmienna o nazwie ``Var`` i zmienna o nazwie ``var`` to dwie różne zmienne. Wielkość liter ma znaczenie.

### Terminologia tworzenia zmiennych

Powyższy napis nazwałem prawidłowo, lecz potocznie, *stworzeniem* zmiennej. Tak na prawdę zachodzą tu dwie rzeczy.

1. **Deklaracja zmiennej** - Deklaracja jest to wprowadzenie nowej nazwy do kodu. Mówiąc potocznie, mówimy kompilatorowi "Ej, patrz - masz tutaj nazwę `x` i będzie to zmienna typu `int`". W momencie deklaracji, kompilator wie że ta nazwa będzie gdzieś *zdefiniowana*.
1. **Definicja zmiennej** - To właśnie ona *tworzy* nam daną zmienną. Definiujemy tą zmienną i od tego momentu ona fizycznie istnieje w pamięci, możemy jej normalnie używać.

W większości przypadków będziemy się posługiwać terminam **definicji**, ponieważ łączy ona dwie powyższe czynności. Szczegółowe różnice dotyczące deklaracji i definicji opiszę *kiedyś*, ponieważ jest to wchodzenie w szczegóły języka, których przez większość czasu nie będziemy potrzebowali. Możesz potraktować to jako ciekawostkę.

*TA CZĘŚĆ JEST W FAZIE P O T Ę Ż N E G O DEVELOPINGU*