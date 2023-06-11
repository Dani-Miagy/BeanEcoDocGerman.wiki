# Brücken



Die auf der Bridge-Implementierung von POA basierende Bridge wird zur Übertragung von BESC-Tokens zwischen der BESC-Kette und dem Ethereum-Netzwerk verwendet.

An den jeweiligen Bridge-Vertrag auf einem Netzwerk (ob BESC oder BSC) gesendete Token werden in der Bridge „gesperrt“, auf der anderen Netzwerk-Bridge „entsperrt“ und an den Absender übertragen.

Die Validatoren der Brücke in beiden Netzwerken sind die BESC-Validatoren. Dies bedeutet, dass Validatoren im Rahmen ihrer Governance-Verantwortung auch Brückentransaktionen validieren müssen und daher BESC-Tokens halten müssen, um Bridge-Transaktionen auf der BESC-Kette zu „genehmigen“, und BNB halten müssen, um Transaktionen auf der BSC zu „genehmigen“.

Jede Brückentransaktion muss von der Mehrheit (über 50 %) der Validatoren genehmigt werden, um erfolgreich verarbeitet zu werden.

Die Bridge-Verträge werden in beiden Netzwerken bereitgestellt und Bridge-Oracle-Prozesse werden auf jedem Validator-Computer als Teil des Validator-Bereitstellungsstapels ausgeführt.

Neben der Übertragung von BESC-Tokens zwischen den beiden Netzwerken ist die Bridge auch für Ereignisse der Kernfunktionalität des Netzwerks verantwortlich:

**Mint-Block-Belohnung, verteilt auf der BESC-Kette auf BSC**

In jedem Zyklus wird die gesamte auf der BESC-Kette verteilte Blockbelohnung auf BSC geprägt und im Brückenvertrag festgelegt.

Dies funktioniert, indem das Ereignis „RewardedOnCycle“ abgehört wird, das vom BlockReward-Vertrag in der BESC-Kette ausgegeben wird, darauf gewartet wird, dass alle Bridge-Validatoren in der BESC-Kette es signieren, und schließlich eine Transaktion an Mint auf BSC gesendet wird (vom letzten signierenden Validator).

**BESC-Kettenvalidatoren auf BSC aktualisieren**

In jedem Zyklus werden die BESC-Kettenvalidatoren aus einer zufälligen Momentaufnahme ausstehender Validatoren ausgewählt.

Diese Validatoren, die auch die Brückenvalidatoren sind, müssen auch auf BSC aktualisiert werden.

Dies funktioniert, indem das vom Consensus-Vertrag in der BESC-Kette ausgegebene Ereignis „InitiateChange“ abgehört wird, darauf gewartet wird, dass alle Bridge-Validatoren in der BESC-Kette es signieren, und schließlich eine Transaktion gesendet wird, um die Bridge-Validatoren auf BSC festzulegen (bei der letzten Signatur). Validator).

Überbrückungsverträge

{% embed url="https://bescscan.io/address/0xc6EcAb2E8Dc0b7612fb2B122EafD88bB83C63677" %}

{% embed url="https://www.bscscan.com/address/0x5ce292abc7956027d710c4402d2e8b3d4ae1d315" %}

{% embed url="https://bscscan.com/address/0xD99eB86D9BbaA908f1160e4dd02838cBa374360A" %}

{% embed url="https://bescscan.io/address/0x8b9Ff934e7880d6F071261c32E6e5c893f70B802" %}

{% embed url="https://bescscan.io/address/0xd32d6dA15a7a9d42d6CC84A200FFe0B07cf5bf4f" %}

{% embed url="https://bescscan.io/address/0x6cA4680fbDD5c29cc0174Ae9d6a822f09Ba1BF76" %}

{% embed url="https://bridge.bescbridge.network/bridge" %}