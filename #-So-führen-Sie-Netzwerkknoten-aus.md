# So führen Sie Netzwerkknoten aus

## Lokalen Knoten ausführen

1. Git-Klon [https://github.com/briannichols0702/BESCCoinNetwork.git](https://github.com/briannichols0702/BESCCoinNetwork.git)
2. Kopieren Sie das Quellformular „node-example“ in den Stammordner

„
cp -r BESCCoinNetwork/node-example/BESC /root/
„

3. Erstellen Sie ein Konto

„
cd /root/BESC
chmod +x openethereum
./openethereum-Konto neu --config nodes/validator/node.toml
„

Zurückgegebene Adresse wie diese 0x00aa39d30f0d20ff03a22ccfc30b7efbfca597c2

Ergebnisadresse nach mode.toml kopieren Beispiel:

„
...
[Konto]
unlock = ["0x00aa39d30f0d20ff03a22ccfc30b7efbfca597c2"]
Passwort = ["Passwort"]

[Bergbau]
force_sealing = true
engine_signer = „0x00aa39d30f0d20ff03a22ccfc30b7efbfca597c2“
reseal_on_txs = "none"
...
„

4. Führen Sie die Autoritätsknoten aus

„
./openethereum --config ./nodes/validator/node.toml

„

5. Einsatz

     Um BESC-Münzen einzusetzen, müssen Sie lediglich Ihre BESC-Münzen von der Validator-Adresse aus über das BESC-Netzwerk an die BESC-Konsensvertragsadresse senden. Die BESC-Konsensvertragsadresse: 0xc6119816bB72c980d99861FeF89F6ceDe5D362A5 Der einfachste Weg, dies zu tun, besteht darin, Ihren privaten Schlüssel oder Ihre Schlüsselspeicherdatei in Ihr bevorzugtes Wallet (z. B. Metamask) zu importieren, das Netzwerk auf BESC umzustellen und die BESC-Münze an die Konsensvertragsadresse zu senden.

     Sie finden Ihren Schlüsselspeicher (der Ihren privaten Schlüssel enthält) und das Passwort für das erstellte Konto unter: /BESC/nodes/validator/keys/BESC/UTC--xxxx /BESC/nodes/validator/node.pwd
6. Warten Sie 1 Zyklus (ca. 48 Stunden).

     Warten Sie, bis der nächste Zyklus beginnt.

Lesen Sie mehr unter: [https://github.com/briannichols0702/BESCCoinNetwork/tree/master/node-example](https://github.com/briannichols0702/BESCCoinNetwork/tree/master/node-example)