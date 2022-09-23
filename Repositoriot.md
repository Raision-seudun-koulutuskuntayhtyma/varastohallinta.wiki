# Ryhmien repositoriot

| Ryhmä | Jäsenet | Repositorion URL |
|---|---|---|
1 | Anna, Baban, Joonas T, Jouni, Sergey, Tino | [https://github.com/SergeiVasilyev/VarastohallintaR1](https://github.com/SergeiVasilyev/VarastohallintaR1)
2 | Aleksi, Anne, Claus, Juhani, Karita, Petri L | [https://github.com/KaritaLaine/Varastonhallinta](https://github.com/KaritaLaine/Varastonhallinta)
3 | Jani, Janne, Juha, Petri P, Verneri, Wisam | [https://github.com/janlevea-git/Varastonhallinta-R3](https://github.com/janlevea-git/Varastonhallinta-R3)
4 | Aleksanteri, Ben, Joonas P, Jussi, Roni, Tomas | [https://github.com/BenLindstrom/Varastonhallinta](https://github.com/BenLindstrom/Varastonhallinta)

# Tarvittavat komponentit
Sovelluksessa tarvittavat keskeiset komponentit ovat samalla `development`-haaran alle luotavien haarojen nimiä. Tärkeimmät komponentit ovat seuraavan listan mukaisia:

* Tietokanta
* Käyttöliittymät (UI-suunnittelu) -> hakutoiminnot, lainaus, palautus 
* Opiskelijakorttien tulostus -> kuva + viivakoodi + NFC
* Työkalujen / tarvikkeiden kuvausohjelma -> OpenCV
* Kuvastojen tulostus -> bulkkitavaroiden viivakoodien hakeminen
* Raportit -> varastossa, lainassa, hälytysraportit, inventointipohjat
* Automaatio -> viestit opiskelijoille ja opettajille palauttamattomista lainoista
* Opiskelijatietojen lukeminen AD:sta -> PowerShell ks. [https://github.com/MikaVainio/Powershell](https://github.com/MikaVainio/Powershell)
* Valttikorttitietojen lukeminen (Rakennus- ja sähköosaston opiskelijoiden käyttämä työmaakortti)
* Kuitit -> lainauksen ja palautuksen kuittaus paperi / sähköposti

## Haarojen luominen
Tuotannossa oleva koodi -> Master 

Sovelluskehityksen päähaara -> Development

Alihaarat -> Development - komponentti

Kaikkiin alihaaroihin luodaan lyhyt `md`-tiedosto, jossa kerrotaan, mitä haara pitää sisällään. Kun se siirretään versionhallintaan `Commit`-komennolla, saadaan luotua haara ennen kuin siihen ruvetaan tallentamaan ohjelmakoodia. MD-tiedostossa voi olla myös tietoja tekijöistä tai projektinhallintaan liittyviä tietoja. Python-koodi moduleittain ja niihin liittyvät testauskoodi omina moduleinaan. Funktioista ja luokista kuvaukset projektin Wiki-sivuille. Muista kommentoida ja käyttää Docstring-työkalua!

# Erilliset työkalut
Varastohallintaan liittyvät erilliset työkalut, joilla luodaan työkalukuvastot tai tulostetaan ohjelman testauksessa tarvittavat opiskelijakortit löytyvät  [Warehouse Tools](https://github.com/Raision-seudun-koulutuskuntayhtyma/WarehouseTools) repositoriosta.

