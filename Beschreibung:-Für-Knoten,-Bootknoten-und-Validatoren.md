---
Beschreibung: Für Knoten, Bootknoten und Validatoren
---

# Upgrade-Anleitung

{% hint style="info" %}
In dieser Anleitung wird davon ausgegangen, dass Sie Ihren Knoten über unser [Schnellstartskript](https://github.com/fuseio/fuse-network/blob/master/scripts/quickstart.sh) erstellt haben. Wenn Sie Ihren eigenen Client mithilfe unserer Spezifikation erstellt haben, stellen Sie sicher, dass Ihr Client mit dem offiziell unterstützten [Client] (https://github.com/fuseio/fuse-network/blob/master/Dockerfile#L23) übereinstimmt und Sie ihn am häufigsten verwenden aktuelle [Kettenspezifikation](https://github.com/fuseio/fuse-network/blob/master/config/spec.json).
{% endhint %}

### Voraussetzungen

Das Update ruft die neueste Datenbank aus unserem neuesten Snapshot ab. Stellen Sie daher bitte sicher, dass Sie vor dem Start mindestens 20 GB freien Speicherplatz haben.

### Schritt 1 – CD zum Speicherort von quickstart.sh kopieren und Quickstart aktualisieren

„
cd <Speicherort von quickstart.sh>
wget -O quickstart.sh https://raw.githubusercontent.com/PrimalDev/Besc/master/scripts/quickstart.sh
„

### Schritt 2 – Führen Sie den Schnellstart aus und stimmen Sie dem Upgrade zu

„
sudo ./quickstart.sh
Stimmen Sie zu [Y], wenn Sie zum Upgrade aufgefordert werden
Warten Sie, bis das Skript abgeschlossen ist
„

### Schritt 3 – Upgrade überprüfen

Überprüfen Sie Ihren Knoten auf unserer [Gesundheitsseite] (https://status.bescscan.io). Er sollte online sein und der Client sollte „OpenEthereum//v3.2.6-stable“ sein. Stellen Sie sicher, dass Ihr Knoten mit Peers verbunden ist und synchronisiert wird. synchron.

### &#x20;<a href="#step-3-verify-upgrade" id="step-3-verify-upgrade"></a>

Überprüfen Sie Ihren Knoten auf unserer [Gesundheitsseite] (https://status.bescscan.io/). Er sollte online sein und der Client sollte „OpenEthereum//v3.2.6-stable“ sein. Stellen Sie sicher, dass Ihr Knoten mit Peers verbunden ist und synchronisiert wird / synchron.