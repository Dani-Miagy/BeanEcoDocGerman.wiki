# Abstecken, Delegieren und Zurückziehen

Die Grundvoraussetzung, um ein Besc-Kettenvalidator zu werden, ist ein Einsatz von mindestens 10.000 Besc-Tokens. Der Einsatzbetrag ist die Summe der eingesetzten und delegierten Besc-Tokens der Adresse. Dieser Leitfaden führt Sie durch den Prozess der Verwendung von MEW (MyEtherWallet.com) im Rahmen der Nutzung des Besc-Netzwerks.**Roadmap** – Diese Funktionen werden in unser Studio integriert und erfordern in Zukunft keine technischen Kenntnisse.

## Einsatz <a href="#stake" id="stake"></a>

Es gibt zwei Optionen zum Abstecken (beide sollten von der Adresse aufgerufen werden, die der Validator wäre)

1. 1. Senden Sie BESC-Tokens an den [Konsensvertrag](https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5) - 0xc6119816bB72c980d99861FeF89F6ceDe5D362A5 im BESC-Netzwerk.
2. 2. Rufen Sie die Funktion „stake“ für den [Konsensvertrag] (https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5) – 0xc6119816bB72c980d99861FeF89F6ceDe5D362A5 auf dem BESC auf Netzwerk.

## Delegate <a href="#delegate" id="delegate"></a>

BESC-Token-Inhaber, die keinen Knoten selbst betreiben, sich aber dennoch an der Verwaltung des Netzwerks beteiligen möchten, können einen beliebigen Betrag an einen der Validatoren delegieren. Das Delegieren erfolgt durch Aufrufen der Funktion „delegate“ im [Konsensvertrag](https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5) mit der Validatoradresse als Daten (siehe Screenshot von MEW).

![](https://camo.githubusercontent.com/ff61bf10363532e8f2a2150640f854bfae567bce25cff8ad7f799d93a2d8d411/68747470733a2f2f333838363936313030372d66696c65732e676974626f6f6b2e696f2f7e2f66696c65732f76302f622f676974626f6f6b2d782d70726f642e61707073706f742e636f6d2f6f2f7370616365732532462d4d51524f767a5150433465443875354151687625324675706c6f616473253246665732626934336633544d676d777a693777535a253246696d6167652e706e673f616c743d6d6564696126746f6b656e3d66333065623861312d666634302d346631652d396637332d383934363665613263383365)

## Zurückziehen <a href="#withdraw" id="withdraw"></a>

Sowohl Staker als auch Validatoren können ihre BESC-Token jederzeit bis zur Höhe des eingesetzten/delegierten Betrags abheben. Der abgehobene Betrag wird vom Einsatzbetrag des Validators abgezogen. Wenn der Einsatzbetrag unter den Mindesteinsatzbetrag fällt, wird der Validator aus der Liste der Validatoren der BESC-Kette entfernt. Es gibt zwei Optionen zum Abheben:

1. 1. Rufen Sie die Funktion „Abheben“ im [Konsensvertrag] (https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5) mit einem Parameter auf – dem abzuhebenden Betrag. Dieser Aufruf richtet sich an Staker und reduziert den Einsatzbetrag der Absenderadresse.
2. 2. Rufen Sie die Funktion „Abheben“ im [Konsensvertrag] (https://bescscan.io/address/0xc6119816bB72c980d99861FeF89F6ceDe5D362A5) mit zwei Parametern auf – Validatoradresse und Betrag für die Abhebung. Dieser Aufruf richtet sich sowohl an Staker (die ihre eigene Adresse als Parameter verwenden können) als auch an Delegatoren, die ihren delegierten Einsatz an einem bestimmten Validator zurückziehen möchten.

![Widerrufsoption Nr. 1](https://3886961007-files.gitbook.io/\~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MQROvzQPC4eD8u5AQhv%2Fuploads%2FyBpFV4W9N9vgpGyFEr76%2Fimage.png? alt=media\&token=0f715110-4b8d-4a35-81a6-93383d903f42)

![Widerrufsoption Nr. 2](https://3886961007-files.gitbook.io/\~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MQROvzQPC4eD8u5AQhv%2Fuploads%2FTGmteQzEhEXuDVbibfVt%2Fimage.png? alt=media\&token=84a4f2a6-3c5e-41d7-b427-a845db9f82d2)