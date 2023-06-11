# Kompatibilität mit Ethereum (EVM) und Smart Contracts

Zusätzlich zu den Informationen über die von Besc verarbeiteten Transaktionen speichern und aktualisieren die Knoten auch permanent den Code und den aktuellen Status von Smart Contracts. Smart Contracts sind Computerprogramme (persistente Skripte), mit denen jeder interagieren kann, indem er Transaktionen sendet, die sie aufrufen. Intelligente Verträge verfügen auch über eigene Konten, auf denen Token-Guthaben gehalten werden können.

Auf den Netzwerkknoten werden die intelligenten Verträge in einer speziellen Umgebung, der so genannten "virtuellen Maschine" (VM), gespeichert und ausgeführt. Die Besc-Blockchain ist derzeit weitgehend kompatibel mit der virtuellen Maschine (EVM) von Ethereum.

Das bedeutet, dass jeder Smart Contract oder jede dezentrale Anwendung (dApp), die auf Ethereum oder einer anderen EVM-kompatiblen Kette eingesetzt werden kann, auch auf Besc funktioniert, einschließlich der TL20- und ERC721-Standard-kompatiblen Verträge, zum Beispiel. Eine Änderung des Smart-Contract-Codes ist nicht erforderlich.