# Käyttötapaukset
Sovelluksen käyttäjinä (Actor) ovat RASEKO:n opettajat, varastotyötekijät, opiskelijat, opintosihteerit sekä taloushallinto. Sovelluksen teknisestä ylläpidosta vastaa siirtymävaiheen jälkeen RASEKON:n tietotekniset palvelut. Tekniseen ylläpitoon kuuluvat tietokannan käyttöoikeuksien hallinta, titokannan varmuuskopiointi sekä tiivistys- ja muut huoltoajot.
Tyypillisimmät käyttötapaukset (Use Case) ilmenevät seuraavasta taulukosta:

| Käyttäjä | Toiminta | Toteutusajankohta |
|---|---|---|
Opettaja | Ostotapahtuman kirjaus | Kevät 2022
Opettaja | Tuotteen poistaminen varastokirjanpidosta | Syksy 2022
Varastotyöntekijä | Vanhojen nimikkeiden vieminen varastoon | Kevät 2022
Varastotyöntekijä | Tavaran lainaus | Kevät 2022
Varastotyöntekijä | Tavaran palautus | Kevät 2022
Varastotyöntekijä | Varastoinventaario | Syksy 2022
Varastotyöntekijä | Tavarakuvaston ylläpito | Kevät 2022
Opintosihteeri | Opiskelijakortin tulostus | Kevät 2022
Opiskelija | Lainauskuitin tulostus | Kevät 2022, sähköinen syksy 2022
Opiskelija | Palautuskuitn tulostus | Kevät 2022, sähköinen syksy 2022
Taloushallinto | Kalustoluettelo | Syksy 2022

# Transaktiot
Varastokirjanpitoon liittyvät tapahtumat ovat aina kaksivaiheisia: jokaisessa varastotaphtumassa on lähde- ja kohdevarasto, joiden saldoja tapahtuma muuttaa. Varastot määritellään seuraavasti:

1. Ostot: Uudet harnkitut tavarat tulevat tästä varastosta
2. Vanha kalusto: Fyysisissä varastoissa olevat vanhat työkalut ja tarvikkeet tulevat tästä varastosta
3. Työkaluvarasto: Varastokirjanpitoon tuodut työkalut
4. Tarvikevarasto: Varastokirjanpitoon kirjatut tarvikkeet tai kemikaliotuotteet
5. Opiskelija:Jokainen opiskelija on varasto, johon lainattu työkalu kirjataan
6. Käyttö: Käyttöön otetut tarvikkeet ja kemikaliotuotteet poistuvat varastosta tätä kauta
7. Poistettu: Rikkoutuneet tai muusta syystä varastoista poistetut tavart kirjataan tähän varastoon

Kuhunkin em. varastoon voidaan tarvittaessa luoda hyllypaikkoja tavaroiden fyysisen sijainnin tallentamista varten. Työkalu- ja tarvikevarastoja voidaan tarvittaessa luoda osastokohtaisesti.

Transaktion pakolliset tiedot:
* Lähdevarasto
* Kohdevarasto
* Tavara
* Määrä
* Aikaleima

Transaktion lisätiedot
* Lähdevaraston hyllypaikka
* kohdevaraston hyllypaikka
* suunniteltu palautuspäivä (oletus kuluva päivä)

## Esimerkki transaktiosta

Seuraavassa koodikatkelmassa on esimekki varastotapahtuman kirjaamisesta varastotapahtuma-tauluun

``` sql

-- VARASTOTAPHTUMAN LAINAUS KIRJAAMINEN VARASTOTAPAHTUMA-TAULUUN

BEGIN;

-- Luodaan muuttuja arkistointitunnusta (UUID) varten
DECLARE arkistointitunnus UUID = uuid_generate_v4();

-- Otetaan tavara KoTu:n työkaluvarastosta (varasto 4)
INSERT INTO varastotapahtuma(id, varasto, tuote, maara)
VALUES(arkistointitunnus, 4, 'TK2655A', -1);

-- Pannaan tavara opiskelijan 360228 varastoon
INSERT INTO varastotapahtuma(id, varasto, tuote, maara)
VALUES(arkistointitunnus, 360228, 'TK2655A', 1);

```

