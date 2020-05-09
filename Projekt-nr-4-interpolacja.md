1. Pliki źródłowe

1.1 Do programu liczącego interpolację napisano 4 pliki: _jint.py_ oraz _oint.py_, które odpowiadają za liczenie interpolacji, odpowiednio dla robota i układu współrzędnych oraz _jcmd.py_ i _ocmd_, które odpowiadają za przeprowadzenie serwisu interpolacji. Cały program znajduje się w pakiecie nazwanym _interpolacja_. Są tam również pliki o nazwach _interpolacja_robota.rviz_ oraz _interpolacja_ukladu.rviz_, odpowiedzialne za odpowiednie ustawienie programu _RViz_ oraz pliki z pakietu _kinematyka_prosta_.

1.2 W plikach _non_kdl.py_ oraz _kdl.py_ zostały napisane dwie funkcje.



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