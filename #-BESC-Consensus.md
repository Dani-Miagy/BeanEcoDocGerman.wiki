# BESC-Konsens

Konsens ist ein fehlertoleranter Mechanismus, der in Blockchain-Systemen verwendet wird, um die notwendige Einigung über den einzelnen Zustand des Netzwerks zu erreichen. Das BESC-Netzwerk verwendet ein Delegated Proof of Stake DPOS-Konsensmodell. DPOS ist eine Variante des Proof-of-Stake-Konsenses. In PoS gibt es eine Reihe von Validatoren, die dafür verantwortlich sind, das Netzwerk auf dem neuesten Stand zu halten und den Status des Netzwerks zu validieren. Sie tun dies abwechselnd, jeder Prüfer ist an der Reihe. Der Validator wiederum aktualisiert den Status des Netzwerks und die übrigen Validatoren prüfen, ob die Aktualisierung gültig ist.

![](https://github.com/briannichols0702/docs/raw/master/.gitbook/assets/image%20(7).png)

Der Konsensvertrag wird verwendet, um die Liste der Netzwerkvalidatoren und -delegatoren zu verwalten.

Der BlockReward-Vertrag berechnet den Belohnungsbetrag, den Validatoren und Delegatoren bei jeder Blockvalidierung erhalten. Die Höhe der Belohnung ist proportional zum Einsatz des Validators.

Mit Voting-Vertragsvalidatoren stimmen sie über verschiedene Änderungen an diesen 3 Basisverträgen ab. Allen diesen Verträgen liegt eine Proxy-Implementierung zugrunde, die die Logik verwaltet. Die Implementierungen können nur durch den Abstimmungsprozess geändert werden.

Die Bridge wird zur Übertragung des BESC-nativen Tokens zwischen BESC- und BSC-Netzwerken verwendet.

## [Konsens – 0xc6119816bB72c980d99861FeF89F6ceDe5D362A5](https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5)

Dieser Vertrag ist für die Abwicklung des Netzwerk-DPOS-Konsenses verantwortlich. Der Vertrag speichert den aktuellen Validatorsatz und wählt am Ende jedes Zyklus einen neuen Validatorsatz aus. Die Logik zum Aktualisieren des Validatorsatzes besteht darin, einen zufälligen Snapshot aus den während des Zyklus erstellten Snapshots auszuwählen.

Die Schnappschüsse werden von ausstehenden Validatoren erstellt, d. h. von solchen, die mehr eingesetzt haben als den Mindesteinsatz, der erforderlich ist, um ein Netzwerkvalidator zu werden. Daher ist der Vertrag auch für das Abstecken, Delegieren und Abheben dieser Gelder verantwortlich.

Der Einsatzbetrag für einen Validator ist die Summe aus dem Einsatz und dem an seine Adresse delegierten Betrag.

Dieser Vertrag basiert auf nicht meldenden Validator-Sets.

{% hint style="info" %}
Mindesteinsatzbetrag = 10.000 BESC-Token

Zyklusdauerblöcke = 34560 (ca. 2 Tage)
{% endhint %}

## [Blockbelohnung – 0x8AE455f5e77F2fF26F8aD69cf8464AA12aaAeAd8](https://bescscan.io/address/0x8AE455f5e77F2fF26F8aD69cf8464AA12aaAeAd8)

Dieser Vertrag ist für die Generierung und Verteilung von Blockbelohnungen an die Netzwerkvalidatoren gemäß den Netzwerkspezifikationen (2 % jährliche Inflation) verantwortlich.

Eine weitere Rolle dieses Vertrags besteht darin, die Snapshot-/Zykluslogik für den Consensus-Vertrag aufzurufen

Dieser Vertrag basiert auf \`BlockReward.

## [Abstimmung – 0x59F8F812bdEd2eaCFDbD27D55c01FCfC2E349E8b](https://bescscan.io/address/0x59F8F812bdEd2eaCFDbD27D55c01FCfC2E349E8b)

Dieser Vertrag ist für die Eröffnung neuer Stimmzettel und die Abstimmung über deren Annahme/Ablehnung verantwortlich. Stimmzettel sind grundsätzlich Angebote, die Umsetzung anderer Netzwerkverträge zu ändern.

Nur Netzwerkvalidatoren können neue Stimmzettel eröffnen, jeder kann darüber abstimmen, aber nur die Stimmen der Validatoren zählen, wenn der Stimmzettel geschlossen ist.

Die Stimmzettel werden am Ende des Zyklus geöffnet/geschlossen.

{% hint style="info" %}
Maximale Anzahl offener Stimmzettel = 100

Maximale Anzahl offener Stimmzettel pro Validator = 100 / Anzahl der Validatoren

Mindestwahldauer (Zyklen) = 2

maximale Abstimmungsdauer (Zyklen) = 14
{% endhint %}

## [Proxy-Speicher](https://bescscan.io/address/0xA588aFF49C5b3a8fc97c2ab8F63c37586a4c99C6)

Dieser Vertrag ist dafür verantwortlich, die Implementierungsadressen für Netzwerkverträge zu verwalten und diese bei Bedarf zu aktualisieren (durch Abstimmung).