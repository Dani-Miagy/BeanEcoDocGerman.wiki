# Abstimmung

Die Funktionalität der BESC-Kette kann durch Abstimmung über die Vertragsimplementierungen geändert werden. Neue Implementierungen können bereitgestellt und zur Abstimmung durch Validatoren geöffnet werden, damit andere darüber entscheiden können, ob sie die Änderungen akzeptieren oder ablehnen.

## Eröffnen Sie einen neuen Stimmzettel

Um eine neue Abstimmung zu eröffnen, muss ein Validator die Funktion „newBallot“ im [Abstimmungsvertrag] (https://bescscan.io/address/0x59F8F812bdEd2eaCFDbD27D55c01FCfC2E349E8b) mit den folgenden Parametern aufrufen:

* startAfterNumberOfCycles – Anzahl der Zyklen (mindestens 1), nach denen der Stimmzettel zur Abstimmung freigegeben wird
* ZyklenDuration – Anzahl der Zyklen (mindestens 2), bis der Stimmzettel zur Abstimmung offen bleibt
* Vertragstyp
   * 1 – Konsens
   * 2 – BlockReward
   * 3 – ProxyStorage
   * 4 - Abstimmung
* vorgeschlagener Wert – Adresse der neuen Implementierung, die für den relevanten Vertragstyp bereitgestellt wird
* Beschreibung – Textbeschreibung, die den Grund/die im Stimmzettel eingeführte Änderung enthalten sollte

![](https://github.com/briannichols0702/docs/raw/master/.gitbook/assets/image%20(5).png)

## Überprüfen Sie die Stimmzettelinformationen

Jeder kann alle Stimmzettel überprüfen, die mit der Funktion „getBallotInfo“ erstellt wurden. Diese Funktion empfängt zwei Parameter:

* id – die Stimmzettel-ID
* Schlüssel – Kontoadresse

![](https://github.com/briannichols0702/docs/raw/master/.gitbook/assets/image%20(2).png)

## Abstimmung

Jeder kann über offene Stimmzettel abstimmen, nachdem der Startblock durchlaufen wurde und bis zum Ende des Blocks noch nicht.

Es ist wichtig zu beachten, dass am Ende einer Abstimmung nur die Validatoren für das Endergebnis zählen.

Die Abstimmung erfolgt durch Aufruf der Funktion „vote“, die zwei Parameter empfängt:

* id – die Stimmzettel-ID
* Auswahl – 1 bedeutet „Akzeptieren“, 2 bedeutet „Ablehnen“.

![](https://github.com/briannichols0702/docs/raw/master/.gitbook/assets/image.png)

Einige weitere nützliche Funktionen im [Abstimmungsvertrag](https://bescscan.io/address/0x59F8F812bdEd2eaCFDbD27D55c01FCfC2E349E8b) sind:

## getQuorumState

Gibt den Status einer bestimmten Abstimmungs-ID zurück: 1 – in Bearbeitung, 2 – akzeptiert, 3 – abgelehnt

## getAccepted/getRejected

Gibt die Anzahl der Annahmen/Ablehnungen einer bestimmten Stimmzettel-ID zurück.

## activeBallots

Gibt ein Array aktiver Stimmzettel-IDs zurück.