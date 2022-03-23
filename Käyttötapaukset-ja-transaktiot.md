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
Opiskelija | Palautuskuitin tulostus | Kevät 2022, sähköinen syksy 2022
Taloushallinto | Kalustoluettelo | Syksy 2022
Kaikki | Tuotehaku | Varastomies kevät, muut syksy 2022

# Transaktiot
Varastokirjanpitoon liittyvät tapahtumat ovat aina kaksivaiheisia: jokaisessa varastotaphtumassa on lähde- ja kohdevarasto, joiden saldoja tapahtuma muuttaa. Varastot määritellään seuraavasti:

1. Ostot: Uudet hankitut tavarat tulevat tästä varastosta
2. Vanha kalusto: Fyysisissä varastoissa olevat vanhat työkalut ja tarvikkeet tulevat tästä varastosta
3. Työkaluvarasto: Varastokirjanpitoon tuodut työkalut
4. Tarvikevarasto: Varastokirjanpitoon kirjatut tarvikkeet tai kemikaliotuotteet
5. Opiskelija: Jokainen opiskelija on varasto, johon lainattu työkalu kirjataan
6. Käyttö: Käyttöön otetut tarvikkeet ja kemikaliotuotteet poistuvat varastosta tätä kautta
7. Poistettu: Rikkoutuneet tai muusta syystä varastoista poistetut tavarat kirjataan tähän varastoon

## Esimerkkejä varastotapahtumista
Seuraavassa taulukossa on esimerkkejä Kone- ja tuotantotekniikan 

![Käyttäjät ovat myös varastopaikkoja](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/ERUserIsClient.png)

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
Seuraavassa taulukossa on esimerkkejä Kone- ja tuotantotekniikan (KoTu)

Seuraavassa koodikatkelmassa on esimerkki varastotapahtuman kirjaamisesta varastotapahtuma-tauluun kun tietokantana on **PostgreSQL**

``` sql
-- VARASTOTAPAHTUMAN LISÄÄMINEN 

DO $$
-- Luodaan arkistointitunnus (Universally Unique Identifier)
DECLARE
    arkistotunnus uuid = uuid_generate_v4();
	
BEGIN
	-- Otetaan tuote lähdevarastosta (KoTu:n työkaluvarasto)
    insert into varastotapahtuma (id, varasto, tuote, maara)
	values (arkistotunnus, 4, 'Kotu-17003', -1);
	
	-- Lisätään tuote kohdevarastoon (opiskelija 360255)
	insert into varastotapahtuma (id, varasto, tuote, maara)
	values (arkistotunnus, 360255, 'Kotu-17003', 1);
END $$;

```
Arkistotunnuksen avulla transaktion molemmat tietueen lisäämiset yhdistetään toisiinsa. Arkistotunnusta tarvitaan myös sähköisten kuittien luomisessa. Tämä tekee palautuskuittien väärentämisestä lähes mahdotonta. Arkistotunnukseen tietotyyppi PostgreSQL-esimerkissä on `UUID`. Se on maailman laajuisesti yksilöllinen tunnus (Universally Unique Identifier). Microsoft SQL Server käyttää vastaavaa tunnistetta, josta käytetään lyhennettä GUID (Globally Unique Identifier). PostgreSQL tarjoaa useita vaihtoehtoisia tapoja luoda näitä tunnisteita. Ne luodaan jonkin UUID-funktion avulla. Funktioiden käyttäminen edellyttää UUID-laajennuksen asentamista `CREATE EXTENSION "uuid-ossp"`.

PostgreSQL tukee versiosta 11 alkaen proseduureja, joissa voi käyttää tapahtumankäsittelykomentoja. Niitä käyttäen voidaan luoda esim. seuraava proseduuri hoitamaan varastosiirtoja:

```sql

create procedure varastosiirto(
	-- Variable declarations
	lahdevarasto int,
	kohdevarasto int,
	tuote character varying,
	maara real,
	arkistotunnus uuid = uuid_generate_v4()
)

language sql
as $$
begin
	-- Otetaan tuote lähdevarastosta
    insert into varastotapahtuma (id, varasto, tuote, maara)
	values (arkistotunnus, lahdevarasto, tuote, -1 * maara);
	
	-- Lisätään tuote kohdevarastoon
    insert into varastotapahtuma (id, varasto, tuote, maara)
	values (arkistotunnus, lahdevarasto, tuote, maara);
	
	commit;
end;$$
```
Tietokanta voidaan rakentaa myös siten, että on vain yksi lainassa olevien tuotteiden varasto, jolloin tarvitaan asiakas- ja varastomies-tiedot:

![Yksi varastopaikka lainassa oleville tavaroille](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/docs/pictures/ERUserIsClient.png)