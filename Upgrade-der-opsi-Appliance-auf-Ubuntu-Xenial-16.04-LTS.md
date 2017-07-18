Ein Upgrade der opsi-Appliance von 14.04 (Trusty) auf 16.04 (Xenial) kann so durchgeführt werden:

- Im ersten Schritt erstellt man einen Snapshot des Systems. Falls das Upgrade aus irgendeinem Grund fehlschlägt, kann man einfach wieder zum funktionierenden Zustand zurückgehen.

- Danach bringt man das System auf den neuesten Paketstand:  
    ``# apt-get update && apt-get dist-upgrade``

- Danach sollte man kontrollieren, ob linuxmuster-opsi mindestens in der Version 1.0.5 vorliegt:  
    ``# dpkg -l | grep linuxmuster-opsi``  
    ``ii  linuxmuster-opsi  1.0.5-0ubuntu0``

- 