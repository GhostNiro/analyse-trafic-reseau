# Expérience 2 : HTTPS et chiffrement TLS

## Objectif

Comparer avec l'expérience 1 : que voit-on quand la même page est demandée en HTTPS ? Le contenu est-il encore lisible ?

## Contexte

- Commande exécutée : `curl.exe -4 https://example.com`
- Mon PC : `10.110.49.184`, port **62770**
- Le serveur : `104.20.23.154` (la deuxième adresse renvoyée par le DNS), port **443** (HTTPS)
- Filtres Wireshark : `tls && ip.addr == 104.20.23.154`, puis `tcp.port == 443`
- Capture brute conservée hors du dépôt (`02-https.pcapng`)

![Paquets TLS](../captures/04-tls.png)

## Paquets clés

| N° | Qui envoie | Info | Rôle |
|----|------------|------|------|
| 31 | Client | `SYN` | Début de la connexion TCP (comme en HTTP) |
| 32 | Serveur | `SYN, ACK` | Réponse du serveur |
| 33 | Client | `ACK` | Connexion TCP établie |
| 34 | Client | `Client Hello (SNI=example.com)` | Début du handshake TLS |
| 37 | Serveur | `Server Hello, Change Cipher Spec` | Le serveur choisit les paramètres (TLS 1.3) |
| 40 | Serveur | `Application Data` | Suite du handshake, déjà chiffrée (certificat) |
| 57 | Client | `Change Cipher Spec, Application Data` | Le client termine le handshake |
| 58 à 66 | Les deux | `Application Data` | Requête et réponse HTTP, **chiffrées** |
| 67 à 73 | Les deux | `FIN`, `ACK` | Fermeture de la connexion |

## Explication

### 1. D'abord TCP, puis TLS

La connexion TCP s'ouvre exactement comme en HTTP (`SYN`, `SYN-ACK`, `ACK`, environ 43 ms entre `SYN` et `SYN-ACK`). **TLS** s'ajoute ensuite par-dessus, avant tout échange HTTP.

### 2. Le handshake TLS (paquets 34 à 57)

1. Le client envoie le **Client Hello** : versions de TLS et algorithmes de chiffrement qu'il accepte, plus de quoi calculer une clé.
2. Le serveur répond avec le **Server Hello** : il choisit les paramètres (TLS 1.3) et envoie sa part du calcul de clé.
3. Chacun calcule la **même clé secrète** sans qu'elle ait circulé sur le réseau. Dès cet instant, tout est chiffré.
4. Le serveur prouve son identité avec un **certificat**, envoyé déjà chiffré (c'est pourquoi on ne voit que `Application Data`).

### 3. Ce qui reste visible : le SNI

Dans le `Client Hello`, le nom du site (`SNI=example.com`) est envoyé **en clair**, car le serveur héberge de nombreux sites et doit savoir lequel est demandé.

### 4. Le contenu chiffré

Avec **Suivre > Flux TCP** sur le paquet 34, on ne lit presque rien : seuls `example.com` et `http/1.1` (la version de HTTP annoncée) apparaissent au début. Le reste est illisible : la requête `GET`, la réponse `200 OK` et la page HTML.

![Flux TCP chiffré](../captures/05-https-chiffre.png)

Au total, la conversation fait **6469 octets**, contre 1008 en HTTP. Le surplus vient surtout du handshake TLS, notamment du certificat.

### 5. Comparaison HTTP / HTTPS

| | HTTP (exp. 1) | HTTPS (exp. 2) |
|---|---|---|
| Port | 80 | 443 |
| Contenu lisible par un observateur | Oui (requête, en-têtes, page) | Non |
| Nom du site visible | Oui | Oui (SNI) |
| Page demandée (`/…`) visible | Oui | Non |
| Volume échangé | 1008 octets | 6469 octets |

### 6. Les lignes rouges : retransmissions (paquets 64, 68, 69)

Wireshark signale que le même segment de 27 octets est apparu plusieurs fois. Le client a répondu avec un `ACK` indiquant qu'il avait déjà reçu ces données (une option appelée SACK, avec `SLE`/`SRE`). Les doublons peuvent venir du Wi-Fi ou de la capture. **Sans conséquence ici** : la connexion s'est terminée normalement.

### 7. Le bruit QUIC

Un premier filtre `tls` affichait aussi des lignes `QUIC`. C'est du HTTP/3, sur UDP, envoyé par une autre application de mon PC. Ce n'est pas lié à `curl`, donc ignoré.

## Ce qu'on retient

- HTTPS = **TCP + TLS + HTTP** : même chemin qu'en HTTP, avec une étape de chiffrement en plus.
- Un observateur du réseau voit **où** je vais (IP, nom du site), pas **ce que** je fais sur le site.
- Le chiffrement a un petit coût : un handshake supplémentaire et plus d'octets échangés.
