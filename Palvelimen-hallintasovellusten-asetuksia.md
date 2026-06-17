# Pääkäyttötyökalut
Debian-pohjaista palvelinta, johon sovellus on asennettu, voidaan hallita SSH-yhteydellä. Linux-pääkäyttöä varten voidaan käyttää **PuTTY**-pääteohjelmistoa ja PostgreSQL-tietokantapalvelinta voidaan pääkäyttää **PGAdmin**-ohjelmalla sekä **DBeaver**-sovelluksella. Ne on asennettu Vainion työasemalle ja tunnukset ja salasanat löytyvät työpisteen arkistokaapista.

## SSH-yhteys
PuTTY-ohjelmassa asetukset on tallennettu `varasto` nimiseen istuntoon (session). Isäntäkoneen nimi on `varasto.raseko.fi`ja porttina on oletusportti `22` ja yhteystyyppinä `ssh`. SSH-asetuksiin kuuluva avain määritellään `Connection - SSH - Auth -Credentials - Private key file for authentication`. OpenSSH:lla luotu avainpari on muutettava **PuttyGen**-ohjelmalla Putty:n tukemaan muotoon.

### Avaimen generointi
Avaimen voi generoida esim. `Git Bash`-terminaalissa komennolla `ssh-keygen -t ed25519 -C "etunimi.sukunimi@raseko.fi"`
Tämä luo OpenSSH-avainparin. Ne ladataan Putty-yhteyksiä varten `PuttyGen`-ohjelmaan joka luo niistä PuTTY-yhteensopivan version. Lataus tapahtuu `Load`-painikkeella. Jotta OpenSSH-avaimet näkyvät tiedostosuodattimeksi pitää valita kaikki tiedostot (All files).

> Avainta käytetään SSH-yhteyksissä palveimen `root`-tunnuksella, ei avaimen metatidoissa olevalla henkilön nimellä. Avaimet löytyvät varmuuskopioituina tikulta Vainion kaapista. OpenSSH-avaimet ovat:
* palvelimen konfiguraatioon liitetty julkinen avain on tiedostossa `OpenSSH-avaimet.txt`
* `mikavuusinpublic` julkinen avain
* `mikavuusin.ppk` puTTY-yhteensopiva yksityisavain
* `OpenSSH-avaimet.txt`-tiedostoon on tallennettu yksityisavaimen käyttöön tarvittava tunnuslause (pass phrase), sekä tietokantapalvelimen pääkäyttäjän salasana
* `pgadminpw.txt` tietokantapalvelimen pääkäyttäjän salasanan sisältävä tiedosto


### SSH-tunnelointi
Tunneli määritellään Putty:n asetuksissa  `Connection - SSH - Tunnels`. Tunneliksi määritellään paikallisen portin `5432` ohjaus osoitteeseen `varasto.raseko.fi:5432`, joka luo SSH Portforwarding määrityksen `L5432 varasto.raseko.fi:5432`. Määritykset tallennetaan muutosten jälkeen istuntoasetuksiin `Session` painikkeella `Save`.

## PGAdmin 4
Hallintasovellukseen luodaan uusi palvelin. `Connection`-välilehdelle määritellään palvelimeksi `localhost` ja porttinumeroksi `5432`. Lisäksi annetaan hallintatietokannan nimi `postgres`, pääkäyttäjän tunnus `postgres` ja sille määritelty salasana.

`SSH Tunnel`-välilehdelle syötetään tarvittavat tiedot:
* Use SSH Tunneling -asetus päälle
* Tunnel host: `varasto.raseko.fi`
* Tunnel port: `22`
* Username: `root`
* Authentication: `Identity File`
* Identity File: OpenSSH:lla generoitu yksityisavain (ei PuttyGen versiota)

## DBeaver
Palvelimen yhteysasetuksien `Connection Seetings - Main`-sivulle määritellään palvelimen tiedot:
* Host: `localhost`
* Port: `5432`
* Database: `postgres`, `Show all databases`
* Authentication: `Databse Native`
* Username : `postgres` 
* Password: postgres-tunnuksen salasana

SSH-sivulle syötetään seuraavat tiedot:
* Host/IP: `varasto.raseko.fi`
* Port: `22`
* User Name: `root`
* Authentication Method: `Public Key`
* Private Key: PuttyGen-versio yksityisavaimesta (`.ppk`-tiedosto)
* Passphrase: Yksityisavaimeen liitetty tunnuslause



