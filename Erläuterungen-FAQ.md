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


***

**"_Die Daten des Datenerfassungsprotokolls sind zumindest vierteljährlich auf einem elektronischen externen Medium unveränderbar zu sichern._" Jedoch gibt die Erläuterung an: "_Als externes Medium können beispielsweise externe Festplatten oder USB-Sticks verwendet werden._" Übliche Speichermedien wie USB-Geräte sind jedoch veränderbar. Wie ist der Text hier auszulegen?**

Das unveränderbar muss sich ja nicht auf das Medium beziehen. Das Exportformat ist aufgrund der kryptographischen Verkettung und der aufgebrachten Signaturen bereits unveränderbar (zumindest die wesentlichen Teile - die Belegsignaturen und deren Verknüpfung). Die Variante USB ist auch deswegen angeführt, weil dies bei einer Vorortkontrolle durch die Finanzverwaltung das Mittel der Wahl sein wird, die Kontrolle am mitgebrachten Laptop sicherzustellen.  

Relevanter Code für DEP-Export: Methode _exportDEP_ in https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/DEP/SimpleMemoryDEPModule.java