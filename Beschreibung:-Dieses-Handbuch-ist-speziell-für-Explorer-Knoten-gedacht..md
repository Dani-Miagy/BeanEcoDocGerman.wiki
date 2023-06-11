---
Beschreibung: Dieses Handbuch ist speziell für Explorer-Knoten gedacht.
---

# Upgrade-Anleitung (Explorer-Knoten)

Da wir keine Snapshots für Explorer-Datenbanken hosten, sind einige zusätzliche Schritte erforderlich, um von V1.0.0 auf V2.0.0 zu aktualisieren.

### Schritt 1 – Stoppen Sie alle laufenden Container

„
sudo docker stop $(sudo docker ps -q)
„

### Schritt 2 – Rufen Sie das neueste Schnellstartskript ab

„
cd <zum Quickstart.sh-Speicherort>
wget -O quickstart.sh https://raw.githubusercontent.com/PrimalDev/Besc/master/scripts/quickstart.sh
„

### Schritt 3 – Aktualisieren Sie Ihre Datenbank mit dem OE-Upgrade-Tool

Es wird dringend empfohlen, vor dem Versuch eine Sicherungskopie Ihres Datenbankordners zu erstellen!

Befolgen Sie die Anweisungen hier, um ein Upgrade von V13->V16-DBs durchzuführen [https://github.com/openethereum/3.1-db-upgrade-tool](https://github.com/openethereum/3.1-db-upgrade-tool) . Die Datenbank wird in \<Pfad zu quickstart.sh>/fusenet/database/FuseNetwork/db/dee77c98f8210dbb/archive gespeichert

### Schritt 4 – Client-Version in der Env-Datei aktualisieren und Schnellstart erneut ausführen

„
vim .env
Fügen Sie Folgendes hinzu (ohne Anführungszeichen): „CLIENT=OE“
Speichern und beenden :w :q
sudo ./quickstart.sh
„

### Schritt 5 – Upgrade überprüfen

Überprüfen Sie Ihren Knoten auf unserer [Gesundheitsseite] (https://status.bescscan.io). Er sollte online sein und der Client sollte „OpenEthereum//v3.2.6-stable“ sein. Stellen Sie sicher, dass Ihr Knoten mit Peers verbunden ist und synchronisiert wird. synchron.