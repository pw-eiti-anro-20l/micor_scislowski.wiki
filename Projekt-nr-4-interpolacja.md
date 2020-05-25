1. Pliki źródłowe

1.1 Do programu liczącego interpolację napisano 6 plików: _jint.py_ oraz _oint.py_, które odpowiadają za liczenie interpolacji, odpowiednio dla robota i układu współrzędnych, _jcmd.py_ i _ocmd.py_, które odpowiadają za przeprowadzenie serwisu interpolacji oraz _jint.launch_ i _oint.launch_, które odpowiadają za uruchomienie całego systemu. Cały program znajduje się w pakiecie nazwanym _interpolacja_. Są tam również pliki o nazwach _interpolacja_robota.rviz_ oraz _interpolacja_ukladu.rviz_, odpowiedzialne za odpowiednie ustawienie programu _RViz_ oraz pliki z pakietu _kinematyka_prosta_.

1.2 W plikach _jint.py_ oraz _oint.py_ zostało napisanych po 5 funkcji.

Pierwsza, _hadleInterpolation(data)_, odpowiada za wczytanie danych do interpolacji oraz za samą interpolację.

Druga, _interpolation(first, last, time, current_time, style)_, odpowiada za sprawdzenie rodzaju interpolacji.

Trzecia, _simpleInterpolation(first, last, time, current_time)_, odpowiada za przeliczenie prostej interpolacji.

Czwarta, _complexInterpolation(first, last, time, current_time)_, odpowiada za przeliczenie złożonej interpolacji.

Piąta, _jointPublisher()_ lub odpowiednio _transformationPublisher()_ odpowiada za inicjalizację węzła oraz publikowanie interpolacji.

1.3 W plikach _jcmd.py_ oraz _ocmd.py_ zostało napisane po jednej funkcji. Odpowiada ona za rozpoczęcie usługi interpolacji oraz zwrócenie skuteczności jej wykonania. 

Plik _jcmd.py_ przyjmuje następujące argumenty: położenie pierwszego złącza, położenie drugiego złącza, położenie trzeciego złącza, czas na osiągnięcie pozycji, typ interpolacji, **czyli simple bądź complex**. 

Plik _ocmd.py_ przyjmuje następujące argumenty: translację wzdłuż osi x, translację wzdłuż osi y, translację wzdłuż osi z, rotację wzdłuż osi x, rotację wzdłuż osi y, rotację wzdłuż osi z, czas na osiągnięcie pozycji, typ interpolacji, **czyli simple bądź complex**.

1.4 W pliku _jint.launch_ zostają uruchomione węzły _jint_, _robot_state_publisher_ oraz _rviz_, które są odpowiedzialne za wizualizację robota i interpolację trajektorii jego ruchu. W pliku _oint.launch_ zostają uruchomione węzły _oint_ oraz _rviz_, które są odpowiedzialne za wizualizację układu współrzędnych oraz interpolację jego trajektorii.

2. Uruchomienie programu

Aby uruchomić program należy:
- pobrać repozytorium i umieścić je w przestrzeni roboczej ROS w katalogu src,
- w oknie konsoli uruchomić _roscore_,
- w oknie nowej konsoli przejść do przestrzeni roboczej,
- użyć odpowiedniego polecenia _source_,
- uruchomić plik .launch używając polecenia _roslaunch interpolacja jint.launch_ lub _roslaunch interpolacja oint.launch_,
- w oknie programu _RViz_ przejść do menu _File_, a następnie wybrać opcję _Open Config_,
- w otwartym oknie wybrać odpowiednio plik _interpolacja_robota.rviz_ lub _interpolacja_ukladu.rviz_ znajdujące się w pakiecie,
- w oknie nowej konsoli podać parametry interpolacji odpowiednio komendą _rosrun interpolacja scripts/jcmd.py j1 j2 j3 time style_ bądź _rosrun interpolacja scripts/ocmd.py x y z qx qy qz time style_.

3. Opis struktury systemu

Schemat systemu dla interpolacji robota wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/interpolacja/jint.bmp)

Schemat systemu dla interpolacji układu wygląda następująco:
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/micor_scislowski/master/interpolacja/oint.bmp)
