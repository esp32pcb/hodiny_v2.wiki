# aktualizace firmware
9.3.2026
>1.59
Co je nove:
- plny budik s pohodlnym webovym nastavenim,
- composer vlastnich melodii,
- plynulejsi a lepe vyladeny zvuk,
- hodinove pipnuti i test tonu maji stejnou globalni hlasitost jako budik.


22.2.2026
>1.58 - hlavni novinky

## Nova stranka "Nastaveni hodin" (web UI).
* Kalibrace podsviceni:
korekce ambient senzoru (offset)
okamzita aplikace jasu
* Nastaveni zobrazeni casu:
24h / 12h format
zapnuti/vypnuti zobrazeni ambient intenzity
* nastaveni rychlosti rolovani textu
* Nocni rezim:
zapnuti/vypnuti
zacatek a konec vcetne minut
samostatny nocni jas (0-15)
* Nastaveni letniho/zimniho casu:
EU automaticky
bez zmeny casu
vlastni POSIX pravidlo
napoveda s datumy prechodu pro aktualni rok
* WiFi nastaveni primo z webu:
scan siti
vyber SSID nebo rucni zadani
ulozeni noveho WiFi a restart
* Opravy a vylepseni:
opravene dny v tydnu v kalendari eventu
v seznamu eventu se nezobrazuje rok (prehlednejsi)
robustnejsi nacitani config.ini - zachyt prázdneho/neplatneho souboru


19.2.2026
> V1.57
Firmware obsahuje webovou Spravu eventu, kde lze jednoduse pridavat a mazat udalosti (napr. narozeniny, vyroci, pripominky) pro konkretni datum.
Eventy se ukladaji lokalne do events.json ve SPIFFS a po ulozeni se okamzite projevi ve webovem seznamu i v chovani hodin.

Jak to funguje:

v menu otevres stranku eventy
vyberes datum a zadas text (do 50 znaku)
po ulozeni se event zapise do SPIFFS a zobrazi se v seznamu
event lze kdykoli smazat tlacitkem Smazat
Jak se eventy projevuji na hodinach:

hodiny pravidelne nacitaji eventy pro aktualni den
pri zobrazovani data se podle interni logiky strida standardni svatek a text eventu
pokud pro dany den event neexistuje, zobrazi se bezny rezim (svatek/datum)

28.1.2026
> V1.56
Stahnete si novy FW pomocí tlačítka SW1 drzet 5s.

ale

POKUD VAM HODINY PRESTALY UKAZOVAT SVATKY TAK JE POTREBA STAHNOUT A PREFLESHOVAT FIRMWARE.
Presli jsme pod jinou domenu pro OTA upgrade. Novy FW si nahrajete pohodlne z [webu](https://esphodiny.eu/flash_full_fw_S3.html) pres usb kabel.
[Videonavod](https://youtu.be/ImiZ511ttPk?si=vt9EFZoz0ACNiSPn) je stejny jako u hodin verze 1. Nezpomente si hned stahnout novy FW prez OTA pomoci tlacitka SW1 (drzet 5s).
* prechod pod jinou domenu u OTA, svatku a [flashovani cisteho FW](https://esphodiny.eu/flash_full_fw_S3.html). 
* predelan i2c a HDC10870 driver Ted se da pripojit a odpojit senzor za provozu.


1.10.2025 
> V1.54
* web: informace o systemu, nastaveni hodin (zatim intenzita displeje) browser (editace souboru)
* ceske a slovenske svatky
* fix resetovani hodin neni li hdc1080 senzor

28.9.2025 
> V1.53
* uvodni firmware ktery se [naflashuje](https://esphodiny.eu/flash_full_fw_S3.html) pri reinstalaci hodin
