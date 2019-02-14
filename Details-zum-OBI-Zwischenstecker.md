### Details-zum-OBI-Zwischenstecker

Der OBI-Zwischenstecker besitzt als Funkmodul einen ESP8266 in [WROOM-02](https://www.espressif.com/en/products/hardware/esp-wroom-02/overview) Bauweise.
Es ist also möglich, das WiFi-Modul durch eine selbst entwickelte Platine auszutauschen, um den Stecker auf Basis von AskSin++ zu betreiben.

 #### Pinbelegung und Vergleich
![Pinbelegung](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/master/img/Pinbelegung.jpg)

Funktion|ATmega|WROOM-02|Beschreibung
--------|------|--------|------------
LED-G   |GPIO 4| GPIO 12| Power LED
LED-R   |GPIO 3| GPIO 13| Link LED
S1      |GPIO 7| GPIO 5 | ON/OFF Button
S1      |GPIO 8| RESET  | ist jetzt Config
Relais  |GPIO 3| GPIO 4 | Schaltet das Relais

LED-G und Relais hängen zusammen an GPIO 3, sobald das Relais angezogen wird, signalisiert die Power LED "ON".
Das Relais wird über einen Transistor geschaltet und benötigt zusammen mit der Power LED <2mA.