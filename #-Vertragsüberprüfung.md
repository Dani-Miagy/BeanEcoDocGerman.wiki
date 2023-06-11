---
Beschreibung: Die Überprüfung Ihres bereitgestellten Vertrags ist immer eine gute Idee!
---

# Vertragsüberprüfung

Nach der Überprüfung wird der Quellcode eines Smart Contracts oder Token-Vertrags öffentlich verfügbar und überprüfbar. Das schafft Transparenz und Vertrauen. Außerdem ist es ganz einfach! Die Verifizierung ist sowohl für Solidity- als auch für Vyper-Verträge verfügbar.&#x20;

Es gibt mehrere Methoden zur Überprüfung mithilfe der BESCSCAN-Benutzeroberfläche – alle sind unten katalogisiert.&#x20;

[Flatten-Quellcode überprüfen](https://docs.blockscout.com/for-users/verifying-a-smart-contract#via-flattened-source-code)

[Standard-JSON-Datei überprüfen](https://docs.blockscout.com/for-users/verifying-a-smart-contract#via-standard-json-input)

## Intelligente Vertragsüberprüfung mit Blockscout

1\) Bei Vertragserstellung erhalten Sie eine Adresse zur Prüfung einer ausstehenden Transaktion. Wenn Sie nicht zu https://bescscan.io weitergeleitet werden, gehen Sie zu bescscan, vergewissern Sie sich, dass Sie sich in der Kette befinden, in der der Vertrag bereitgestellt wurde, und geben Sie die Adresse des Vertrags in die Suchleiste ein. Ihre Vertragsdetails sollten angezeigt werden.

2\) Wählen Sie die Registerkarte „Code“, um den Bytecode anzuzeigen, und klicken Sie auf die Schaltfläche **Überprüfen und veröffentlichen**. Ihnen werden mehrere Optionen zur Verifizierung angezeigt.

## Über abgeflachten Quellcode

* **Vertragsadresse:** Die bei der Vertragserstellung angegebene „0x“-Adresse.&#x20;
* **Vertragsname:** Name der Klasse, deren Konstruktor in der .sol-Datei aufgerufen wurde. Beispielsweise ist in „Vertrag MyContract {..“ **MyContract** der Vertragsname.&#x20;
* **Nächtliche Builds einbeziehen**: Ja, wenn Sie nächtliche Builds anzeigen möchten.
* **Compiler:** abgeleitet aus der ersten Zeile im Vertrag „Pragma Solidity X.X.X“. Verwenden Sie die entsprechende Compilerversion anstelle des Nightly-Builds.
* **EVM-Version:** [Siehe Informationen zur EVM-Version](defekte Referenz)
* **Optimierung:** Wenn Sie die Optimierung während der Kompilierung aktiviert haben, aktivieren Sie „Ja“.
* **Optimierungsläufe:** 200 ist der Standardwert des Solidity Compilers. Ändern Sie ihn nur, wenn Sie diesen Wert beim Kompilieren geändert haben.
* &#x20;**Geben Sie den Solidity-Vertragscode ein:** Möglicherweise müssen Sie Ihren Solidity-Code reduzieren, wenn er eine Bibliothek nutzt oder Abhängigkeiten von einem anderen Vertrag erbt. Wir empfehlen den [POA Solidity Flattener](https://github.com/poanetwork/solidity-flattener) oder den [Truffle Flattener](https://www.npmjs.com/package/truffle-flattener).
* **Versuchen Sie, Konstruktorargumente automatisch abzurufen**: Wenn ähnliche Verträge vorhanden sind, sind diese möglicherweise verfügbar.
* **ABI-codierte Konstruktorargumente:** [Weitere Informationen finden Sie auf dieser Seite](defekte Referenz).
* **Vertragsbibliotheken hinzufügen:** Geben Sie den Namen und die 0x-Adresse für alle erforderlichen Bibliotheken ein, die in der .sol-Datei aufgerufen werden.
* Klicken Sie auf die Schaltfläche „Überprüfen und veröffentlichen“.
* Wenn alles gut geht, sehen Sie ein Häkchen :white\_check\_mark: neben Code auf der Code-Registerkarte und eine zusätzliche Registerkarte namens „Vertrag lesen“. Der Vertragsname wird nun in BESCSCAN bei allen Transaktionen im Zusammenhang mit Ihrem Vertrag angezeigt.

## Über Standard-JSON-Eingabe

{% embed url="https://youtu.be/4Ld3j8vTfH4" %}
Überprüfen Sie den Vertrag mit Remix mit JSON-Datei superschnell und einfach.
{% endembed %}

1. **Vertragsname**. Es gibt mehrere Möglichkeiten:
    1. Leer lassen.
    2. Geben Sie den Vertragsnamen ein: „MyContract“.
    3. Geben Sie den Pfad zum Vertrag und seinen Namen ein: „path/to/file.sol:MyContract“ (der Pfad sollte mit dem übereinstimmen, was in Ihrer JSON-Datei steht).
2. **Nächtliche Builds einbeziehen**. Sie können je nach Compiler **Ja** oder **Nein** wählen.
3. **Compiler.** Wählen Sie die Compiler-Version aus, die zum Kompilieren Ihres Smart-Vertrags verwendet wird.
4. **Standardeingabe-JSON.** Hängen Sie Ihre Standardeingabe-JSON-Datei an. Die Datei sollte dem Solidity-[Format] (https://docs.soliditylang.org/en/latest/using-the-compiler.html#input-description) folgen und alle Quellen müssen im Literal-Content-Format und nicht in einer URL vorliegen.
5. **Versuchen Sie, Konstruktorargumente automatisch abzurufen.** Wählen Sie Nein, wenn Sie ABI-codierte Konstruktorargumente bereitstellen möchten oder der Vertrag keine enthält.
6. **ABI-codierte Konstruktorargumente.** Füllen Sie es mit ABI-codierten Konstruktorargumenten oder lassen Sie es leer.

Nachdem Sie das Formular ausgefüllt haben, klicken Sie auf die Schaltfläche **Bestätigen und veröffentlichen** und warten Sie auf die Antwort.

## Fehlerbehebung

Wenn Sie die gefürchtete Meldung „Beim Kompilieren Ihres Vertrags ist ein Fehler aufgetreten“ erhalten, bedeutet dies, dass der Bytecode nicht mit dem angegebenen Quellcode übereinstimmt. Leider gibt es viele Gründe dafür. Hier sind ein paar Dinge, die Sie ausprobieren sollten:

1\) Überprüfen Sie noch einmal, ob die Compiler-Version korrekt ist.

{% hint style="info" %}
Überprüfen Sie alle Versionsziffern – zum Beispiel unterscheidet sich 0.5.1 von 0.5.10
{% endhint %}

2\) Stellen Sie sicher, dass am Ende des Vertrags kein zusätzlicher Platz hinzugefügt wurde. Beim Einfügen kann ein zusätzlicher Leerraum hinzugefügt werden. Löschen Sie dies und versuchen Sie eine Neukompilierung.

3\) Kopieren Sie Ihren Quellcode, fügen Sie ihn ein und überprüfen Sie ihn in Remix. Möglicherweise finden Sie hier einige Ausnahmen.

### Überprüfung in einer Entwicklungsumgebung

Das [Hardhat-Verifizierungs-Plugin](broken-reference) unterstützt BlockScout. Sie können auch das [Sourcify-Plugin](broken-reference) verwenden, um die Überprüfung mit Sourcify in Ihrer Hardhat-Umgebung durchzuführen.