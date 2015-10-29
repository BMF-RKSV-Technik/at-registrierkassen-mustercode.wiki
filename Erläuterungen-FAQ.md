**Wie werden die Beträge zum Umsatzzähler addiert?**

_**AKTUALISIERUNG AM 29.10.2015**_

**Neu**: Der Umsatzzähler repräsentiert €-Cent Beträge (vorher €). Damit entfällt bei allen Buchungen die Problematik des Rundens.

**Alt**: ~~Der Umsatzzähler bezieht sich auf ganze Euro-Beträge. Die Summe der einzelnen MWST-Sätze pro Beleg kann wie folgt eingerechnet werden: Summieren der Beträge der MWST-Sätze mit Berücksichtigung der 2 Nachkommastellen. Das Ergebnis dieser Summe wird kaufmännisch gerundet und zum Umsatzzähler addiert.~~


Relevanter Code: 
Methode in _updateTurnOverCounterAndAddToDataToBeSigned_ in [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java)


***
**Wie werden Trainingsbuchungen gekennzeichnet?**

29.10.2015

Prinzipiell werden Trainingsbuchungen wie normale Buchungen bis auf die zwei Ausnahmen behandelt:
* Trainingsbuchungen werden nicht zum Umsatzzähler hinzugefügt
* Statt dem Verschlüsselten Umsatzzähler wird im maschinenlesbaren Code der BASE64-Wert der Zeichenkette "TRAIN" gespeichert (entspricht "VFJBSU4").
* Die Belege vor und nach der Trainingsbuchung/Trainingsbuchungen werden normal behandelt.

Relevanter Code:
methode _prepareSignatureData_ in [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java)


***

**"_Die Daten des Datenerfassungsprotokolls sind zumindest vierteljährlich auf einem elektronischen externen Medium unveränderbar zu sichern._" Jedoch gibt die Erläuterung an: "_Als externes Medium können beispielsweise externe Festplatten oder USB-Sticks verwendet werden._" Übliche Speichermedien wie USB-Geräte sind jedoch veränderbar. Wie ist der Text hier auszulegen?**

Das unveränderbar muss sich ja nicht auf das Medium beziehen. Das Exportformat ist aufgrund der kryptographischen Verkettung und der aufgebrachten Signaturen bereits unveränderbar (zumindest die wesentlichen Teile - die Belegsignaturen und deren Verknüpfung). Die Variante USB ist auch deswegen angeführt, weil dies bei einer Vorortkontrolle durch die Finanzverwaltung das Mittel der Wahl sein wird, die Kontrolle am mitgebrachten Laptop sicherzustellen.  

Relevanter Code für DEP-Export: Methode _exportDEP_ in https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/DEP/SimpleMemoryDEPModule.java