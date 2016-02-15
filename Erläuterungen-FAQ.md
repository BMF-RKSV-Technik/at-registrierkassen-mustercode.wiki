**WICHTIGE INFORMATION: Alle Informationen die im Rahmen dieses Github-Projekts bekannt gegeben werden sind mit dem BMF abgestimmt.**

***

**Wie erfolgt das Bereitstellen eines "Links" am Beleg wenn das Aufdrucken der OCR-Kette oder des QR-Codes nicht möglich ist?**

siehe: [Link statt QR Code OCR Kette](https://github.com/a-sit-plus/at-registrierkassen-mustercode/wiki/Link-statt-QR-Code-OCR-Kette)

***

**Welche Einheit wird für den Umsatzzähler verwendet, bzw. wird für das Addieren der Steuersätze zum Umsatzzähler verwendet?**

Der Umsatzzähler repräsentiert €-Cent Beträge (vorher €). Damit entfällt bei allen Buchungen die Problematik des Rundens.

Relevanter Code: 
Methode in _updateTurnOverCounterAndAddToDataToBeSigned_ in [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java)

***
**Handelt es sich um Netto/Brutto-Werte im Umsatzzähler bzw. bei den einzelnen Steuersätzen?**

Achtung Aktualisierung am 10.02.2016
Es werde sowohl im Umsatzzähler als auch bei den einzelnen Steuersätzen die im maschinenlesbaren Code und im DEP-Export-Format enthalten sind, Brutto-Beträge verwendet.



***
**Wie werden Trainingsbuchungen gekennzeichnet?**

Prinzipiell werden Trainingsbuchungen wie normale Buchungen bis auf die zwei Ausnahmen behandelt:
* Trainingsbuchungen werden nicht zum Umsatzzähler hinzugefügt
* Statt dem Verschlüsselten Umsatzzähler wird im maschinenlesbaren Code der BASE64-Wert der Zeichenkette "TRA" gespeichert (entspricht "VFJB").
* Die Belege vor und nach der Trainingsbuchung/Trainingsbuchungen werden normal behandelt.

Relevanter Code:
methode _prepareSignatureData_ in [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java)

***
**Wie werden Stornobuchungen gekennzeichnet?**

Storno-Belege werden im Feld Umsatzzähler markiert. Statt dem Umsatzzähler wird hier der BASE64 kodierte Wert der Zeichenkette "STO" verwendet. Damit ist eine eindeutige Erkennung von Stornobelegen möglich. Ein Stornobeleg darf nicht mit normalen Buchungen vermischt werden, es können aber mehere Steuersätze gleichzeitig in einem Beleg storniert werden. Storno-Beträge können positive/negative Werte enthalten, wobei ein negativer Wert wohl der gängige Fall sein wird. Der Umsatzzähler wird bei einem Stornobeleg natürlich beeinflusst (im Gegensatz zu einer Trainingsbuchung).

***
**Wie emuliert man den AES-ICM/CTR Modus mit dem ECB/CFB Modus?**

Der in der RKSV geforderten AES-ICM/CTR Modus steht nicht in allen Kryptographiebibliotheken zur Verfügung. Dieser Modus kann aber recht einfach über die gängigen ECB/CFB Varianten emuliert werden. 

Relevanter Code: Im Democode wird dies in der Methode _updateTurnOverCounterAndAddToDataToBeSigned_ der Klasse [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java) gezeigt.

***
**Signatur-format?**

Das Ergebnis einer ECDSA-Signatur erhält zwei Werte: R und S. In vielen Kryptographiebibliotheken werden diese beiden Zahlen im ASN.1 Format repräsentiert. Die JWS-Signatur verwendet aber eine andere Repräsentation: In der JWS-Darstellung werden die Byte-Arrays der beiden Zahlen konkateniert: R|S.
Für die Implementierung bedeutet dies:

- Wenn Sie eine JWS-Bibliothek verwenden: Dann müssen Sie sich darum nicht kümmern, da die Bibliothek die richtige Darstellung für JWS garantiert. Im Muster-Code werden Beispiele mit zwei verschiedenen JWS-Bibiotheken gegeben.
- Wenn Sie die Signatur "manuell" erstellen: In diesem Fall erstellen Sie die Signatur entweder über eine Kryptographiebibliothek (z.B. Java, Bouncycastle wie im Muster-Code über die der Klasse [ManualJSWModule](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/signature/jws/ManualJWSModule.java) oder direkt über die APDUs die Sie an die Smartcard senden. Im ersten Fall müssen Sie eine Konvertierung der ASN.1 Darstellung auf die R|S Darstellung vornehmen, um das korrekte Ergebnis in der JWS-Signatur ablegen zu können (siehe Beispiel in oben genannter Implementierung für ManualJWSModule). Erstellen Sie die Signatur direkt über eine Smartcard (via APDUs) dann ist typischerweise auch schon die R|S Darstellung gegeben und das Ergebnis muss nur mehr korrekt BASE64-URL kodiert werden.

***
**JWS-Header?**

Das Ergebnis der JWS-Signatur besteht aus drei Elementen die über "." konkateniert werden: HEADER.PAYLOAD.SIGNATURE. Dies sind das Element "HEADER", das die Informationen zum Signatur/Hash-Algorithmus enthält, das Element "PAYLOAD", das die zu signierenden Daten repräsentiert (in diesem Fall der nach RKSV aufbereitet Beleg) und das Element "SIGNATURE" das das Ergebnis der Signatur (siehe vorige Frage) beinhaltet. Das Element HEADER enthält eine in JSON dargestellte Zeichenkette die den Signatur/Hash-Algorithmus beinhaltet. Für die in der RKSV verwendeten Algorithmen ist dies die Darstellung

      {"alg":"ES256"}

Die JWS-Spezifikation gibt aber nicht vor wie JSON Repräsentation im Detail aussehen muss. So könnten z.B. zusätzliche Leerzeichen verwendet werden. Die BASE64-URL Darstellung des Elements HEADER geht zusammen mit dem Element PAYLOAD in die Signaturberechnung ein. Da der HEADER aber aus Platzgründen nicht im maschinenlesbaren Code abgespeichert wird, ergibt sich daher die Problematik dass theoretisch unterschiedliche Header für die Signaturerstellung verwendet wurden. Die Prüfung eines Belegs ist aber nur möglich wenn der korrekte HEADER bekannt ist. Es wird daher definiert dass die JWS-HEADER den folgende BASE64-URL haben müssen: "eyJhbGciOiJFUzI1NiJ9". Dies entspricht der oben gezeigten Darstellung ohne Leerzeichen, die auch typischerweise von JWS-Bibilotheken verwendet wird.
Bei der manuellen Erstellung einer JWS-Signatur kann wie im Muster-Code gezeigt vorgegangen werden: [ManualJSWModule](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/signature/jws/ManualJWSModule.java)

***
**"_Die Daten des Datenerfassungsprotokolls sind zumindest vierteljährlich auf einem elektronischen externen Medium unveränderbar zu sichern._" Jedoch gibt die Erläuterung an: "_Als externes Medium können beispielsweise externe Festplatten oder USB-Sticks verwendet werden._" Übliche Speichermedien wie USB-Geräte sind jedoch veränderbar. Wie ist der Text hier auszulegen?**

Das unveränderbar muss sich ja nicht auf das Medium beziehen. Das Exportformat ist aufgrund der kryptographischen Verkettung und der aufgebrachten Signaturen bereits unveränderbar (zumindest die wesentlichen Teile - die Belegsignaturen und deren Verknüpfung). Die Variante USB ist auch deswegen angeführt, weil dies bei einer Vorortkontrolle durch die Finanzverwaltung das Mittel der Wahl sein wird, die Kontrolle am mitgebrachten Laptop sicherzustellen.  

Relevanter Code für DEP-Export: Methode _exportDEP_ in https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/DEP/SimpleMemoryDEPModule.java