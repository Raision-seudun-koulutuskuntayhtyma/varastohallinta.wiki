# Sanomanvälitys
Asiakas-palvelin-sovelluksissa (Client-Server Application) asiakas ja palvelin keskustelevat verkon kautta käyttäen erilaisia sanomarakenteita.

## Vakiomittainen sanoma
Yksinkertaisin rakenne on vakiomittainen sanoma. Siinä on aina tietty määrä merkkejä, esim 30 merkkiä. Jos lähetettävän tiedon eli ns. hyötykuorman pituus on lyhyempi, sen perään lisätätään täytemerkkejä (padding). Käytettävä täytemerkki määritellään. Se voi olla esim. NULL-merkki, välilyönti tai jokin erikoismerkki, kuten asteriski (*).

![Vakiomittainen sanoma](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/Vakiomittainen.png)


