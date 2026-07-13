# NetPractice

![Type](https://img.shields.io/badge/type-R%C3%A9seau-teal) ![Format](https://img.shields.io/badge/format-configs_JSON-lightgrey)

Exercices d'adressage TCP/IP : chaque niveau présente un schéma réseau cassé à réparer en remplissant les adresses IP, masques de sous-réseau et routes manquants jusqu'à ce que chaque paquet atteigne sa destination. Ce dépôt contient les solutions exportées des 10 niveaux (`level1.json` → `level10.json`).

## À quoi ressemble un niveau

```mermaid
flowchart LR
    subgraph LAN_A["LAN A — 104.198.14.0/27"]
        H1["hôte A1<br/>104.198.14.1/27"]
        H2["hôte A2<br/>104.198.14.2/27"]
    end
    subgraph LAN_B["LAN B — 104.198.14.32/27"]
        H3["hôte B1<br/>104.198.14.33/27"]
    end
    R["routeur R<br/>if0 : 104.198.14.30/27<br/>if1 : 104.198.14.62/27"]
    I((Internet<br/>route par défaut → R))
    H1 --- R
    H2 --- R
    R --- H3
    R --- I
```

Contraintes à satisfaire :

- les hôtes d'un même LAN partagent un réseau (`IP & masque` identiques)
- pas de collision d'adresses ; les adresses réseau et broadcast restent inutilisées
- les plages privées ne fuient jamais côté Internet
- chaque table de routage a un next hop joignable

## Progression de difficulté

| Niveaux | Contenu |
|:---:|---|
| 1–3 | raisonnement même-sous-réseau, plages d'hôtes valides, masques /24 |
| 4–6 | routeurs multi-interfaces, routes par défaut `0.0.0.0/0` |
| 7–8 | subnetting d'une plage en tranches /25 → /30 sans chevauchement |
| 9–10 | topologies multi-routeurs, chaînes de routes, règles de passerelle Internet |

## Méthode

1. Convertir le masque en préfixe (`255.255.255.128` = `/25`) et calculer la taille de bloc (`2^(32−préfixe)`).
2. Noter le réseau et le broadcast de chaque sous-réseau — les hôtes utilisables vivent strictement entre les deux.
3. Faire correspondre les deux bouts de chaque lien : même sous-réseau, bits d'hôte différents.
4. Suivre chaque paquet saut par saut dans les tables de routage.
