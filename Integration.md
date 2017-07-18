## Integration der Appliance

Erste Schritte auf der opsi-Appliance nach dem Start:
- Nach dem ersten Start als _root_ auf der Konsole einloggen.
- Netzwerkeinstellungen anpassen mit dem Befehl  
``# linuxmuster-opsi --network``
- Die Eingabefelder enthalten Defaultwerte, die sich editieren lassen. Die Übernahme eines Wertes erfolgt mit [ENTER]:  
``Enter interface to use [ens3 ens5]: ``  
``Enter ip address: 10.16.1.2``  
``Enter netmask: 255.240.0.0``  
``Enter gateway address: 10.16.1.254``  
``Enter nameserver address: 10.16.1.1``
- Die Frage nach dem Netzwerkinterface erfolgt nur, wenn mehrere Interfaces erkannt werden.
- Alternativ lassen sich alle Parameter auch auf der Kommandozeile übergeben:  
``# linuxmuster-opsi --network --interface=ens3  --opsiip=10.16.1.2 --netmask=255.240.0.0 --gateway=10.16.1.254 --nameserver=10.16.1.1``  
- Die Passwörter für die administrativen Benutzer _root_ und _opsiadmin_ sollten auch gleich nach dem ersten Start geändert werden:  
``# linuxmuster-opsi --password``
- Der Befehl fragt die Passwörter für beide Benutzer ab. Sie müssen jeweils zur Bestätigung zweimal eingegeben werden.  

Schließlich auf dem Server durchzuführen:
- Die endgültige Integration des opsi-Systems in **linuxmuster.net** muss auf dem Server als Benutzer _root_ mit dem Befehl  
``# linuxmuster-opsi --setup --first``  
abgeschlossen werden.
- Nachdem das opsi-root-Passwort eingegeben wurde, wird eine passwortlose SSH-Verbindung vom Server zum opsi-System eingerichtet.
- Zusätzlich wird der Domänenname konfiguriert und Zertifikate erstellt.
- Danach kann **opsi** genutzt werden.
