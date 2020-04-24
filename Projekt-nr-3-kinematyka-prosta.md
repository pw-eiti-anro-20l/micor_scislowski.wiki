1. Pliki źródłowe

1.1 Do programu przeliczającego kinematykę prostą napisano 6 plików: _non_kdl.py_, który odpowiada za przeliczenie kinematyki prostej bez użycia biblioteki PyKDL, _kdl.py_, który odpowiada za przeliczenie kinematyki prostej z użyciem biblioteki PyKDL, _bounds.json_, w którym znajdują się ograniczenia robota, _non_kdl.launch_, który odpowiada za wizualizację końcówki dla pliku _non_kdl.py_, _kdl.launch_, który odpowiada za wizualizację końcówki dla pliku _kdl.py_ oraz _all.launch_, który uruchamia uruchamia wizualizację robota, jak również obydwie wizualizacje położenia końcówki. Cały program znajduje się w pakiecie nazwanym _kinematyka_prosta_. Jest tam również plik o nazwie _kinematyka_prosta.rviz_ odpowiedzialny za odpowiednie ustawienie programu _RViz_ oraz pliki z pakietu _Wizualizacja_manipulatora_.

1.2 W pliku _transformation.py_ zostały napisane trzy funkcje.

Pierwsza, _getParams()_, odpowiada za odczytanie i zwrócenie parametrów notacji D-H znajdujących się w pliku _MD-H_wartosci.json_.

Druga, _setParams()_, zapisuje do pliku _urdf_wartosci.yaml_ wartości przekształceń dla odpowiednich złącz oraz członów.

Trzecia, _transformation()_, przekształca wartości otrzymane z funkcji _getParam()_ tak, aby były zgodne dla URDF oraz zapisuje je przy pomocy funkcji _setParams()_.

1.3 W pliku _bounds.json_ znajdują się ograniczenia nałożone na robota.

1.4 W plikach _non_kdl.launch_ oraz _kdl.launch_ zostają pobrane, do serwera, parametry początkowe z pliku _urdf_wartosci.yaml_ oraz uruchamiają się dwa węzły, odpowiednio _NONKDL_DKIN_ i _rviz_, bądź _KDL_DKIN_ i _rviz_, odpowiedzialne za wizualizację końcówki robota. W pliku _all.launch_ również zostają pobrane parametry początkowe oraz uruchomione trzy węzły, _NONKDL_DKIN_, _KDL_DKIN_ oraz _rviz_. Dzięki nim zostaje zwizualizowany robot i jego końcówka.

2. Uruchomienie programu

Aby uruchomić program należy:
- pobrać repozytorium i umieścić je w przestrzeni roboczej ROS w katalogu src,
- w oknie konsoli uruchomić _roscore_,
- w oknie nowej konsoli przejść do przestrzeni roboczej,
- użyć odpowiedniego polecenia _source_,
- uruchomić plik .launch używając polecenia _roslaunch kinematyka_prosta all.launch model:=urdf/movable.urdf_,
- w oknie programu _RViz_ przejść do menu _File_, a następnie wybrać opcję _Open Config_,
- w otwartym oknie wybrać plik _kinematyka_prosta.rviz_ zanjdujący się w pakiecie.

3. Opis struktury systemu

