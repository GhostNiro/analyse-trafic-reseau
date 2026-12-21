# Expérience 1b : connexion TCP et requête HTTP

## Objectif

Suivre toute la conversation entre mon PC et le serveur d'`example.com` : ouverture de la connexion (TCP), demande de la page (HTTP), puis fermeture.

## Contexte

- Même capture que pour le DNS (`curl.exe -4 http://example.com`)
- Filtre Wireshark : `tcp.port == 80`
- Mon PC : `10.110.49.184`, port **57039** (choisi au hasard)
- Le serveur : `172.66.147.243`, port **80** (HTTP)

![Capture TCP et HTTP](../captures/02-tcp-http.png)

## Paquets clés

| N° | Qui envoie | Type | Détail |
|----|------------|------|--------|
| 474 | Client | `SYN` | « Je veux me connecter » |
| 488 | Serveur | `SYN, ACK` | « D'accord » |
| 489 | Client | `ACK` | « Parfait » : connexion établie |
| 490 | Client | HTTP `GET / HTTP/1.1` | Demande de la page d'accueil |
| 496 | Serveur | `ACK` | « J'ai bien reçu ta requête » (`Ack=76`) |
| 513 | Serveur | `PSH, ACK` | Envoi de 928 octets de données |
| 514 | Serveur | HTTP `200 OK` | Fin de la réponse (`text/html`) |
| 515 | Client | `ACK` | « J'ai bien tout reçu » (`Ack=934`) |
| 516 | Client | `FIN, ACK` | « J'ai fini » |
| 524 | Serveur | `ACK` | Il confirme |
| 528 | Serveur | `FIN, ACK` | « Moi aussi j'ai fini » |
| 529 | Client | `ACK` | Connexion fermée |

## Explication

### 1. Le handshake TCP (paquets 474 à 489)

Avant d'échanger des données, les deux machines s'accordent en trois temps : `SYN`, `SYN-ACK`, `ACK`.

- Entre le `SYN` et le `SYN-ACK`, il s'écoule environ **29 ms** : c'est à peu près le temps d'un aller-retour réseau avec le serveur.
- Chaque côté annonce la taille maximale de segment qu'il accepte (`MSS` : 1460 pour mon PC, 1390 pour le serveur).

### 2. La requête et la réponse HTTP (paquets 490 à 515)

- Le `GET / HTTP/1.1` fait **75 octets** : le serveur répond `Ack=76` (75 octets reçus, il attend le suivant).
- La réponse arrive en deux paquets : 928 octets (513) puis 5 octets (514). Wireshark les regroupe (« TCP PDU reassembled »).
- Total reçu : 928 + 5 = 933 octets, d'où `Ack=934` côté client.
- Les 5 derniers octets sont le `0` final du mode **chunked** (`Transfer-Encoding: chunked`), qui signale la fin de la réponse.

### 3. Le contenu en clair

Avec un clic droit sur le paquet 490, puis **Suivre > Flux TCP**, on lit toute la conversation (1008 octets au total : 75 + 933).

![Flux TCP en clair](../captures/03-http-en-clair.png)

- **Requête** : `GET /`, `Host: example.com`, `User-Agent: curl/8.23.0`, `Accept: */*`
- **Réponse** : `HTTP/1.1 200 OK`, `Content-Type: text/html`, `Server: cloudflare`, puis la page HTML.

### 4. La fermeture (paquets 516 à 529)

Chaque côté ferme sa direction avec un `FIN`, confirmé par un `ACK`. Ici, c'est le client qui commence (516), puis le serveur (528).

## Ce qu'on retient

- Une page web, c'est : **DNS** (trouver l'IP) → **TCP** (ouvrir la connexion) → **HTTP** (demander la page) → **fermeture**.
- Les numéros `Seq` et `Ack` comptent les octets envoyés et reçus pour vérifier que rien ne se perd.
- En HTTP, tout est **lisible en clair** par quiconque voit le trafic : c'est la raison d'être du HTTPS (expérience 2).
