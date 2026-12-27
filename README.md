# Labo Nessus + Metasploitable 2

Petit labo que j'ai monté cet automne pendant mon DEC en informatique. Le but : scanner avec Nessus une machine pleine de failles, sans l'exposer à Internet.

J'ai deux VM Linux dans VirtualBox : une Ubuntu 24.04 avec Nessus Essentials, et Metasploitable 2 comme cible.

## Le réseau

J'ai mis Ubuntu en NAT le temps d'installer Nessus et de télécharger ses plugins. Ensuite, j'ai placé les deux VM sur un réseau privé hôte (host-only) : elles se voient entre elles, mais la cible n'a pas accès à Internet. Un `ifconfig` pour trouver son adresse, un `ping` pour vérifier, puis j'ai lancé un Basic Network Scan.

## Ce qui m'a bloqué

Metasploitable plantait au démarrage (kernel panic). La VM avait deux processeurs, et dans ce cas VirtualBox active l'I/O APIC, que son vieux noyau ne supporte pas. Avec un seul processeur et l'I/O APIC désactivé, elle démarre normalement.

Nessus n'arrivait pas non plus à télécharger ses plugins. C'était juste la VM Ubuntu qui n'avait pas Internet. Une fois en NAT, c'est passé.

Je me suis aidé d'une IA pour régler le plantage et faire une partie de l'installation.

Si vous refaites ce labo, gardez Metasploitable sur un réseau isolé et scannez seulement vos propres machines.
