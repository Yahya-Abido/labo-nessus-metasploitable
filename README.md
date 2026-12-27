# Labo Nessus et Metasploitable 2

*A small lab: a Nessus scan of a Metasploitable 2 machine on an isolated VirtualBox network.*

Petit laboratoire réalisé à l'automne 2026, pendant mon DEC en techniques de l'informatique. Deux machines virtuelles Linux dans VirtualBox : une avec Nessus, l'autre volontairement vulnérable.

## Architecture

```mermaid
flowchart LR
    U["Ubuntu 24.04<br/>Nessus Essentials"] <-->|"réseau privé hôte"| M["Metasploitable 2<br/>cible vulnérable"]
    U -.->|"NAT, pour les mises à jour"| I(("Internet"))
```

## Étapes

1. Passer la VM Ubuntu en NAT pour installer Nessus et télécharger ses plugins.
2. Mettre les deux VM sur le même réseau privé hôte, pour isoler la cible.
3. Relever l'adresse de la cible avec `ifconfig` et tester la communication avec `ping`.
4. Lancer un *Basic Network Scan* depuis l'interface de Nessus.

## Problèmes réglés

| Problème | Cause | Solution |
|---|---|---|
| Metasploitable 2 plante au démarrage (*kernel panic*) | Son vieux noyau gère mal l'I/O APIC, que VirtualBox active dès qu'il y a deux processeurs | Un seul processeur, I/O APIC désactivé |
| Les plugins de Nessus ne se téléchargent pas | La VM Ubuntu n'a pas accès à Internet | Carte réseau en NAT, puis nouvelle mise à jour |

Un assistant IA (Claude) m'a aidé pour le diagnostic, une partie de l'installation et la rédaction de cette page.

## Précaution

Metasploitable 2 est vulnérable par conception : elle reste sur un réseau isolé. On ne scanne que ses propres machines, ou celles qu'on a l'autorisation de tester.
