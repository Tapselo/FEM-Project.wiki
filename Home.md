# Welcome to the FEM-Project wiki!

_Celem programu jest wyznaczenie minimalnej i maksymalnej temperatury w danym kroku czasowym symulacji. Wykorzystuję do tego metodę elementów skończonych, generując na podstawie warunków początkowych danego obiektu siatkę węzłów połączonych w elementy, a następnie obliczam temperatury korzystając ze wzorów poznanych na zajęciach projektowych._
_Program zawiera dwa zestawy danych, wybierane w oznaczonym miejscu w funkcji main (plik MES_PROJ.cpp). Kod zawiera dużo komentarzy objaśniających działanie programu._

## Dane wejściowe:
*  H – Wysokość obiektu
*  W – Szerokość obiektu
*  nH – Ilość elementów na wysokość
*  nW – Ilość elementów na szerokość
*  Ro – Gęstość materiału
*  Cw – Ciepło właściwe materiału
*  K – Współczynnik przewodzenia ciepła
*  Αlfa – Współczynnik przenikania ciepła
*  Time – Czas całej symulacji
*  Step – Długość kroku czasowego
*  T_poczatkowe – Temperatura początkowa w każdym węźle
*  T_otoczenia – Temperatura otoczenia obiektu
*  N_pc – informacja dla programu jaki schemat całkowania przyjmujemy (2=dwupunktowy)
*  PC – Współrzędne punktów całkowania
*  WC – Wagi punktów całkowania

## Struktury tworzone przez program:
*  GlobalData – Przechowuje wprowadzone z pliku dane
*  Node – Przechowuje informacje o węzłach siatki
*  Element – Przechowuje informacje o elemencie siatki
*  Grid – Wygenerowana z podanych danych siatka elementów
*  Element_Uni – Struktura przechowująca wartości uniwersalne dla każdego elementu wykorzystywane w obliczeniach całek numerycznych
*  Local – Struktura w której obliczane i przechowywane są lokalne macierze H, C, Hbc oraz lokalny wektor P, a także wszystkie pośrednie w ich obliczaniu macierze, m.in. wartości Jakobianów i ich wyznaczniki.