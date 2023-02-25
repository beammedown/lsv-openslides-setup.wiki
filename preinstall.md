# Vor der Installation

## Inhaltsterzeichnis

- [URL konfigurieren](#url-konfigurieren)
- [Domain vs Subdomain](#domain-vs-subdomain)
- [Domain vorbereiten](#domain-vorbereiten)
- [Subdomain vorbereiten](#subdomain-vorbereiten)

## URL konfigurieren

Es gibt zwei Möglichkeiten, das Programm über eine URL aufrufbar zu machen.

Dafür kannst du entweder eine Domain, oder eine Subdomain verwenden.

### Domain vs Subdomain

Als erstes muss eine Subdomain angelegt werden.

Was ist eine Subdomain?

Normalerweise, wenn man eine Webseite aufruft, tippt man in seinen Browser (Chrome, Firefox, Edge, etc.) bspw. <span style="color:pink">https://</span><span style="color:green">example</span><span style="color:orange">.de</span> ein. Nehmen wir das mal auseinander:

> <span style="color:pink">https://</span>

Dieser Teil stellt das Protokoll für den Browser fest. Es gibt auch die Variation http:// Wenn du diese Version siehsts, solltest du auf keinen Fall persönliche Informationen eingeben! Diese Verbindung ist nicht sicher. Für weitere Informationen kannst du dir den [Wikipedia Artikel über HTTP](https://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol) durchlesen.

> <span style="color:orange">.de</span>

Das ist eine Top Level Domain (oft auch kurz als TLD). Diese TLD ist der Teil hinter dem letzten Punkt. Das ist eine Art Zuordnung, wo deine Anfrage hingesteuert werden soll. Die TLD ".de" ist eine Abkürzung für "Deutchland". Das heißt deine Anfrage wird an die deutsche Top Level Domain (Denic) administration weitergeleitet, die alle IP-Adressen allen Webseiten kennt, die mit ".de" enden.

> <span style="color:green">example</span>

Das ist die Fully Qualified Domain Name (FQDN). Auf Deutsch heißt das einfach, dass das der Vollständig qualifizierter Webseitenname ist. Das zeigt also letzendlich auf deinen Server, der im Hintergrund deine Webseite anzeigt, wenn du die Webseite aufrufst aufrufst.

Was ist jetzt also eine Subdomain?

Eine Subdomain ist, wenn du vor deiner Domain und nach dem Protokoll einen weiteren Punkt setztst.

BEISPIELE:

> <https://subdomain.vollständigedomain.TLD> \
> <https://mail.beispiel.de> \
> <https://subdomain.beispiel.de>

### Domain vorbereiten

TODO

### Subdomain vorbereiten

Für die detailierte Anleitung für deine Umgebung wähle bitte deinen Host aus:

- [Strato](#strato)
- [netcup](#netcup)
- [1&1 / IONOS](#ionos)
- [Hetzner](#hetzner)

### Strato

1. Melde dich auf deiner [Strato Administrationsseite](https://www.strato.de/apps/CustomerService#/skl) an.
2. Gehe auf das Paket, in dem die Domain registriert ist.
3. Gehe "Domains" und dann auf "Domainverwaltung".
4. Klicke bei der Domain, für die du eine Subdomain anlegen möchtest auf das Zahnrad.
5. Gib in das Feld Subdomain anlegen den Namen für die Subdomain ein.
6. Klicke auf anlegen
7. Gehe zurück zur "Domainverwaltung"
8. Falte die Liste unter der Domain aus, bei der alle Subdomains gelistet sind.
9. Klicke auf deine Subdomain. Gehe zu "DNS".
10. Klicke auf "verwalten" beim "A-Record".
11. Wähle eigene IP-Adresse aus.
12. Gib in dem Feld mit den Punkten die IP-Adresse deines Servers an. Die IP-Adresse ist jene, mit der du dich bei deinem Server verbindest.

### Netcup

***

TODO

### Ionos

***

TODO

### Hetzner

***

TODO
