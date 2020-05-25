1. Pliki źródłowe

1.1 Do programu liczącego interpolację napisano 2 pliki: _inv_kin.py_, który odpowiada za przeliczenie kinematyki odwrotnej robota oraz _inv_kin.launch_, który odpowiada za uruchomienie całego systemu. Cały program znajduje się w pakiecie nazwanym _kinematyka_odwrotna_. Jest tam również plik o nazwie _kinematyka_odwrotna.rviz_, odpowiedzialny za odpowiednie ustawienie programu _RViz_ oraz pliki z pakietu _interpolacja_.

1.2 W pliku _inv_kin.py_ zostały napisane 2 funkcje.

Pierwsza, _invertedKinematics(data)_, odpowiada za przeliczanie kinematyki odwrotnej dla robota.

Druga, _jointPublisher()_, odpowiada za otrzymanie wiadomości z węzła _oint_ oraz za publikowanie położeń stawów robota.

1.3 Plik _ocmd.py_ przyjmuje następujące argumenty: translację wzdłuż osi x, translację wzdłuż osi y, translację wzdłuż osi z, rotację wzdłuż osi x, rotację wzdłuż osi y, rotację wzdłuż osi z, czas na osiągnięcie pozycji, typ interpolacji, **czyli simple bądź complex**.

1.4 W pliku _inv_kin.launch_ zostają uruchomione węzły _IKIN_, _oint_, _robot_state_publisher_ oraz _rviz_, które są odpowiedzialne za wizualizację robota i wyliczenie jego kinematyki odwrotnej.

2. Uruchomienie programu

Aby uruchomić program należy:
- pobrać repozytorium i umieścić je w przestrzeni roboczej ROS w katalogu src,
- w oknie konsoli uruchomić _roscore_,
- w oknie nowej konsoli przejść do przestrzeni roboczej,
- użyć odpowiedniego polecenia _source_,
- uruchomić plik .launch używając polecenia _roslaunch kinematyka_odwrotna inv_kin.launch_,
- w oknie programu _RViz_ przejść do menu _File_, a następnie wybrać opcję _Open Config_,
- w otwartym oknie wybrać odpowiednio plik _kinematyka_odwrotna.rviz_ znajdujący się w pakiecie,
- w oknie nowej konsoli podać parametry interpolacji odpowiednio komendą _rosrun kinematyka_odwrotna scripts/ocmd.py x y z qx qy qz time style_, _rosrun kinematyka_odwrotna scripts/ocmd.py x y time style_ lub _rosrun kinematyka_odwrotna scripts/ocmd.py x y style_.

Pierwsza z funkcji przeprowadza interpolację, druga ruch po prostokącie, a trzecia ruch po elipsie.

3. Opis struktury systemu

Schemat systemu dla kinematyki odwrotnej robota wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/kinematyka_odwrotna/inv_kin_graph.bmp)