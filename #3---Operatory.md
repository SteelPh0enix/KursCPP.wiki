# Operatory

**Ten rozdział potraktuj jako referencję - nie ucz się tego na pamięć, przeczytaj go pobieżnie i wracaj do niego w razie potrzeby.**

Operatory pozwalają nam wykonywać między innymi podstawowe operacje arytmetyczne oraz logiczne na danych, ale nie tylko. Podstawowym operatorem, jakiego do tej pory używaliśmy, był operator przypisania ``=``, którym przypisywaliśmy wartość do zmiennej. Ale oprócz tego, mamy do dyspozycji...

## Operatory arytmetyczne

Operatory arytmetyczne, czyli takie które pozwalają nam wykonywać operacje na liczbach, to

- ``+`` - dodawanie
- ``-`` - odejmowanie
- ``*`` - mnożenie
- ``/`` - dzielenie
- ``%`` - modulo (reszta z dzielenia)
- ``~`` - negacja bitowa
- ``&`` - koniunkcja bitowa (AND)
- ``|`` - alternatywa bitowa (OR)
- ``^`` - bitowa alternatywa rozłączna (XOR)
- ``>>`` - przesunięcie bitowe w prawo
- ``<<`` - przesunięcie bitowe w lewo

Używanie ich jest trywialne - ``int x = a + b``, ``double y = c * d``. Dodatkowo, mamy również do dyspozycji odmianę operatorów z przypisaniem: ``+=``, ``-=``, ``*=``, i tak dalej (każdy operator arytmetyczny ma taką "odmianę").

Różnica jest taka - operatory *normalne* biorą za argumenty dwie podane wartości - na przykład zmienne. Przykładowo

```cpp
int x = 10;
int y = x + 12;
```

Wartość zmiennej ``y`` będzie wynosić ``10 + 12``, czyli ``22``. Można to też zapisać przy użyciu operatora *z przypisaniem*, jednak będzie to działać nieco inaczej.

```cpp
int x = 10;
x += 12;
```

Po tej operacji, wartość zmiennej ``x`` będzie wynosić ``10 + 12``, czyli ``22``. Jak widać - operatory *z przypisaniem* biorą za argument wartość po ich prawej stronie, i operują na obiekcie po lewej stronie.

### Operatory działające na bitach

O ile zwykłe operatory arytmetyczne są naturalne w użyciu, tak operatory wykonujące operacje bitowe mogą dla nowicjusza w programowaniu być niejasne. Dlatego postaram się przybliżyć ich sposób działania.

Operatory działające na bitach wykonują działanie na *wszystkich bitach wartości*. Najprościej będzie przedstawić to na przykładzie:

```cpp
unsigned char x = 0b11110000;
unsigned char y = ~x;
```

Wartość ``0b11110000`` to wartość w formacie binarnym (o literałach mówiłem w poprzednim rozdziale). Wartość zmiennej ``y``, to wartość zmiennej ``x`` po negacji - czyli ``00001111`` binarnie. Analogicznie działają inne operatory - operator ``&`` wykonuje operację AND na bitach, operator ``|`` - OR, operator ``^`` - XOR. Operatory ``<<`` i ``>>`` wykonują przesunięcia bitowe, czyli działają w ten sposób:

```cpp
unsigned char x = 0b00011100;
x <<= 3;
```

Po tej operacji wartość zmiennej ``x`` będzie wynosić ``11100000``, ponieważ przesuneliśmy wszystkie bity o 3 pozycje w lewo. Przy przesuwaniu w lewo, po prawej stronie wartości będą pojawiać się zera, przy przesuwaniu w prawo - zera będą pojawiać się po lewej stronie. Jeśli przesuniemy wartość o tyle, że jakieś *jedynki* znajdą się poza zakresem zmiennej, to po prostu znikną. Na przykład, jeśli przesunąłbym wartość zmiennej ``x`` o 4 w lewo, to jej wartość wynosiłaby ``11000000`` - przesunięcie "zjadłoby" jedną jedynkę. Analogicznie działa to w drugą stronę - przy przesuwaniu w prawo.

## Operatory logiczne

Operatory logiczne działają na wartościach typu ``bool``, nie - tak jak operatory arytmetyczne - bezpośrednio na wartościach liczbowych.
Tutaj warto zaznaczyć zasady konwersji wartości liczbowych na wartości logiczne w języku C++. **Jeśli wartość liczbowa wynosi 0 - jest traktowana jak wartość fałszywa (``false``). W każdym innym wypadku, jest traktowana jako wartość prawdziwa (``true``).**

Operatory logiczne dostępne w języku C++ działają tak samo, jak operatory które znamy z matematyki

- ``==`` - operator równości (**nie mylić z operatorem przypisania!**)
- ``!=`` - operator nierówności
- ``>`` - operator "większe niż"
- ``>=`` - operator "większe lub równe"
- ``<`` - operator "mniejsze niż"
- ``<=`` - operator "mniejsze lub równe
- ``!`` - operator negacji
- ``&&`` - operator AND
- ``||`` - operator OR

Używa się ich analogicznie jak każdych innych operatorów, z tą różnicą że użycie takiego operatora zwraca wartość typu ``bool``. Czyli:

```cpp
bool x = (2 == 2); // x będzie równe true
bool y = (3 > 5); // y będzie równe false
bool z = !y; // z będzie równe true
bool a = (y || z); // a będzie równe true
bool b = (x && y); // b będzie równe false
```

Zwróć uwagę na szczególną różnicę między operatorem ``=`` i ``==``.
Operator ``=`` przypisuje wartość. Operator ``==`` porównuje ją. Użycie złego operatora w złym miejscu spowoduje (niekiedy ciężkiego do złapania) buga w programie.

Oprócz tego, operatory logicznej negacji, AND i OR różnią się od operatorów arytmetycznej negacji, AND i OR.
Operatory logiczne, tak jak już wcześniej powiedziałem, operują na wartości po jej konwersji na wartość typu ``bool``.
Przedstawię tą różnicę na poniższym przykładzie:

```cpp
int x = 0, y = 12;
int a = (x || y);
int b = (x | y);
```

Jaką wartość mają zmienne ``a`` i ``b``? Zmienna ``a`` ma wartość 1, zmienna ``b`` ma wartość 12. Dlaczego?
Wartość zmiennej ``a`` to logiczne OR między wartością zmiennej ``x`` i ``y``. Logiczne OR zwraca ``true`` jeśli chociaż jeden z argumentów ma wartość ``true``. W tym wypadku, ``x`` ma wartość ``false`` (bo jest 0), a ``y`` ma wartość ``true`` (bo nie jest 0). Dlatego ``x || y`` zwróci wartość ``true``, która zostanie przekonwertowana do ``1``, ponieważ ``a`` jest typu ``int``.

Natomiast arytmetyczne OR wykona tą samą operację, tylko że na każdym bicie po kolei. Z racji że ``x`` to bitowo same zera, to wartość ``x | y`` będzie wynosić ``y`` (możesz sobie to rozpisać, jeśli nie jesteś pewny dlaczego tak wyszło - albo użyć kalkulatora z funkcjami logicznymi)

Dodam jeszcze, że logiczne AND działa w ten sposób, że zwraca ``true`` wtedy i tylko wtedy, kiedy oba argumenty mają wartość ``true``.

I to tyle w kwestii operatorów. Wracaj do tego rozdziału, jeśli będziesz miał wątpliwości.