# Definicja typu

Zacznijmy od tego - co to jest typ. Można powiedzieć, że typ odwzorowuje nam pewien zbiór wartości. Przykładowo - ``int`` to typ, za którego pomocą można zapisać 32-bitową liczbę całkowitą (na standardowych architekturach - przykładowo, w 16-bitowym Windowsie ``int`` miał wielkość 16 bitów). Z większością typów w języku C++ możemy używać *modyfikatorów*, które w jakiś sposób nam zmienią ten typ. Na przykład ``unsigned`` powoduje że typ staje się typem *bez znaku* - czyli, przykładowo, z użyciem ``unsigned int``, możemy zapisać 32-bitową liczbę całkowitą nieujemną (od 0 do 2^32 - 1). Poniżej opiszę listę najczęściej wykorzystywanych typów *fundamentalnych*, czyli podstawowych, oraz ich właściwości. Listę tą ewentualnie powiększę o typy do których zrozumienia potrzebujemy jeszcze trochę wiedzy.

## Podstawowe typy
Podstawowe 6 typów w języku C++ to

### ``void``
``void`` jest typem pustym. To znaczy, że jego zbiór wartości jest pusty - czyli nie możemy za jego pomocą (teoretycznie) zapisać żadnej wartości. Najczęściej wykorzystywany w definicjach funkcji, na przykład ``void f();``, oznacza że funkcja ``f`` nie zwróci żadnej wartości.

### ``bool``
``bool`` odwzorowuje nam wartość logiczną - nazwa wzięła się od ``boolean``. Przy jej użyciu możemy zapisać dwie wartości - ``true`` albo ``false``. Tutaj warto zaznaczyć, że wszystkie operacje porównania (z użyciem operatorów porównań, na przykład ``<`` lub ``==``) zwracają wartość typu ``bool``.

### ``char``
``char`` to specyficzny typ danych o dość szerokim zastosowaniu. Standardowo jest to typ pozwalajacy zapisać 8-bitową liczbę całkowitą - ale wartość typu ``char`` może być też traktowana jako znak ASCII (oraz UTF-8, od C++14). Tablice typu ``char`` są zwane *łańcuchami znaków*, na przykład ``"Hello world!"``. 

### ``int``
``int`` to chyba najpowszechniej wykorzystywany typ danych. W aktualnych architekturach jest to standardowo 32-bitowy typ, dzięki któremu możemy zapisywać liczby całkowite. Jest on wystarczająco duży dla większości operacji matematycznych.

### ``float``
``float`` to 32-bitowy typ zmiennoprzecinkowy o stosunkowo małej precyzji. Pozwala nam na zapisywanie wartości z około siedmioma cyframi (na przykład 123.4567).

### ``double``
``double`` to 64-bitowy typ zmiennoprzecinkowy o *podwójnej precyzji* (w porównaniu do ``float``'a). Pozwala na zapisywanie wartości z około 15 cyframi.

## Modyfikatory

Istnieje kilka różnych modyfikatorów typów. Najbardziej podstawowymi są ``signed`` i ``unsigned``. Domyślnie, prawie każdy typ ma modyfikator ``signed`` - czyli jest w stanie odwzorowywać liczby całkowite dodatnie i ujemne. Modyfikatora ``unsigned`` możemy chcieć użyć w kilku sytuacjach:

- **Nie potrzebujemy ujemnych wartości, a przyda nam się więcej wartości dodatnich jakie możemy zapisać przy użyciu typu** - Typ liczbowy o wielkości ``n`` bitów ze znakiem pozwala nam na zapisywanie w nim wartości w zakresie około ``[-(2^(n - 1)), 2^(n - 1)]`` (zależnie od konwencji). Dzieje się tak dlatego, że według bitowej konwencji zapisu liczb ze znakiem, ostatni (najstarszy) bit jest bitem znaku. Kiedy dajemy typowi modyfikator ``unsigned``, ten bit może zostać wykorzystany do zapisu liczby, co powoduje zmianę zakresu na ``[0, 2^n - 1]`` - zyskujemy 2 razy większy zakres dla dodatnich liczb, kosztem ujemnych.
- **Chcemy mieć typ który pozwala nam na bezpieczne operacje bitowe** - Typy ze znakiem, z racji że są zapisywane w innej konwencji, nie do końca nadają się do operacji bitowych. Jeśli potrzebujemy typów *stricte* do operacji na bitach, powinniśmy użyć modyfikatora ``unsigned``.