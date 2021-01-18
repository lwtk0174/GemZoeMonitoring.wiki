# Standaard is iedere Grafana server geconfigureerd via HTTP

### Hoe zorgen we ervoor dat we een SSL certificaat kunnen toevoegen zodat we een beveiligde HTTPS verbinding kunnen realiseren? Daarvoor is deze page.



### Stap 1. Regel een SSL certificaat.

SSL certificaat kan worden aangedragen door netwerkbeheer zelf of door functioneel beheer.

### Stap 2. Download OpenSSL

Standaard worden de SSL bestanden geleverd in het format .pfx
Dit moeten we omzetten tot .pem files zodat de key en het certificaat herkent kunnen worden door Grafana.

[Download link naar OpenSSL](https://wiki.openssl.org/index.php/Binaries)

### Stap 3. Kopieer en aanpassen defaults.ini file

Om HTTPS aan te zetten voor Grafana op een Windows installatie moeten we naar de GrafanaLabs map gaan op de schijf waarop Grafana is geïnstalleerd.
Kopieer dit bestand en plak het in dezelfde folder, pas daarna de naam aan naar `custom.ini`.

![custom.ini folder](https://cdn.discordapp.com/attachments/758608736268320773/800675403097964554/unknown.png)

### Stap 4. Omzetten van .pfx naar .pem

Verplaats ten eerste je `.pfx` certificaatnaam naar de installatie map van Grafana en OpenSSL. Vervolgens run je de volgende commands in de opdrachtprompt om de juiste files te krijgen:

Exporteren van de private key: `openssl pkcs12 -in certname.pfx -nocerts -out key.pem -nodes`
Exporteren van het certificaat: ` openssl pkcs12 -in certname.pfx -nokeys -out cert.pem`
Ontmantelen van het wachtwoord van de private key: `openssl rsa -in key.pem -out server.key `

Als er op een moment gevraagd wordt om een wachtwoord, voer dan het bijgeleverde wachtwoord van de key mee.

### Stap 5. Aanpassen van custom.ini

Nu moeten we alleen nog Grafana configureren zodat het openstaat voor HTTPS.
Ga naar `custom.ini` en open het bestand in een texteditor. Pas daarna de corresponderende velden aan naar het volgende:

Protocol (http or https)
protocol = https

https certs & key file

cert_file = locatie van het certificaat bestand |
    cert_key = locatie van het privatekey bestand

### Stap 6. Restart de Grafana service

Na het restarten kan je nu via https://jouwcertificaatnaam:3000 de Grafana server aanroepen.
