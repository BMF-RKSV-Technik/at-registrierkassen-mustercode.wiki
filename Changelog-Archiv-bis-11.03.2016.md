# Change Log
 - **25.11.2015**: Release 0.5 veröffentlicht
	 - **Information**:
		 - **Brutto/Netto Beträge im Steuersatz:** Es werden Netto-Beträge in den Feldern für die Steuer-Sätze verwendet. Somit werden auch Netto-Beträge zum Umsatzzähler addiert/subtrahiert.
	 - **Änderungen**:
		 - **Trainingsbuchungen**: tatt "TRAIN" wird die Zeichenkette "TRA" Base64-kodiert im Umsatzzähler abgelegt. Damit ist es nun aufgrund der Länge eindeutig zwischen einem echtem verschlüsselten Umsatzzähler und Storno/Trainings-Belegen zu unterscheiden (Der Umsatzzähler muss min. 5 byte lang sein, daher ist diese eindeutige Unterscheidung mit diesen kurzen Zeichenketten möglich).
		 - **Steuer Satz "Null"** muss in Umsatzzähler eingehen, es gibt also keinen Unterschied zu den anderen Steuersätzen (In Release 0.4 hatte dieser Satz keinen Einfluss auf den Umsatzzähler).
	 - **Features**:
		 - **Storno**:  Storno-Belege werden im Feld Umsatzzähler markiert. Statt dem Umsatzzähler wird hier der BASE64 kodierte Wert der Zeichenkette "STO" verwendet. Damit ist eine eindeutige Erkennung von Stornobelegen möglich. Ein Stornobeleg darf nicht mit normalen Buchungen vermischt werden, es können aber mehere Steuersätze gleichzeitig in einem Beleg storniert werden. Storno-Beträge können positive/negative Werte enthalten, wobei ein negativer Wert wohl der gängige Fall sein wird. Der Umsatzzähler wird bei einem Stornobeleg natürlich beeinflusst (im Gegensatz zu einer Trainingsbuchung). 
		 - **Verschlüsselung**: Da der CTR Modus nicht in allen Programmiersprachen verfügbar ist, wurden zwei weitere Varianten hingefügt, die zeigen wie die Ver/Entschlüsselung mit AES-CFB oder AES-ECB durchgeführt werden kann. Siehe Methode *updateTurnOverCounterAndAddToDataToBeSigned* in Klasse [DemoCashBox](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/DemoCashBox.java) 
 - **29.10.2015**: Release 0.4 veröffentlicht (Bitte **unbedingt die Hinweise vom 30.10.2015** beachten, wurden einen Tag nach Veröffentlichung der Release hinzugefügt).
	 - Features:
		 - Demo:
			 - Trainingsbuchungen sind nun inkludiert (siehe [FAQ](https://github.com/a-sit-plus/at-registrierkassen-mustercode/wiki/Erl%C3%A4uterungen-FAQ)):
				 - **WICHTIGER HINWEIS 30.10.2015**: Aktuelle Vorgehensweise muss noch geklärt werden, da die Verordnung die Kennzeichung des maschinelesbaren Codes mit "Trainingsbuchung" fordert, dies aber bei der aktuellen Lösung genau genommen nicht der Fall ist. ("TRAIN" statt Umsatzzähler).
			 - Stornobuchungen sind nun inkludiert: erkennbar durch negative Werte (siehe [FAQ](https://github.com/a-sit-plus/at-registrierkassen-mustercode/wiki/Erl%C3%A4uterungen-FAQ)): 
				 - **WICHTIGER HINWEIS 30.10.2015**: in der aktuellen Version werden Stornos und Buchungen vermischt. Diese Vermischung darf nicht vorkommen. Das aktuelle Beispiel zeigt nur wie der Umsatzzähler davon betroffen ist. Korrekte Stornobuchungen werden in der nächsten Version hinzugefügt bzw. auch on den Prüfwerkzeugen unterstützt.
				 - **WICHTIGER HINWEIS 30.10.2015**: Eine Stornobuchung kann durch ein negative Vorzeichen eindeutig erkannt werden. Allerdings ist bei der in 0.4 demonstrierten Lösung nicht die in der Verordnung geforderte Kennzeichnung "Stornobuchung" enthalten.
			 - "Manuelles JWS" Modul hinzugefügt: Dieses Modul zeigt wie die JWS Signatur sehr einfach ohne externe Libs erstellt werden kann (siehe [ManualJWSModule](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/signature/jws/ManualJWSModule.java))
			 - Basis PKCS11-Signatureinheit hinzugefügt. PKCS11 ist ein Standard der weite Verwendung in Signaturprodukten findet. Um PKCS11 verwenden zu können müssen die Parameter im Modul angepasst werden (Pfad, Key Alias) (siehe [PKCS11SignatureModule](https://github.com/a-sit-plus/at-registrierkassen-mustercode/blob/master/regkassen-core/src/main/java/at/asitplus/regkassen/core/modules/signature/rawsignatureprovider/PKCS11SignatureModule.java))
		 - Prüfung:
			 - Prüfungsmodul kann nun Trainingsbuchungen überprüfen
		 - Änderungen nach Absprache mit BMF:
			 - Umsatzzähler repräsentiert nun €-Cent (vorher €). Damit entfällt die Problematik der Rundung (siehe [FAQ](https://github.com/a-sit-plus/at-registrierkassen-mustercode/wiki/Erl%C3%A4uterungen-FAQ))
		 - Kleine Änderungen
			 - Demo Code generiert jetzt 50 statt 15 Belege
		 - Behobene Bugs (Demo und Prüfung)
			 - Verkettung: Es wurde fäschlicherweise im Demo-Code der rohe QR-Code des letzten Belegs für die Verkettung verwendet. In Übereinstimmung mit der Detailspezifikation muss dies die JWS-Kompakt-Repräsentation sein.
			 - MWST-Satz-Null: Dieser Betrag wurde fäschlicherweise zum Umsatzzähler addiert
				 - **WICHTIGER HINWEIS 30.10.2015**: Das Verhalten, dass der Null-Satz nicht zum Umsatzzähler addiert wird ist vor allem bei UST-befreiten Unternehmen problematisch.
			 - OCR-Rep: Die OCR-Bsps enthielten den gleichen Wert für Umsatzzähler und Verkettungswert
 - **14.10.2015**: Release 0.3 veröffentlicht
	 - Features:
		 - Demo:
			 - Simulation von beschädigter Signatureinrichtung in Demo, Standard Ergebnis für DEP-Export-Format enthält nun Belege die nicht signiert werden konnten
			 - Simulation von Zertifikatwechsel, Standard Ergebnis für DEP-Export-Format enthält nun immer zwei Zertifikate
			 - AES Schlüssel wird bei Demo mitausgegeben, damit ist Prüfung von Umsatzzähler möglich
		 - Prüfung:
			 - Prüfung von DEP-Export-Dateien die Belege von ausgefallenen Signatureinrichtungen beinhalten
			 - Prüfung akzeptiert nun "0,00" und "0.00" als Dezimalformat (Spezifikation sieht nur "0,00" vor)
			 - Prüfung überprüft nun ob in DEP-Export Kassen-ID/Belegnummer Kombination eindeutig (darf nur einmal vorkommen)
			 - Prüfung von korrekter Abbildung des Umsatzzählers (AES Schlüssel benötigt)
			 - Prüfung von DEP-Export-Files die mehr als ein Signaturzertifikat enthalten
	 - Behobene Bugs:
		 - Falsche Suite: https://github.com/a-sit-plus/at-registrierkassen-mustercode/issues/6
		 - Falsches Dezimalformat, Erstellung nun im Format 0,00. Prüfung akzeptiert 0.00 und 0,00 https://github.com/a-sit-plus/at-registrierkassen-mustercode/issues/2
		 - Falscher Identifier im DEP-Export-Format: https://github.com/a-sit-plus/at-registrierkassen-mustercode/issues/1
		 - Falsches Runden der MWST-Sätze beim Addieren für den Umsatzzähler https://github.com/a-sit-plus/at-registrierkassen-mustercode/issues/7
 - **12.10.2015**: Release 0.2 veröffentlicht
	* **Wichtige Änderungen**:
		* Erweiterung der Prüfwerkzeuge
			* Detaillierte Prüfung von einzelnen Belegen (vor allem Format)
			* Detaillierte Prüfung des DEP-Export-Formats (vor allem Format)
			* Detaillierte Rückmeldungen zu Formatfehlern (MWST-Sätze, BASE64, RK Suite etc.)
	* Detailänderungen
		* Hinzufügen von Provider-unabhängigen [Nimbus JWS Library](https://bitbucket.org/connect2id/nimbus-jose-jwt/wiki/Home) (Demo-Code noch nicht Provider-unabhängig)
		* Entfernen des rudimentären Prüf-Codes
- **02.10.2015**: Release 0.1 auf GitHub veröffentlicht