## Upgrade der auf Ubuntu 14.04 (Trusty) basierenden opsi-Appliance auf 16.04 (Xenial)

### Schritt-für-Schritt-Anleitung:

- Im ersten Schritt erstellt man einen Snapshot der opsi-VM. Falls das Upgrade aus irgendeinem Grund fehlschlägt, kann man einfach wieder zum funktionierenden Zustand zurückgehen.

- Danach bringt man das System auf den neuesten Paketstand:  
``# apt-get update && apt-get -y dist-upgrade``

- Bevor es losgeht sollte man noch kontrollieren, ob _linuxmuster-opsi_ mindestens in der Version 1.0.5 vorliegt:  
``# dpkg -l | grep linuxmuster-opsi``  
``ii  linuxmuster-opsi  1.0.5-0ubuntu0``

- In _/etc/apt/sources.list_ muss _trusty_ gegen _xenial_ ausgetauscht werden:  
``# sed -i 's|trusty|xenial|g' /etc/apt/sources.list``

- In _/etc/apt/sources.list.d/opsi.list_ muss _14.04_ gegen _16.04_ ausgetauscht werden:  
``# sed -i 's|14.04|16.04|g' /etc/apt/sources.list.d/opsi.list``

- Den aktualisierten Opsi-Repository-Key benötigt man auch noch:  
``# wget http://download.opensuse.org/repositories/home:/uibmz:/opsi:/opsi40/xUbuntu_16.04/Release.key -O - | apt-key add -``  

- Nun startet man das Upgrade mit den bekannten Befehlen:  
``# apt-get update && apt-get -y dist-upgrade``  
Abfragen während des Upgrades bezüglich Konfigurationsdateien beantwortet man immer mit der Standardantwort [ENTER], um die aktuelle Version beizubehalten.

- Während das Upgrade auf der opsi-Appliance läuft, bringt man am Besten den Server auch gleich auf den neuesten Stand.

- Nach dem Upgrade ist es immer eine gute Idee mit dem Befehl  
``# apt-get autoremove``  
obsolet gewordene Pakete (z. Bsp. alte Kernel) zu entfernen.

- Ist das Upgrade fehlerfrei durchgelaufen, muss die opsi-Appliance neu gestartet werden.

- Abschließend muss auf dem **Server** noch der Befehl  
``# linuxmuster-opsi --setup --password=<opsi-root-Passwort>``  
ausgeführt werden, um den Serverkey auf der opsi-Appliance zu erneuern.  
Wichtig: Der Server muss zuvor auch auf den aktuellen Stand gebracht worden sein!

- Fertig!
