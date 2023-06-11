---
Beschreibung: >-
   Dies ist eine Beschreibung des Ablaufs am Ende des Zyklus, der den Zyklus abschließt und
   kümmert sich um Belohnungen und setzt den Konsens durch
---

# Ablauf am Ende des Zyklus

1. BlockReward.reward wird bei jedem Block aufgerufen und wenn der Zyklus endet, wird Consensus.cycle aufgerufen
2. Consensus.cycle ist für mehrere Funktionen verantwortlich. Führt schließlich die folgenden zwei Aktionen aus:
    1. Setzt den booleschen Wert Consensus.ShouldEmitInitiateChange auf true
    2. Ruft BlockReward.onCycleEnd auf, wodurch der boolesche Wert BlockReward.shouldEmitRewardedOnCycle ebenfalls auf true gesetzt wird
3. Die besc-validator-app (fuseapp-Container auf validator vms) prüft den Wert der beiden oben genannten booleschen Werte und ruft bei „true“ die folgenden zwei Funktionen auf (zwei separate Transaktionen):
    1. Consensus.emitInitiateChange
    2. BlockReward.emitRewardedOnCycle

Beachten Sie, dass nur ein Validator diesen Aufruf erfolgreich durchführen kann, sodass der erste erfolgreich ist und alle anderen fehlschlagen. Aber es ist in Ordnung, denn das sind 0-Gas-Transaktionen. Tatsächlich ist der Prüfer, der als Nächster einen Block validiert, derjenige, der diese Aufrufe erfolgreich durchführt.

1. Die obigen Aufrufe geben die folgenden Ereignisse aus:
    1. Konsens.InitiateChange
    2. BlockReward.RewardedOnCycle
2. Die Brückenorakel Fuseoracle-initiate-change und Fuseoracle-rewarded-on-cycle sind für das Abhören der oben genannten Ereignisse verantwortlich.
3. Diese Orakel sollten auf allen Validatoren laufen und „submitSignature“ im HomeBridgeNativeToErc-Vertrag im besc-Netzwerk aufrufen – jeder Validator sollte die Signatur für jedes der Orakel (Ereignisse) einreichen.
4. Sobald genügend Validatoren ihre Signaturen übermittelt haben (die Mehrheit der aktuellen Validatoren), wird von der Home Bridge ein Ereignis „CollectedSignatures“ ausgegeben (wieder ein Ereignis für jedes der vorherigen Ereignisse in Abschnitt 4).
5. Die Brücke Oracle Fuseoracle-Collected-Signatures ist für das Abhören der CollectedSignature-Ereignisse verantwortlich und alle Validatoren sollten sie erhalten. Der Validator, der für die Übermittlung der Transaktion an das Mainnet verantwortlich ist, ist tatsächlich der letzte, der die Signatur in Abschnitt 7 übermittelt, und seine Adresse ist Teil der Ereignisdetails, sodass andere Validator-Orakel „wissen“, dass sie nicht an der Reihe sind, und das Ereignis überspringen. Wenn ein Validator ausfällt oder kein Geld mehr hat oder Infura taub ist, ist der nächste in der Reihe (im ValidatorSet) für die Übertragung an das Mainnet verantwortlich.
6. Schließlich sollen wir im Mainnet in jedem Zyklus zwei Transaktionen zum ForeignBridgeNativeToErc sehen – eine, die die neuen Validatoren aktualisiert, und eine, die die besc-Token prägt, die während dieses Zyklus auf besc erstellt wurden.

Beachten Sie, dass, wenn die neuen Validator-Set-Transaktionen im Mainnet fehlschlagen, die Möglichkeit besteht, dass auch das Minting fehlschlägt, da vor der Übertragung geprüft wird, ob alle Signaturen gültig sind, und es eine Situation geben kann, in der in einem Zyklus neue Validatoren hinzugefügt wurden und dies schnell genug war Sie reichen ihre Signaturen bei besc-End-of-Cycle-Transaktionen ein, wurden aber im Mainnet aufgrund des Scheiterns der ersten Transaktion nicht aktualisiert, sodass die zweite tatsächlich aus Mainnet-Perspektive „ungültige“ Signaturen enthalten wird.