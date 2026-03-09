<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/esp32pcb/hodiny/blob/main/cas%20vecer.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/esp32pcb/hodiny/blob/main/hodiny%20svitici%20light.jpg">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>

# HODINY NA MATICOVEM DISPLEJI RIZENE SNTP Z INTERNETU VERZE 2
## hodiny na led displeji 32x8 s max7219 a ESP32-S3

Druha verze otevreneho projektu **Hodiny**, tentokrat postavena na mikrokontroleru **ESP32-S3 N16/R8** čímž se zvětšila jak FLASH na 16MB tak PS-RAM na 8 MB.
Rozmerove i funkcne je projekt stejny jako [prvni verze hodin](https://github.com/esp32pcb/hodiny) (ESP32-WROOM), meni se pouze pouzity modul a chip.
Je přidán ještě USB konektor pripojeny primo na vstup ESP32-S3 (treba pro debuging) a výstup s tranzistorem pro piezo nebo spousteni vystupu kde nestaci piny kontroleru. je pridan krystal 32.768kHz pro lepsi presnost hodin kdyz jedou bez internetu. [Popis uprav](https://github.com/esp32pcb/hodiny_v2/wiki/popis-a-upravy-pcb)



## Funkce
- webove rozhrani pro nastavovani hodin, budiku, wifi.
- cesky a slovensky kalendar
- eventy - moznost si u kazdeho dne nastavit napr. narozeniny rodinnych prislusniku
- budik prez piezo, composer na tvorbu vlastnich melodii ([piezo](https://youtu.be/Sh12l6RSNMs) musi byt pasivni)
- nastaveni wifi pomoci mobilni aplikace [ESP CONFIG](https://play.google.com/store/apps/details?id=com.techbot.smart_config)
- upgrade firmware pres OTA
- nastaveni intensity displeje podle okolniho svetla ( na to je tam ta ledka )
- cas je rizeny z SNTP
- datum a kdo ma svatek co 1 minutu
- pokud je pridan [senzor HDC1080](https://github.com/esp32pcb/hodiny/blob/main/senzorHDC1080_1.jpg) na I2C sbernici tak zobrazuje take teplotu a vlhkost
- stopky - [časomíra](https://youtu.be/6PLG5gm5gp4) 0-99s po milisekundách
## Co pripravuji
- minutka na vareni
- pokud mate nejaky napad tak sem s nim. Dole je email. Nebo na [Facebooku](https://facebook.com/ceskechytrehodiny)

## Hardware
- ESP32-S3 (N16/R8)  
- LED displej matice 8x32 s max7219
- dioda pro mereni okolniho svetla  
- (volitelne) senzor **HDC1080** na I2C sběrnici. Koupíte u mne :-)
- přidán výstup pro ovládání pieza (počítá se s budíkem) [pripojeni](https://github.com/esp32pcb/hodiny_v2/blob/main/docs/img/pripojeni%20pieza.jpg)
- cely set můžete koupit v [Hadexu](https://www.hadex.cz/m304-stavebnice-hodiny-s-esp32-s3-a-max7219---verze2/).
- nebo u mne za cenu v Hadexu, k tomu přibalím HDC1080 čidlo a piezo. Kontakt je dole.

  ## wifi
- po spusteni hodin poprve je wifi prednastavena na SSID "IOT" a password "12345678".
  Pokud si nastavite mobilni hotspot s temito parametry tak se hodiny pripoji a zacnou ukazovat cas, datum a svatky.

  ## nastaveni wifi
- wifi se nastavuje pomoci aplikace [ESP CONFIG](https://play.google.com/store/apps/details?id=com.techbot.smart_config), ktera je jak pro android a tak pro iphone
- pripojite se mobilem na 2,4 Gb sit na ktere budou pripojeny take vase hodiny. Musi byt 2.4 Gb! 5Gb ESP neumi!

- Neni li v okoli znama wifi sit zustanou hodiny tmave a svítí led v pravém horním rohu. Pozdejsi verze uz maji napis "wifi?"
- stisknete tlacitko SW2 na dobu delsi nez 5 sekund. na displeji projede napis "mobil - start smart config"
- spustite aplikaci ESPTOUCH SMARTCONFIG, vyplnite heslo k vasi wifi a stisknete connect.
- hned aktualizujte firmware pro nejnovejsi firmware.

  ## aktualizace firmware
Po připojení na WiFi si zkuste aktualizovat firmware.

## Aktualizace firmware (OTA)

Hodiny je možné aktualizovat přímo přes WiFi.

Postup:
1. Hodiny musí být připojené k internetu
2. Podržte tlačítko SW1 přibližně 5 sekund
3. Na displeji se zobrazí průběh aktualizace
4. Po dokončení se hodiny samy restartují

Není potřeba připojovat USB kabel ani nic nahrávat z počítače.

## jak se dostat na webove rozhrani hodin
- po restartu hodin se na displeji ukaze IP adresa kde naleznete webove stranky hodin. napr. IP: 192.168.1.23.
- spustite svuj oblibeny webovy prohlizec a do adresniho radku zadate jenom 192.168.1.23.
- prohlizec sice nahlasi, ze stranky jsou nezabezpecene ale klidne se na ne pripojte.
- muzete si prochazet nastaveni (casem se budou pridavat funkce)
- naleznete tam take browser, kdo to umi muze si editovat webove stranky, napr menit barvy atd.
- pokud cokoliv zkazite tak si muzete znovu upgradovat firmware pomoci SW1 a stranky se obnovi do puvodniho stavu.
- pokud si chcete hodiny pouzivat bez meho SW a zkouset si sve programy muzete obnovit muj SW na [teto strance](https://fota.vipro.cz/flash_full_fw_S3.html)

## videa k montazi stavebnice
- [youtube](https://www.youtube.com/playlist?list=PLUCHvT3VSIT987yWkEl5MOtACA3Mv07NT)