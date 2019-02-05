# HM-LC-Sw1-Pl-DN-R1_S26
## Achtung, Platine ist noch nicht getestet. Projekt befindet sich aktuell in der Evaluierungsphase!
### Umbau des [Sonoff S26 Zwischenstecker](https://www.itead.cc/sonoff-s26-wifi-smart-plug.html) zum HM-LC-Sw1-Pl-DN-R1_S26

Die Idee stammt letztlich aus einer Anfrage im [Homematic-Forum](https://homematic-forum.de/forum/viewtopic.php?p=479302#p479302), den Zwischenstecker nativ in die 868MHz Infrastruktur von HM einzubinden.
Da der kleinere OBI WiFi-Stecker schlecht verfügbar ist, bot es sich an, eben diesen Stecker umzubauen und durch eine selbst entwickelte Platine, bestückt mit ATmega und einem CC1101 Funkmodul auf der Basis von AskSin++ zu betreiben. 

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

~8,3 cm Draht als Antenne (auf die mitgelieferte Helixantenne sollte verzichtet werden.

***

## Bauanleitung

Zuerst den ATmega auflöten, die Markierung (kleiner Punkt) muss zur Beschriftung U1 zeigen.
Danach die Kondensatoren und den Widerstand auflöten.

Mit einem Multimeter messen ob kein Kurzschluss zwischen VCC und GND besteht (mehrere 10 K Widerstand sind okay).

todo: stiftleiste löten

todo: Bild fertige Platine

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
> Ext: 0xFF High: 0xD2 Low: 0xE2

Es wird die BOD deaktiviert und auf internen Oszillator gesetzt.
_Wichtig!_ nicht die Standard Fuses aus der Arduino IDE setzen, der ATmega erwartet dann einen externen Oszillator und läuft nicht weiter.

`<Pfad zu> .\avrdude -C ..\etc\avrdude.conf -v -p m328p -P com11 -c stk500v1 -b 19200 -U lfuse:w:0xE2:m -U hfuse:w:0xD2:m -U efuse:w:0xFF:m`

`<Pfad zu> .\avrdude -C ..\etc\avrdude.conf -v -p m328p -P com11 -c stk500v1 -b 19200 -U flash:w:..\..\..\arduino\avr\bootloaders\atmega\ATmegaBOOT_168_atmega328_pro_8MHz.hex`

#### Firmware
Die Firmware kann hier aus dem [Repo](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII) bezogen werden.
todo: Beschreibung, Hexfile erzeugen, per ISP flashen

***

### Zusammenbau

todo: Beschreibung

Nun muss das überflüssige WLAN-Modul aus dem S26 ausgelötet und die neue Platine eingelötet werden. 


todo: Bild Antennenlage

Nach dem Zusammenbau kann der Anlernvorgang durch langes Drücken der Taste "Reboot" gestartet werden. Die Anlernprozedur wird durch langsames Blinken der grünen LED (Link) angezeigt, der Erfolg durch schnelles Blinken.

[Details zum OBI Zwischenstecker >>>](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_OBII/wiki/Details-zum-OBI-Zwischenstecker)

***
_**Der Umbau erfordert Sachverstand im Umgang mit Geräten bei 230V Netzspannung! Bitte sei dir sicher, was du da tust und handele mit ausreichender Vorsicht! Ich übernehme keine Haftung und kümmere mich nicht um hinterbliebene Anverwandte. ;-)**_