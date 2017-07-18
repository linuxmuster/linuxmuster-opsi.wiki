## opsi anwenden

### opsi-Produkte installieren
Auf dem opsi-System sind im Auslieferungszustand noch keine Produkte vorhanden, sodass auch noch keine Software verteilt werden kann. Um das lokale Repository zu füllen, loggen Sie sich als _root_ auf dem opsi-Server ein und starten den Befehl:  
``# opsi-product-updater -vv``  
In der Folge werden sämtliche auf den freien Repositories gelagerten opsi-Pakete in das lokale Repository unter _/var/lib/opsi/repository_ heruntergeladen und nach _/var/lib/opsi/depot_ installiert. Je nach Internetanbindung kann das bis zu 60 Minuten dauern.  

Dokumentation zum Werkzeug **opsi-product-updater** finden Sie online bei [uib gmbh](http:_uib.de) im [opsi-Handbuch](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html) in den Abschnitten [4.4](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html#opsi-manual-configuration-tools-opsi-package-manager) und [4.5](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html#opsi-manual-configuration-tools-opsi-productupdater).  

### Windows-Clients ins opsi-Management aufnehmen
Welche Clients ins opsi-Management aufgenommen werden sollen, wird über das PXE-Flag des Hosteintrags in der Datei _/etc/linuxmuster/workstations_ gesteuert (Feld 10):

Wert | PXE-Boot-Methode | Bedeutung
--|---|--
0 | Kein PXE-Boot | Clients werden nur ins DHCP-/DNS-System eingetragen.
1 (oder 22) | Linbo-PXE-Boot | Standard-PXE-Boot über **Linbo**.
2 | Linbo-PXE-Boot | Standard-PXE-Boot mit opsi-Management.
3 | opsi-PXE-Boot | Opsi-Management plus Nutzung von Opsi-Netboot-Produkten (z.B. automat. Windows-Installation).

Bei Wert _2_ oder _3_ werden die Clients beim Workstationsimport zusätzlich ins opsi-Management eingetragen und können dann über das [Managementinterface opsi-configed](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html#opsi-manual-configuration-tools-opsi-configed) verwaltet werden. Wird eine _2_ eingetragen, bootet der Client wie gehabt **Linbo** über PXE, bei einer _3_ wird der PXE-Boot auf den opsi-Server umgeleitet. Mit Hilfe dieser Einstellung können die [opsi-Netboot-Produkte](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html#opsi-manual-netboot-products) genutzt werden, also zum Beispiel eine [vollautomatische Windowsinstallation](http:_download.uib.de/opsi4.0/doc/html/opsi-manual/opsi-manual.html#opsi-manual-netboot-unattended) durchgeführt werden.

Um einen Client unter opsi-Management zu stellen, sind also nur zwei Schritte notwendig:
- PXE-Flag des Hosteintrags in _/etc/linuxmuster/workstations_ auf _2_ oder _3_ stellen. Beispiel:   ``r100;r100-pc01;win7;52:54:00:DD:EE:FF;10.16.100.1;1;1;1;1;1;2``
- Workstationsimport starten:  
``# import_workstations``

  **Bitte beachten**: Hostnamen von Clients, die unter opsi-Management gestellt werden sollen, dürfen **nicht länger als 15 Zeichen** sein. Siehe MS KB 909264: [Namenskonventionen in Active Directory für Computer, Domänen, Standorte und Organisationseinheiten](http:_support.microsoft.com/kb/909264).

### opsi-installiertes Windows und Linbo-Imaging

Ein per opsi-Netbootprodukt installiertes Windows lässt sich später mit **Linbo** verwalten. Allerdings sind ein Paar Dinge zu beachten, da die Vorgaben zur Partitionierung bei Opsi relativ unflexibel sind:
- Bei der Konfiguration des entsprechenden Netboot-Produkts (z. Bsp. _win7-x64_) ist darauf zu achten, dass
  - keine Bootpartition erstellt wird (Eigenschaft  _boot\_partition\_size_ auf Wert _0_ setzen),
  - keine Datenpartition erstellt wird (Eigenschaft _data\_partition\_create_ auf Wert _false_ setzen) und
  - die Partitionsgröße der Systempartition auf einen absoluten Wert eingestellt wird (z. Bsp. _50G_), nicht auf einen Prozentwert!
  - Bei der Erstellung der start.conf-Datei ist dann darauf zu achten, dass die Größe der ersten Systempartition entsprechend definiert wird (z. Bsp. _50G_).
  - Größe und Anzahl der folgenden Partitionen ist frei wählbar.
  - Beim ersten Linbo-Boot des Clients passt man mit einem **linbo-remote**-Befehl die Partitionierung unter Beibehaltung der von Opsi angelegten ersten Systempartition an. Hier ein Beispielbefehl, der die Partitionsgrenzen neu setzt und zusätzlich die Partitionen 2 und 3 entsprechend den start.conf-Vorgaben formatiert:  
  ``# linbo-remote -c partition,format:2,format:3 -i <client>``
  - Indem die Partitionsgröße, die in der start.conf-Datei für die erste Partition definiert wurde exakt der entspricht, die im opsi-Produkt angegeben wurde, bleiben die Daten der Systempartition erhalten. Der nachfolgende Bereich der Festplatte wird entsprechend der start.conf-Vorgaben partitioniert und formatiert.
  - Anschließend setzt man das PXE-Flag des Clients in der Workstationsdatei auf _2_ und startet den Workstationsimport.
  - Nun lässt sich der Client mit **Linbo** imagen und Software  mit **opsi** installieren.
