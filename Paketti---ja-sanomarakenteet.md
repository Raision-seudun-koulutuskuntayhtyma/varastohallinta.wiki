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
Sanoma voi vioittua siirrettäessä. Tästä käytetään yleisesti termiä korruptoitua (corrupt). Sen havaitsemiseksi lähetettävästä datasta, otsikoista ja mahdollisista alku-ja loppumerkeistä lasketaan sovitun algoritmin mukaan tarkiste. Yksinkertaisen tarkisteen perusteella voidaan havaita sanoman muuttuminen. Monimutkaisemman tarkisteen avulla voidaan myös korjata pieniä virheitä (ns. bittivirheet). Toisinaan varsinaisia otsikoita ei erikseen anneta, vaan tiedot tulevat aina tietyssä järjestyksessä, jolloin sanomassa on ainoastaan otsikkoon liittyvä data. Mikä data sanomassa on milloinkin kyseessä selvitetään PDU-kuvauksesta (Protocol Data Unit description).

![Tarkiste](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Tarkiste.png)

## Kapselointi
Sanoman sisälle voi sijoittaa toisen sanoman. Tätä kutsutaan kapseloinniksi (Encapsulation). Esimerkiksi lähiverkon sanoma, jota kutsutaan Ethernet-kehykseksi (frame), kuljettaa sisällään IP-pakettia (tarkkaan ottaen IP-tietosähke eli datagrammi engl. datagram). Tämä puolestaan pitää sisällään TCP-paketin, jota kutsutaan segmentiksi (segment). Kullekin tasolle kirjoitetaan oma ohjelma, joka saa tutkia vain siihen tasoon kuuluvia otsakkeita ja dataa. 

![Kapselointi](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Kapselointi.png)

## Merkkijonosanomat
Sanoma voi olla binäärinen (binary string) tai esim. heksadesimaaliluvuiksi koodattu (bin-hex coded), jolloin sanoman eri osissa eli ns. kentissä (field) voi olla eri tietotyyppien dataa. Usein päästään helpommalla kun kaikki tiedot muutetaan merkkijonoiksi (character string). Seuraavassa koodikatkelmassa on keskeisiä merkkijonojen käsittelyssä käytettäviä komentoja:

```python
# Luodaan merkkijonomuuttuja ja sijoitetaan sen arvoksi Hippopotamus
teksti = 'Hippopotamus'

# Merkkijonon kirjainmäärä saadaan selville len-funktion avulla
pituus = len(teksti)
print(pituus)

# Merkkijonsta voidaan lukea yksittäisiä merkkejä indeksin avulla. Se alkaa aina 0:sta
print('kolmas kirjain on', teksti[3-1])

# Merkki voidaan tuottaa myös merkistön ASCII- tai Unicode-koodin avulla
print(chr(44))

# Merkin ASCII-koodiston mukaisen numeroarvon selvittämien
print('h:n ASCII-arvo on', ord('h'))

# Merkkijonot ovat objekteja, joissa on useita metodeja
isolla = teksti.upper() # Muuttaa merkkijonon suuraakkosiksi
print(isolla)
s_paikka = teksti.find('s') #Etsii ensimmäisen s-kirjaimen indeksin
print('Hippopotamus-sanassa s-kirjain on', s_paikka + 1, 'kirjain vasemmalta')

# Merkkijon sisältämien merkkien tyyppiä voi myöskin tutkia metodien avulla
print('Hippopotamus koostuu aakkosista', teksti.isalpha()) # -> True
numerosarja = '123456'
print('123456 koostuu numeroista', numerosarja.isdigit()) # -> Ture
print('123456 koostuu numeroista', numerosarja.isnumeric()) # -> True
rekkari = 'CPM-186'
print('CPM-186 on aakkosnumeerinen tieto', rekkari.isalnum()) # -> False, mukana -, joka ei ole kirjain tai numero

# Merkkijonosta voidaan poistaa välilyönnit alusta tai lopusta
siivottava_merkkijono = ' Kauhea lumisade '
print(siivottava_merkkijono)
print(siivottava_merkkijono.lstrip()) # Poistetaan väli vasemmalta puolelta
print(siivottava_merkkijono.rstrip()) # Poistetaan väli oikealta puolelta
print(siivottava_merkkijono.strip()) # Poistetaan välit molemmista päistä

# Numeeroinen tieto muutetaan merkkijonoksi str-funktion avulla ja takaisin numeeriseen muotoon float- tai int-funktiolla
numero_merkkijono = str(123) # Luku -> merkkijono
liukuluku = float(numero_merkkijono) # Merkkijono -> liukuluku
kokonaisluku = int(numero_merkkijono) # Merkkijono -> kokonaisluku
print(numero_merkkijono, 'on liukulukuna', liukuluku,  'ja kokonaislukuna se on', kokonaisluku)

```

