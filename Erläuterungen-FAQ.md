**WICHTIGE INFORMATION: Die folgenden Informationen sind mit dem BMF abgestimmt. Dies gilt für alle Informationen die auf dieser Seite gegeben werden.**
***


**Welche Einheit wird für den Umsatzzähler verwendet, bzw. wird für das Addieren der Steuersätze zum Umsatzzähler verwendet?**

Der Umsatzzähler repräsentiert €-Cent Beträge (vorher €). Damit entfällt bei allen Buchungen die Problematik des Rundens.

Relevanter Code: 
Methode in _updateTurnOverCounterAndAddToDataToBeSigned_ in [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java)

***
**Handelt es sich um Netto/Brutto-Werte im Umsatzzähler bzw. bei den einzelnen Steuersätzen?**

Es werde sowohl im Umsatzzähler als auch bei den einzelnen Steuersätzen die im maschinenlesbaren Code und im DEP-Export-Format enthalten sind, Netto-Beträge verwendet.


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
**"_Die Daten des Datenerfassungsprotokolls sind zumindest vierteljährlich auf einem elektronischen externen Medium unveränderbar zu sichern._" Jedoch gibt die Erläuterung an: "_Als externes Medium können beispielsweise externe Festplatten oder USB-Sticks verwendet werden._" Übliche Speichermedien wie USB-Geräte sind jedoch veränderbar. Wie ist der Text hier auszulegen?**

Das unveränderbar muss sich ja nicht auf das Medium beziehen. Das Exportformat ist aufgrund der kryptographischen Verkettung und der aufgebrachten Signaturen bereits unveränderbar (zumindest die wesentlichen Teile - die Belegsignaturen und deren Verknüpfung). Die Variante USB ist auch deswegen angeführt, weil dies bei einer Vorortkontrolle durch die Finanzverwaltung das Mittel der Wahl sein wird, die Kontrolle am mitgebrachten Laptop sicherzustellen.  

Relevanter Code für DEP-Export: Methode _exportDEP_ in https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/DEP/SimpleMemoryDEPModule.java