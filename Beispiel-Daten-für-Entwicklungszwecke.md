ACHTUNG: NICHT VON A_SIT PLUS ÜBERPRÜFT. Bitte die Testfälle und das Prüftool für detaillierte Funktionsprüfungen verwenden (siehe Detaildokument, Readme und Releases).


Passend zum Issue #91 gibt es hier "Testdaten" zum überprüfen der eigenen Implementation

ACHTUNG: Die Ergebnisse sind nicht "offiziell" bestätigt - es handelt sich um die Ergebnisse der Implementation von wpichler(Python basierende Implementation, AES CRT Mode), 01af (?) und AndreErb (VB, AES CFB Mode)  

### Basis Daten:
    KassenID: "CashBox01"  
    AES-Key (base64 encoded): "WQRtiiya3hYh/Uz44Bv3x8ETl1nrH6nCdErn69g5/lU="  

### Beleg 1:
    Input für Letzter Signatur Wert: Cashbox01
    SHA256 Hash, davon 8 Bytes im Base64 Format: ByW5rsidWYI=
    Belegnr: "00000000"
    Umsatz: 0
    Verschlüsselter Umsatzzähler: l/swzun6050=

### Beleg 2:
    Belegnr: "00000001" 
    Umsatz: 55,09
    Verschlüsselter Umsatzzähler: ByW5rsidWYI=

### Beleg 3:
    Belegnr: "00000002" 
    Umsatz: 1079,59
    Verschlüsselter Umsatzzähler: WO2eoWfLI3U=