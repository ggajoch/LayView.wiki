Wymagania:

1. Wejście dowolne pliki z OOMMF .ohf lub .omf binarne (dowolnego typu) lub tekstowe. Do załadowania folder, jeżeli w folderze jest jeden typ pliku (tzn. np. rodzina myName-Oxs_TimeDriver-Magnetization-00-000123.omf z różnymi numerkami) to po prostu wczytuje je wszystkie, jeżeli jest więcej rodzin (np. myName-Oxs_TimeDriver-Magnetization-00-000123.omf i myName-Oxs_Demag-Field-00-000123.ohf i myName-Oxs_UniaxialAnisotropy-Field-00-000123.ohf) należy wyświetlić menu wyboru. 

->PR: lista plików, albo dodawanie pojedynczych, albo całego folderu będzie ok

2. Należy umożliwić wczytwanie więcej niż jednego zestawu plików tak aby stworzyć filmik na którym jednocześnie widać obok siebie więcej niż "ekranów" np. 2x1, 1x2, 2x2, 3x1, 1x3.

->PR: na razie nie konieczne

3. Należy umożliwić wczytywanie pliku .odt zawierającego wyjścia skalarne symulcji i tworzenie wykresów (tak aby np. w opisanej macierzy 3x1 były mapa wektrów magnetyzajci, mapa wektorów magnetyzacji a w trzecim rezystancja całego elementu na wykresie rysowała się wraz z ewolucją obrazków obok). Powinien też być możliwy wykres 3D (np. trajektoria wypadkowego namagnesowania). Podobne wykresy powinny móc się tworzyć z wielkości w plikach omf i ohf tzn. na przykład ze średniej zadanego obszaru z pliku .omf lub .ohf (w nanometrach) oraz umożliwić uśrednianie wartości z dowolnego obszaru czyli utworzenie skalara np. rzutu magnetyzacji na jakiś kierunek ale tylko z wybranego obszaru wczytanego w plikach .omf lub .ohf).

->PR: tego nie omówiłem z Markiem, ale na razie nie. Zajmuję się kolorowaniem wg. rzutu wektora na 2 inne wktory.

4. Należy umożliwić wypisywanie w wybranym miejscu (np. na poszczególnych "ekranach" z macierzy albo po wszystkim jako wspólny podpis wartości z pliku .odt i/lub wartości zadanej przez użytkownika (np. cały czas wyświetla się parametr czas i rezystancja ale w wybranych chwilach pojawia się wprowadzony przez użytkownika napis "przełączenie" albo "start impulsu")

->PR: do zrobienia na końcu.

5. Należy umożliwić wyświetlanie w formie pixeli oraz strzałek wektorów 3D. Należy umożliwić wyświetlanie osobnego wektora w każdej komórce lub jednego uśrednionego na zadaną liczbę komórek np. z obszaru 2x2x1 z przestrzeni symulacji.

->PR: czesc już zrobiona, uśrednianie banalne

6. Należy umożliwić dowolny wybór koloru wektorów w tym zmianę koloru ze względu na wartość rzutu wektora na dowolnie wybrany wersor. Np. Wersor leżący na kierunku [1 1 0] gdzie +1 +1 to czerwony a -1 -1 to niebieski, należy wybrać czy kolory zmieniają się przechodząc przez biel czy przez mieszanie. Należy umożliwić zdefiniowanie dwóch różnych wersorów i różnych bazach kolorów. Należy umożliwić zmianę długości i grubości wektór w zależności od amplitudy badanej wartości tudzież po prostu od wyboru użytkownika.

->PR: czesciowo napisane, częściowo się pisze - potzebuję wejść

Alternatywna metoda definiowania kolorów: jeden wersor w przestrzeni i skala kolorystyczna "wzdłuż" niego, z możliwością zdefiniowania kolorów pośrednich oprócz początku i końca - np. -1 jako kolor czerwony, +1 jako kolor niebieski, 0 jako kolor żółty, 0.5 jako kolor biały itp. 

7. Wyjście gif, lub filmik najlepiej jak dostępne będzie kilka opcji formatu wyjścia.

->PR: ustalone, do zrobienia tylko menu

8. Należy umożliwić zadawanie tempa zmiany obrazków poprzez interwał pomiędzy nimi lub czas trwania całego filmiku a interwał zrobi się sam.

->PR: potrzebuję pola

9. Należy umożliwić zmianę ustawiania kamery i jej ruch w trakcie filmiku.

->PR: zrobione, zaakceptowane

10. Należy przygotować się na pojawiające się kolejne wymagania :P

Liczymy na feedback (czy proste, czy przegięliśmy z tymi wymaganiami). Trochę wypisaliśmy wszystko co nam się marzy, ale może dzieki temu udałoby się jednak to opublikować.


PR: Moje prośby co do menu:
1. Pliki jako lista, możliwość ich dodawania, usuwania.

2. Dodawanie plików - pojedynczo, lub wszystkie z folderu

3. dwa pola do definiowania gradientu kolorów, najlepiej podgląd gradientu. Kolor gradientu kodowany jako RGB = 3x float z zakresu 0-1;

4. przy każdym gradiencie definiowanie jaka liczba odpwoiada -1 a jaka +1 (własnie - gradienty mają być od -1 do +1)

5. przy każdym gradiencie okienka do definiowania 3 współrzędnych wersora kierunku. + checkbox z opcją normalize (w sensie żeby normlaizowąło długosć do 1.

6. przy liczbie z punktu 4 wyliczana na podstawie danych z punktu 5 wartość maksymalna i minimalna z otrzymanych danych

7. Definiowanie długości progowej, powyżej której wyświetlany jest punkt

8. Definiowanie parametrów wektora - średnica, długość strzałki

9. Definiowanie skalowania danych

10. DO pożwyszych w pliku głównym przykłady odbierania danych please...


UI:
- na górze menu: Add..., Video Export
- menu kontekstowe: Move, Edit, Bring forward/backward