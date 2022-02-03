# Sanomanvälitys
Asiakas-palvelin-sovelluksissa (Client-Server Application) asiakas ja palvelin keskustelevat verkon kautta käyttäen erilaisia sanomarakenteita.

## Vakiomittainen sanoma
Yksinkertaisin rakenne on vakiomittainen sanoma. Siinä on aina tietty määrä merkkejä, esim 30 merkkiä. Jos lähetettävän tiedon eli ns. hyötykuorman pituus on lyhyempi, sen perään lisätätään täytemerkkejä (padding). Käytettävä täytemerkki määritellään. Se voi olla esim. NULL-merkki, välilyönti tai jokin erikoismerkki, kuten asteriski (*).

![Vakiomittainen sanoma](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Vakiomittainen.png)

## Alku- ja loppumerkillä rajoitettu sanoma
Sanoman alussa on sovittu alkumerkki, yleensä jokin erikoismerkki. Sanoman viimeisenä merkkinä toinen sovittu merkki. Joissakin tapauksissa käytetään samaa erikoismerkkiä sekä alku- että loppumerkkinä.

![Alku- ja loppumerkeillä varustettu sanoma](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/AlkuJaLoppumerkki.png)

## Otsikoitu sanoma
Useita eri tietoja sisältävä sanoma luodaan usein käyttämällä otsikko-data-rakennetta (header-data). Jos otsikon jälkeen tulevan tiedon pituus on etukäteen tiedossa, ei tarvita erillistä pituustietoa. Esim. kyseessä on vaikkapa 32 bittinen kokonaisluku, silloin ei tarvitse erikseen kertoa datan pituutta. Jos taas tieto on esim. merkkijono Etunimi, pituus ilmoitetaan otsikon jälkeen: Etunimi 4 Mari. Etunimi on otsikko, 4 on merkkijonon pituus ja varsinainen data on "Mari".

![Otsikko ja data -rakenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/OtsikkoJaData.png)

## Tarkisteet
Sanoma voi vioittua siirrettäessä. Tästä käytetään yleisesti termiä korruptoitua (corrupt). Sen havaitsemiseksi lähetettävästä datasta, otsikoista ja mahdollisista alku-ja loppumerkeistä lasketaan sovitun algoritmin mukaan tarkiste. Yksinkertaisen tarkisteen perusteella voidaan havaita sanoman muuttuminen. Monimutkaisemman tarkisteen avulla voidaan myös korjata pieniä virheitä (ns. bittivirheet).

![Tarkiste](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Tarkiste.png)

## Kapselointi
Sanoman sisälle voi sijoittaa toisen sanoman. Tätä kutsutaan kapseloinniksi (Encapsulation). Esimerkiksi lähiverkon sanoma, jota kutsutaan Ethernet-kehykseksi (frame), kuljettaa sisällään IP-pakettia (tarkkaan ottaen IP-tietosähke eli datagrammi engl. datagram). Tämä puolestaan pitää sisällään TCP-paketin, jota kutsutaan segmentiksi (segment). Kullekin tasolle kirjoitetaan oma ohjelma, joka saa tutkia vain siihen tasoon kuuluvia otsakkeita ja dataa. 

![Kapselointi](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Kapselointi.png)

