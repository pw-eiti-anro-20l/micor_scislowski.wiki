1. Pliki źródłowe

Do programu sterującego żółwiem napisano dwa pliki: _talker.py_, który odpowiada za sterowanie oraz _turtle.launch_, który uruchamia cały program. Cały program znajduje się w pakiecie nazwanym _turtle_.

W pliku _talker.py_ zostały napisane dwie funkcje.

Pierwsza, _getKey()_, odpowiada za sprawdzenie, który klawisz został wciśnięty na klawiaturze oraz zwraca ten klawisz.

Druga, _talker()_, służy do wysyłania wiadomości sterujących do węzła żółwia. Dzieje się to w następujący sposób: zostaje utworzony nadawca, któremu ustawia się podstawowe atrybuty takie jak temat, typ tematu, nazwę węzła, częstotliwość. Później powstaje obiekt wiadomości. W zależności od wciśniętego klawisza, który zostaje sprawdzony i zwrócony przy pomocy poprzedniej funkcji, zostają ustawione prędkości żółwia, a wiadomość zostaje wysłana. W przypadku wciśnięcia 'ctrl+c' program przestaje działać.

W pliku _turtle.launch_ znajdują się cztery parametry określające klawisze do poruszania żółwiem oraz dwa węzły, jeden odpowiedzialny za pojawienie się okna z żółwiem oraz drugi odpowiedzialny za sterowanie, wykorzystujący plik _talker.py_. Węzeł sterujący został określony jako wymagany, zatem zabicie go skutkuje zabiciem całego programu.

2. Uruchomienie programu

Aby uruchomić program należy:
- pobrać repozytorium i umieścić je w przestrzeni roboczej ROS w katalogu src,
- w oknie konsoli uruchomić _roscore_,
- w oknie nowej konsoli przejść do przestrzeni roboczej,
- użyć odpowiedniego polecenia _source_,
- uruchomić plik .launch używając polecenia _roslaunch turtle turtle.launch_.

3. Opis struktury systemu

Schemat systemu wygląda następująco:
![](https://github.com/pw-eiti-anro-20l/micor_scislowski/blob/master/turtle/graf_zolw.jpg?raw=true)
System składa się z dwóch węzłów, jeden wyświetla okno z żółwiem, a drugi jest odpowiedzialny za sterowanie. Węzeł sterujący wysyła wiadomość, która określa prędkości żółwia, a węzeł odpowiedzialny za okno odbiera ją i, w zależności od otrzymanych wartości, przesuwa żółwia po ekranie.