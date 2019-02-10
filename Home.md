# HM-LC-Sw1-Pl-DN-R1_OBII

### Umbau des [OBI WiFi Zwischenstecker](https://www.obi.de/hausfunksteuerung/wifi-stecker-schuko-2-stueck-weiss/p/4077673) zum HM-LC-Sw1-Pl-DN-R1_OBII

Die Idee stammt letztlich aus einer Anfrage im [Homematic-Forum](https://homematic-forum.de/forum/viewtopic.php?p=479302#p479302), den Zwischenstecker nativ in die 868MHz Infrastruktur von HM einzubinden.
Da der [kleinere OBI WiFi-Stecker](https://github.com/stan23/HM-LC-Sw1-Pl-DN-R1_OBI) schlecht verfügbar ist, bot es sich an, eben diesen Stecker umzubauen und durch eine selbst entwickelte Platine, bestückt mit ATmega und einem CC1101 Funkmodul auf der Basis von AskSin++ zu betreiben. 

***

### Die Platine

![Ansicht HM-LC-Sw1-Pl-DN-R1_OBII](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/master/Platine/HM-LC-Sw1-Pl-DN-R1_OBII-front.jpg "Rückansicht HM-LC-Sw1-Pl-DN-R1_S26")

Das Platinenlayout wurde in KiCad entwickelt und die zur Fertigung benötigten Gerberdateien stehen ebenfalls bereit.


***

### Benötigte Bauteile

Bauteil                  | Bestellnummer   | Anzahl | Kommentar
------------------------ | --------------- | ------ | ---------
C1, C2, C3               | X7R-G0603 100N  |   3    | -
R1                       | RND 0603 1 10K  |   1    | -
U1                       | ATMEGA 328P-AU  |   1    | -
Stiftleiste für CC1101   | SL 1X20G 2,00   |   1    | zum Anschließen des ISP und CC1101
Buchsenleiste für CC1101 | MPE 156-1-032   |   1    | zum Anschließen des ISP und CC1101

[Bestellliste](https://www.reichelt.de/my/1555030) bei Reichelt.

Die Stiftleistenverbindung sollte definitiv so eingesetzt werden. Aus Platzgründen musste auf die serielle Schnittstelle verzichtet werden, somit kann der ATmega nur über ISP programmiert werden.

Bauteil | Bestellnummer            | Anzahl | Kommentar
------- | ------------------------ | ------ | ---------
CC1101  | CC1101 Funkmodul 868 MHz |   1    | z.B. *[eBay](https://www.ebay.de/itm/163171439732)

**Ich habe mit diesem Händler bereits mehrmalig gute Erfahrungen gemacht.*

~8,3 cm Draht als Antenne (auf die mitgelieferte Helixantenne sollte verzichtet werden).

***

## Bauanleitung

Zuerst den ATmega auflöten, die Markierung (kleiner Punkt) muss zur Markierung (ebenfalls kleiner Punkt) zeigen.
Danach die Kondensatoren und den Widerstand auflöten.

Mit einem Multimeter messen ob kein Kurzschluss zwischen VCC und GND besteht (mehrere 10 K Widerstand sind okay).

![PCB-Vorderseite](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/raw/master/img/DSCF7982.jpg)

![PCB-Rueckseite](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/raw/master/img/DSCF7983.jpg)

Das CC1101 kann auch schon mit der Buchsenleiste versehen werden,
***

### Programmierung des ATmega
Ich verwende einen Arduino UNO als ISP, daher beziehen sich die Beispiele darauf.
Die Verbindung ergibt sich wie folgt:

Arduino Pins |Bezeichnung Platine
-------------|-----------
3.3V         |VCC
GND          |GND
D13          |SCK
D12          |MISO
D11          |MOSI
D10          |Reset


#### Fuses
> Ext: 0xFF High: 0xD2 Low: 0xE2 [(Fuseclac)](http://www.engbedded.com/fusecalc/)

Es wird die BOD deaktiviert und auf internen Oszillator gesetzt.
_Wichtig!_ nicht die Standard Fuses aus der Arduino IDE setzen, der ATmega erwartet dann einen externen Oszillator und läuft nicht weiter.

`<Pfad zu> .\avrdude -C ..\etc\avrdude.conf -v -p m328p -P com11 -c stk500v1 -b 19200 -U lfuse:w:0xE2:m -U hfuse:w:0xD2:m -U efuse:w:0xFF:m`

Auf den Bootloader kann in diesem Fall verzichtet werden, da die Firmware ausschließlich per ISP geflasht werden kann.

#### Firmware
Die Firmware kann hier aus dem [Repo](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII) bezogen werden.

In der Arduino IDE muss Programmer "Arduino as IPS" gewählt werden.
![Arduino as ISP](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/raw/master/img/ArduinoasISP.jpg)

Der Upload der Firmware erfolgt dann mit "Hochladen mit Programmer" <STRG+Umschalt+U>
![Programmer](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/raw/master/img/ArduinoasISP_programmer.jpg)


***

### Zusammenbau

Nun muss das überflüssige WLAN-Modul aus dem S26 ausgelötet werden.
Es empfiehlt eine Heißluftstation und idealerweise sollte der Metalldeckel entfernt werden. Genau an der Stelle, an welcher der ESP8266-Chip sitzt, befindet sich ein GND-Kontakt zur Hauptplatine, der so am besten durchwärmt wird.
![PCB-Kontakte](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/master/img/PCB_Kontakte.jpg)

Nachdem die Kontakte von Lotresten befreit sind, kann die neue Platine eingelötet werden. 
![Einbau Platine](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/master/img/DSCF7965.jpg)

Aufgestecktes CC1101-Modul. Die Antenne kann noch fixiert werden.
![CC1101](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/blob/master/img/DSCF7966.jpg)

Nach dem Zusammenbau des Gehäuses kann der Anlernvorgang durch Drücken der Taste "Reboot" gestartet werden. Die Anlernprozedur wird durch langsames Blinken der grünen LED (Link) angezeigt, der Erfolg durch schnelles Blinken.

[Details zum OBI Zwischenstecker >>>](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/wiki/Details-zum-OBI-Zwischenstecker)

***
_**Der Umbau erfordert Sachverstand im Umgang mit Geräten bei 230V Netzspannung! Bitte sei dir sicher, was du da tust und handele mit ausreichender Vorsicht! Ich übernehme keine Haftung und kümmere mich nicht um hinterbliebene Anverwandte. ;-)**_