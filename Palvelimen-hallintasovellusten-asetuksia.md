# Pääkäyttötyökalut
Debian-pohjaista palvelinta voidaan hallita SSH-yhteydellä. Linux-pääkäyttöä varten voidaan käyttää **Putty**-pääteohjelmistoa ja PostgreSQL-palvelinta voidaan pääkäyttää **PGAdmin**-ohjelmalla sekä **DBeaver**-sovelluksella.

## SSH-yhteys
Putty-ohjelmassa asetukset on tallennettu `varasto` nimiseen istuntoon (session). Isäntäkoneen nimi on `varasto.raseko.fi`ja porttinan on oletusportti `22` ja yhteystyyppinä `ssh`. SSH-asetuksiin kuuluva avain määritellään `Connection - SSH - Auth -Credentials - Private key file for authentication`. OpenSSH:lla luotu avainpari on muutettava **PuttyGen**-ohjelmalla Putty:n tukemaan muotoon.

### SSH-tunnelointi
Tunneli määritellään Putty:n asetuksissa  `Connection - SSH - Tunnels`. Tunneliksi määritellään paikallisen portin `5432` ohjaus osoitteeseen `varasto.raseko.fi:5432`, joka luo SSH Portforwarding määrityksen `L5432 varasto.raseko.fi:5432`. Määritykset tallennetaan muutosten jälkeen istuntoasetuksiin `Session` painikkeella `Save`.

## PGAdmin 4
Hallintasovellukseen luodaan uusi palvelin. `Connectio`-välilehdelle määritellään palvelimeksi `localhost` ja porttinumeroksi `5432`. `SSH Tunnel`-välilehdelle syötetään tarvittavat tiedot:
* Use SSH Tunneling -asetus päälle
* Tunnel host: `varasto.raseko.fi`
* Tunnel port: `22`
* Username: `root`
* Authentication: `Identity File`
* Identity File: OpenSSH:lla generoitu yksityisavain (ei PuttyGen versiota)

## DBeaver
Palvelimen yhteysasetuksien `Connection Seetings - Main`-sivulle määritellään palvelimen tiedot:
* Host: `localhost`
* Port: `5432


