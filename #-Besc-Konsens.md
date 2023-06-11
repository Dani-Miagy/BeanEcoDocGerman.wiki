# Besc Konsens

Konsens bezieht sich auf den Einigungsprozess zwischen den Knoten in einem Netzwerk. Die Knoten müssen sich darauf einigen, welche Transaktionen in den nächsten Block der Kette aufgenommen werden sollen, bevor diese Transaktionen bestätigt werden.

Der Prozess umfasst zwei Aspekte: den eigentlichen Konsensmechanismus, mit dem Transaktionen zu Blöcken hinzugefügt werden, sowie den Schutz vor Sybillen und Anreize für Validierer.

### Sybil-Schutz und Anreize durch delegierten Proof of Stake

Besc verwendet delegierte Proof of Stake (dPoS), um Sybil-Schutz zu bieten und die Anreize für Validierer anzupassen.

Um an der Sicherung des Netzwerkkonsenses teilzunehmen, muss ein Knotenbetreiber einen Mindestbetrag an BESC-Tokens einsetzen (derzeit 10.000 BESC). Die Teilnahme an Besc ist erlaubnisfrei, d. h. ein Knotenbetreiber muss lediglich bestimmte technische Anforderungen erfüllen. Die Notwendigkeit, BESC zu setzen, stellt sicher, dass ein Unternehmen nicht mehrere scheinbar unterschiedliche Validierer schaffen kann, ohne dass dies mit erheblichen Kosten verbunden ist. Daraus ergibt sich der Sybil-Schutz. Derzeit beträgt die Höchstzahl der Validierer bei Besc 100 und wird nie erreicht.

Der Validator, der einen Block veröffentlicht, auf den man sich in einer bestimmten Konsensrunde geeinigt hat, wird vom Netzwerkprotokoll mit neu geprägten BESC-Tokens belohnt. Außerdem erhält er die Gebühren, die die Nutzer für die in den Block aufgenommenen Transaktionen bezahlt haben.

Im Laufe der Zeit können die Validierer damit rechnen, einen Anteil an Blöcken zu veröffentlichen, der ihrem Anteil am Gesamteinsatz entspricht. Da BESC dPoS verwendet, kann ein Validator seinen Anteil erhöhen, indem er BESC-Tokens von Delegatoren anzieht.

Validierer, die gegen die Konsensregeln verstoßen (z. B. indem sie keine Zufallszahlen bekannt geben), müssen damit rechnen, dass ihr Anteil (einschließlich des Beitrags der Delegierten) eingefroren wird. Dies ist ein starker Anreiz für die Validierer, sich in der gewünschten Weise zu verhalten.

### Das AuRa-Konsensmodell

Besc verwendet derzeit das AuRa (Authority Round) [Konsensmodell] (https://openethereum.github.io/Aura) von Parity, um Blöcke an Besc anzuhängen. Dieser Konsensmechanismus wird auch von der xDAI-Blockchain verwendet.

In diesem Modell wechseln sich die Prüfer beim Signieren von Blöcken ab. Ein signierter Block wird an alle Prüfer gesendet, und wenn die Mehrheit zustimmt, dass er gültig ist, wird er der Kette hinzugefügt. Alle 5 Sekunden wird ein neuer Block hinzugefügt, unabhängig davon, ob in dieser Zeit eine Transaktion stattgefunden hat.

Obwohl das Erreichen der Endgültigkeit einer Transaktion in diesem Modell theoretisch einige Zeit dauern kann, kann eine Transaktion auf Besc in der Praxis nach einer einzigen Blockbestätigung als abgeschlossen betrachtet werden.