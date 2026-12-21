# Expérience 3 : ping et ICMP

## Objectif

Comprendre comment un PC teste si une machine est joignable et mesure son temps de réponse, avec le protocole **ICMP**.

## Contexte

- Cache DNS vidé avant la capture : `ipconfig /flushdns`
- Commande exécutée : `ping -4 -n 4 example.com` (4 envois, IPv4)
- Mon PC : `10.110.49.184`
- La cible : `104.20.23.154`
- Filtre Wireshark : `icmp`
- Capture brute conservée hors du dépôt (`03-ping.pcapng`)

![Paquets ICMP](../captures/06-icmp.png)

## Qu'est-ce qu'ICMP ?

**ICMP** est un protocole « de service » : les machines s'en servent pour se signaler des informations sur le réseau (machine joignable, destination injoignable, etc.). Il n'a **ni port ni connexion TCP**. L'outil `ping` l'utilise pour envoyer un message **Echo request** (« es-tu là ? ») et attendre un **Echo reply** (« oui »).

## Paquets clés

4 paires requête/réponse, une par envoi :

| Envoi | Requête (n°) | Réponse (n°) | `seq` | Latence |
|-------|--------------|--------------|-------|---------|
| 1 | 49 | 50 | 26 | ~39 ms |
| 2 | 53 | 54 | 27 | ~49 ms |
| 3 | 55 | 56 | 28 | ~204 ms |
| 4 | 70 | 71 | 29 | ~61 ms |

## Explication

### 1. Un simple aller-retour

Mon PC envoie une requête, la cible répond. C'est tout : pas de handshake, pas de fermeture. Les requêtes partent environ **toutes les secondes**, rythme par défaut de `ping`.

### 2. La latence

Sur une ligne `reply`, la colonne **Delta** donne le temps écoulé depuis la requête : c'est la **latence**. Ici entre 39 et 204 ms. Le troisième envoi est nettement plus lent, ce qui est courant en Wi-Fi : la latence varie d'un paquet à l'autre.

### 3. Associer requêtes et réponses

Chaque paquet porte un **Identifier** (`0x0001`, le même pour toute la session de ping) et un **Sequence Number** (26, 27, 28, 29). Ils servent à associer chaque réponse à sa requête : Wireshark l'indique d'ailleurs lui-même (`reply in 50`). Les numéros commencent à 26, ce qui n'a pas d'importance.

### 4. Le TTL

Le **TTL** (Time To Live) est un compteur placé dans chaque paquet IP : chaque routeur traversé le diminue de 1, et le paquet est détruit à 0, ce qui évite qu'il tourne indéfiniment.

- Ma requête part avec `ttl=128` (valeur de départ habituelle de Windows).
- La réponse arrive avec `ttl=50`. Si le serveur est parti de 64 (valeur courante sous Linux), elle a traversé environ **14 routeurs**. C'est une estimation, pas une mesure exacte.

### 5. Le détail d'un paquet

![Détail du paquet ICMP](../captures/07-icmp-detail.png)

**En-tête IP** :

| Champ | Valeur | Signification |
|-------|--------|---------------|
| Version | 4 | IPv4 |
| Header Length | 20 octets | Taille de l'en-tête IP |
| Total Length | 60 | 20 (IP) + 8 (ICMP) + 32 (données) |
| Flags / Fragment Offset | 0 / 0 | Paquet non fragmenté |
| Time to Live | 128 | Voir plus haut |
| Protocol | ICMP (1) | Ce que transporte IP (TCP vaut 6, UDP vaut 17) |

**Message ICMP** :

| Champ | Valeur | Signification |
|-------|--------|---------------|
| Type | 8 (Echo request) | « Es-tu là ? » (la réponse est de type 0) |
| Code | 0 | Pas de précision supplémentaire |
| Checksum | `0x4d41` [correct] | Le message n'a pas été altéré |
| Data | 32 octets | Remplissage (l'alphabet, sous Windows) |

La taille totale d'une trame est de **74 octets** : 14 (Ethernet) + 20 (IP) + 8 (ICMP) + 32 (données).

## Ce qu'on retient

- Les paquets sont emboîtés : **Ethernet > IP > ICMP > données**. Le champ `Protocol` de l'en-tête IP indique ce qu'il y a à l'intérieur.
- ICMP n'a **aucun port** : un message est identifié par son `Type`, son `Identifier` et son `Sequence Number`.
- `ping` prouve qu'une machine est **joignable** et mesure la **latence**. L'absence de réponse ne signifie pas toujours une panne : certains serveurs bloquent volontairement le ping.
- Le **TTL** donne une idée de la distance (en nombre de routeurs) entre deux machines.
