# Analyse du trafic réseau avec Wireshark

Projet d'apprentissage : observer en détail ce qui se passe sur le réseau quand j'ouvre une page web, avec de vraies captures de mon propre trafic.

## En bref

Quand je tape une adresse comme `example.com`, mon ordinateur fait en quelques centièmes de seconde :

1. **Trouver l'adresse** : il demande à un annuaire (le DNS) où se trouve le site.
2. **Se connecter** : lui et le serveur se saluent avant d'échanger (TCP).
3. **Demander la page** : il la demande, le serveur l'envoie (HTTP).
4. **Fermer** : chacun met fin à la conversation proprement.

J'ai capturé chacune de ces étapes avec **Wireshark**, mesuré leur durée, puis comparé avec une version chiffrée (HTTPS). Le tout représente environ **0,2 seconde**.

## Schéma

![Trajet d'une page web](schemas/01-trajet-page-web.png)

*Mesures réelles issues de mes captures. Le fichier modifiable est `schemas/01-trajet-page-web.drawio`.*

## Les 4 expériences

| # | Expérience | Ce que j'ai observé | Détail |
|---|------------|---------------------|--------|
| 1 | **Page web en HTTP** | La requête DNS, la connexion TCP, la page demandée puis la fermeture. Tout le contenu est **lisible en clair**. | [DNS](docs/01-dns.md) · [TCP et HTTP](docs/02-tcp-http.md) |
| 2 | **Page web en HTTPS** | Même trajet, avec une étape de chiffrement en plus (TLS). Le contenu est **illisible**, seul le nom du site reste visible. | [HTTPS](docs/03-https.md) |
| 3 | **Ping** | Un simple aller-retour (ICMP) qui mesure si une machine répond et en combien de temps. | [ICMP](docs/04-icmp.md) |
| 4 | **Requêtes DNS avec `nslookup`** | Une seule commande déclenche trois requêtes de types différents (`PTR`, `A`, `AAAA`). | [DNS détaillé](docs/05-dns-nslookup.md) |

## Résultats clés

| Mesure | Valeur |
|--------|--------|
| Résolution DNS (requête → réponse) | ~52 ms |
| Poignée de main TCP (`SYN` → `SYN-ACK`) | ~29 ms |
| Requête `GET` → réponse `200 OK` | ~67 ms |
| Fermeture de la connexion | ~42 ms |
| Données échangées en HTTP | 1 008 octets |
| Données échangées en HTTPS | 6 469 octets |
| Latence du ping | 39 à 204 ms |
| TTL du ping | 128 à l'aller, 50 au retour (environ 14 routeurs) |

## Détails techniques

- **DNS** : UDP port 53, requêtes `A`, `AAAA` et `PTR`, identifiant de transaction pour associer chaque réponse à sa question, réponses multiples avec ordre tournant.
- **TCP** : poignée de main en trois temps, numéros `Seq` / `Ack`, négociation du `MSS`, fermeture par `FIN` / `ACK`, retransmissions repérées et expliquées.
- **HTTP** : `GET / HTTP/1.1`, en-têtes, réponse `200 OK` en `Transfer-Encoding: chunked`, lecture du flux avec *Suivre le flux TCP*.
- **TLS 1.3** : `Client Hello` avec SNI en clair, `Server Hello`, puis `Application Data` chiffrées. Le trafic QUIC parasite est écarté avec un filtre.
- **ICMP** : `Echo request` / `Echo reply` (types 8 et 0), analyse de l'en-tête IP (TTL, Protocol, Total Length) et du message ICMP.

## Compétences mobilisées

- Capture et analyse de trafic avec Wireshark (filtres d'affichage, lecture des paquets, suivi de flux)
- Compréhension des protocoles IP, DNS, TCP, HTTP, HTTPS/TLS et ICMP
- Diagnostic : identification de retransmissions et de trafic parasite
- Documentation technique et schémas lisibles pour un public non technique
- Hygiène de données : masquage des informations personnelles avant publication

## Outils

Wireshark · `curl` · `nslookup` · `ping` · PowerShell · Git et GitHub · draw.io (Windows)

## Structure du dépôt

```
analyse-trafic-reseau/
├── README.md
├── captures/    9 captures d'écran Wireshark
├── docs/        une note d'analyse par expérience
└── schemas/     schéma du trajet (PNG et fichier draw.io modifiable)
```

## Méthode et confidentialité

- Seul **mon propre trafic** a été capturé, vers `example.com`, un domaine prévu pour la documentation.
- Avant chaque capture : fermeture des autres applications et `ipconfig /flushdns` pour forcer une vraie requête DNS.
- Les fichiers de capture bruts (`.pcapng`) sont conservés **hors du dépôt**.
- Les adresses MAC et IPv6 de mon ordinateur ont été exclues ou masquées sur les captures d'écran.

## Reproduire

1. Installer [Wireshark](https://www.wireshark.org) (avec Npcap sous Windows).
2. Vider le cache DNS : `ipconfig /flushdns`, puis lancer une capture.
3. Exécuter une commande : `curl.exe -4 http://example.com`, `curl.exe -4 https://example.com`, `ping -4 -n 4 example.com` ou `nslookup example.com`.
4. Arrêter la capture et appliquer un filtre : `dns`, `tcp.port == 80`, `tls`, `icmp`.
