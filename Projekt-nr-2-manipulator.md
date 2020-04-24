1. Pliki źródłowe

1.1 Do programu wizualizującego manipulator napisano 6 plików: _transformation.py_, który odpowiada za przekształcenie wartości podanych w notacji D-H na reprezentację adekwatną dla URDF, _MD-H_wartosci.json_, w którym znajdują się parametry notacji D-H, _fixed.urdf_, który odpowiada za model robota ze sztywnymi złączami, _movable.urdf_, który odpowiada za model robota z poruszającymi się złączami, _fixed.launch_, który odpowiada za uruchomienie programu wizualizacyjnego dla robota z _fixed.urdf_ oraz _movable.launch_, który uruchamia program wizualizacyjny dla robota z _movable.urdf_. Cały program znajduje się w pakiecie nazwanym _wizualizacja_robota_.

1.2 W pliku _transformation.py_ zostały napisane trzy funkcje.

Pierwsza, _getParams()_, odpowiada za odczytanie i zwrócenie parametrów notacji D-H znajdujących się w pliku _MD-H_wartosci.json_.

Druga, _setParams()_, zapisuje do pliku _urdf_wartosci.yaml_ wartości przekształceń dla odpowiednich złącz oraz członów.

Trzecia, _transformation()_, przekształca wartości otrzymane z funkcji _getParam()_ tak, aby były zgodne dla URDF oraz zapisuje je przy pomocy funkcji _setParams()_.

1.3 W pliku _MD-H_wartosci.json_ znajdują się przykładowe wartości zapisane w notacji D-H w kolejności: a, d, alpha, theta.

1.4 W plikach _fixed.urdf_ oraz _movable.urdf_ znajduje się opis manipulatora, który składa się z czterech członów oraz trzech złącz. Pierwszy człon to nieruchoma podstawa. Do niej przyłączone są kolejno dwa człony mogące się obracać. Na końcu przyłączone jest nieruchome narzędzie. Znajduje się tam również opisanie kolorów oraz pobranie parametrów początkowych. W drugim z plików jest także opis poruszania się złącz.

1.5 W plikach _fixed.launch_ oraz _movable.launch_ zostają pobrane, do serwera, parametry początkowe z pliku _urdf_wartosci.yaml_ oraz uruchamiają się dwa węzły, _robot_state_publisher_ i _rviz_, odpowiedzialne za wizualizację robota. W drugim z plików uruchamia się również węzeł _joint_state_publisher_, który odpowiada za poruszanie robotem.

2. Uruchomienie programu

Aby uruchomić program należy:
- pobrać repozytorium i umieścić je w przestrzeni roboczej ROS w katalogu src,
- w oknie konsoli uruchomić _roscore_,
- w oknie nowej konsoli przejść do przestrzeni roboczej,
- użyć odpowiedniego polecenia _source_,
- przejść do katalogu zawirającego plik _transformation.py_,
- użyć polecenia _python transformation.py_
- uruchomić plik .launch używając polecenia _roslaunch wizualizacja_manipulatora fixed.launch model:=urdf/fixed.urdf_ lub polecenia _roslaunch wizualizacja_manipulatora movable.launch model:=urdf/movable.urdf_.

3. Opis struktury systemu

3.1 Schemat systemu dla robota o sztywnych złączach wygląda następująco:
![](https://github.com/pw-eiti-anro-20l/micor_scislowski/blob/master/wizualizacja_manipulatora/fixed_graph.png?raw=true)
System składa się z dwóch węzłów, jeden odpowiada za model robota, a drugi go wizualizuje. Węzeł zajmujący się modelem wysyła wiadomość na temacie _tf_ do drugiego węzła.

Schemat systemu dla robota o ruchomych złączach wygląda następująco:
![](https://github.com/pw-eiti-anro-20l/micor_scislowski/blob/master/wizualizacja_manipulatora/movable_graph.png?raw=true)
System składa się z trzech węzłów, jeden odpowiada za poruszanie członami manipulatora, drugi za model robota, a trzeci go wizualizuje. Węzeł zajmujący się poruszaniem członami wysyła wiadomość na temacie _joint_states_ do węzła zajmującego się modelem. Ten z kolei wysyła wiadomość na temacie _tf_ do trzeciego węzła, który aktualizuje i wizualizuje robota.