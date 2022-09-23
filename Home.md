# Varastohallintasovellukseen liittyviä ohjeita
Tälle sivulle on koottu erilaisia linkkejä ja aineistoja, joita tarvitaan sovelluksen suunnittelussa ja toteutuksessa.

## Viivakoodilukulaitteen ohjelmointi
Sovelluksen suunnittelua ja testausta varten on hankittu Zebex Z-3100 viivakoodilukijoita. Niitä voidaan ohjelmoida käyttämään erilaisia kieli- ja tiedonsiirtoasetuksia sekä viivakoodien ominaisuuksia. Ohjelmointiopas löytyy [valmistajan tukisivulta](https://www.zebex.com/en/support/download/?tid=0&pid=10). Ohjelmointiopas on myös tallennettu tämän repositorion **docs**-hakemistoon.

## RFID-lukijan ohjelmointi
RFID (Radio Frequency Identification) on teknologia, jonka avulla voidaan lukea langattomasti pieniä yksilöllisellä tunnisteella varustettuja muistipiirejä. Piirit saavat tarvitsemansa viraan lukulaitteen lähettämistä radioaalloista. Muistien tietoja voidaan tarvittaessa myös muuttaa, tiedot voidaan salata tai tietojen muuttaminen voidaan estää. Käyttäjän tunnistuksessa käytettävien RFID-korttien testaamista varten hankittiin Vellemanin testaussarja, jonka tukisivuilta voi ladata tuotteeseen ja sen ohjelmointiin liittyvät [manuaalit](https://www.velleman.eu/support/downloads/?code=K8019).

## Tietoa viivakoodeista
Yksinkertaisin valinta viivakoodiksi olisi 3/9-koodi. Koodi 128 tarjoaa kehittyneemmän virheenkorjauksen. [3/9 koodin Wikipedia-sivulla](https://en.wikipedia.org/wiki/Code_39) on kuvattu koodin rakenne ja virheenkorjaus. [Koodi 128:n Wikipedia-artikkelissa ](https://en.wikipedia.org/wiki/Code_128) on puolestaan kuvattu hieman kehittyneempi menetelmä koodata aakkosnumeerista tietoa viivakoodiksi.

### Valmiita Python-kirjastoja viivakoodien luomiseen

[Suomalainen kirjasto vuodelta 2014](https://pypi.org/project/viivakoodi/)

[Tuoreempi kirjasto](https://pypi.org/project/python-barcode/)

[Viivakoodiprojektiblogi](https://blog.jonasneubert.com/2019/01/23/barcode-generation-python/)

Internetistä löytyy joukko sivustoja, joiden avulla voi luoda ja tulostaa viivakoodeja. [Tästä pääsee yhteen sivustoista.](https://barcode.tec-it.com/)

> :warning: Valmiissa Python-kirjastossa ei ole noudatettu hyvää ohjelmointitapaa ulkoisten kirjastojen latauksen suhteen. Tästä syystä koodin muuttaminen exe-tiedostoksi ei suoraan onnistu. Siitä syystä kannattaa käyttää omaa kirjastoa viivakoodin tuottamiseen. Esim. meidän oma kirjastomme [Code 128 viivakoodi](https://github.com/Raision-seudun-koulutuskuntayhtyma/WarehouseTools/blob/main/code128Bcode.py)

## Tietoa etäluettavista Mifare-tunnisteista
Projektia varten hankittiin lähietäisyydeltä luettavia kortteja. Niitä voidaan lukea joko erillisellä RFID-lukulaitteella tai kännykän NFC-sirun (Near Field Communication) avulla. Korteissa käytetään Mifaren Classic piiriä, jonka tallennuskapasiteetti on 1 kB. [lisätietoja Wikipediasta](https://en.wikipedia.org/wiki/MIFARE).

## NFC-ohjelmointi
Keskitason ja sitä kalliimmissa Android-laitteissa on NFC-siru. Johdatus sirua hyödyntävien sovellusten ohjelmointiin löytyy [Android-kehittäjien sivustosta](https://developer.android.com/guide/topics/connectivity/nfc/nfc). Android puhelimen Chrome-selain tukee myös NFC:n käyttöä web-sovelluksesta käsin. [web.dev blokista](https://web.dev/nfc/) löytyy aiheeseen johdatteleva artikkeli.

## Ohjeet kännykän näytön jakamiseen
[Android-puhelimen näytön jakaminen](https://paper.dropbox.com/doc/Android-laitteen-nayton-peilaus-PC-koneeseen--BbNiNT7LIFoATSF2P4sZJO09AQ-zuBHumKhDtZwLO3re0Z9o)