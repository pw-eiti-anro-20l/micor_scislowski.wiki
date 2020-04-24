1. Pliki źródłowe

1.1 Do programu przeliczającego kinematykę prostą napisano 6 plików: _non_kdl.py_, który odpowiada za przeliczenie kinematyki prostej bez użycia biblioteki PyKDL, _kdl.py_, który odpowiada za przeliczenie kinematyki prostej z użyciem biblioteki PyKDL, _bounds.json_, w którym znajdują się ograniczenia robota, _non_kdl.launch_, który odpowiada za wizualizację końcówki dla pliku _non_kdl.py_, _kdl.launch_, który odpowiada za wizualizację końcówki dla pliku _kdl.py_ oraz _all.launch_, który uruchamia uruchamia wizualizację robota, jak również obydwie wizualizacje położenia końcówki. Cały program znajduje się w pakiecie nazwanym _kinematyka_prosta_. Jest tam również plik o nazwie _kinematyka_prosta.rviz_ odpowiedzialny za odpowiednie ustawienie programu _RViz_ oraz pliki z pakietu _wizualizacja_manipulatora_.

1.2 W plikach _non_kdl.py_ oraz _kdl.py_ zostały napisane dwie funkcje.

Pierwsza, _checkPosition(data)_, odpowiada za sprawdzenie poprawności ruchu robota w odniesieniu do ograniczeń z pliku _bounds.json_.

Druga, _simpleKinematics(data)_, sprawdza poprawność ruchu przy użyciu funkcji _checkPosition(data)_, następnie tworzy trzy macierze z parametrów w notacji D-H, liczy macierz kinematyki prostej, przelicza ją na pozycję i orientację końcówki i na końcu ją publikuje, jednakże pierwszy z plików nie używa do tego biblioteki PyKDL.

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

Schemat systemu dla kinematyki prostej bez użycia biblioteki PyKDL wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/kinematyka_prosta/nonkdl_graph.bmp)

Schemat systemu dla kinematyki prostej z użyciem biblioteki PyKDL wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/kinematyka_prosta/kdl_graph.bmp)

Schemat systemu dla kinematyki prostej z użyciem wszystkich węzłów wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/kinematyka_prosta/graph_all.bmp)