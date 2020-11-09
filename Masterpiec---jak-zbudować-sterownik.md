## Krok 1 - oprogramowanie

Najlepiej zacząć od ściągnięcia kodu źródłowego i jego kompilacji pod Arduino IDE. Myślę że nie ma tu potrzeby objaśniania jak przejść kompilację i jak załadować program do mikrokontrolera.

## Krok 2 - podłączenie interfejsu użytkownika
Czyli ekranu LCD oraz enkodera. Dodatkowo podłączamy moduł RTC ponieważ używa tych samych wyjść I2C. Od tego momentu powinniśmy mieć interfejs użytkownika

## Krok 3 - podłączenie czujników temperatury
Podłączamy czujniki Dallas DS18B20 (równolegle). Sterownik do pracy potrzebuje czujnika temperatury CO oraz czujnika temp. CWU. Czujnik temperatury powrotu nie jest wymagany. Czujnik temperatury podajnika również jest opcjonalny, ale zalecany ze względu na zabezpieczenie przed zapaleniem się węgla w koszu.
Po podłączeniu czujników powinny one zostać wykryte przez Masterpiec. W konfiguracji sterownika należy też przypisać który czujnik realizuje którą funkcję - robimy to wchodząc w ustawienia zaawansowane.
Czujnik temperatury spalin, czyli moduł termopary MAX6675, powinien również być wykryty automatycznie zaraz po podłączeniu.

### MAX6675 - uwaga
Czasami termopara nie chce dać odczytu, wtedy może pomóc jej 'uziemienie'. TODO

## Krok 4 - podłączenie modułu wykonawczego
Po upewnieniu się że nasz sterownik poprawnie mierzy temperatury możemy przystąpić do podłączenia płytki przekaźnikowej do sterowania urządzeniami 230V.
Na razie podłączamy tylko stronę niskiego napięcia, nie dotykamy 230V. Płytka 'FAST' posiada LEDy sygnalizujące pracę poszczególnych wyjść więc można będzie przetestować poprawność sterowania bez narażania się na kontakt z wysokim napięciem.

## Krok 5
Zasilanie - trzeba pomyśleć o jakimś zasilaczu dla Arduino. Pozostałe elementy układu mogą zasilać się z wyjścia 5V Arduino. 

