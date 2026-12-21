# Expérience 1a : la résolution DNS

## Objectif

Comprendre comment mon PC trouve l'adresse IP de `example.com` avant de se connecter au site.

## Contexte

- Cache DNS vidé avant la capture : `ipconfig /flushdns`
- Capture lancée sur l'interface Wi-Fi dans Wireshark
- Commande exécutée : `curl.exe -4 http://example.com`
- Filtre Wireshark utilisé : `dns`

![Capture DNS](../captures/01-dns.png)

## Paquets clés

| N° | Temps (s) | De → Vers | Contenu |
|----|-----------|-----------|---------|
| 462 | 1.838874 | `10.110.49.184` → `10.110.49.19` | Requête `A example.com` (ID `0x8442`) |
| 468 | 1.890985 | `10.110.49.19` → `10.110.49.184` | Réponse : `172.66.147.243` et `104.20.23.154` |

## Explication

- Mon PC (`10.110.49.184`) demande au serveur DNS (`10.110.49.19`) : « quelle est l'adresse IPv4 de `example.com` ? ». Le type **A** correspond à une adresse IPv4.
- Le serveur répond avec **deux adresses IP**. Le site est hébergé sur un réseau de serveurs (Cloudflare), donc plusieurs adresses sont possibles.
- La requête et la réponse portent le même identifiant (`0x8442`) : c'est ainsi que mon PC sait que la réponse correspond à sa question.
- Le délai entre les deux est d'environ **52 ms**.
- Le DNS utilise le port **53** (en général en UDP).
- Mon PC utilisera ensuite la première adresse, `172.66.147.243`, pour se connecter (voir `02-tcp-http.md`).

## Ce qu'on retient

Avant toute connexion à un site, le PC fait une requête DNS pour transformer un nom (`example.com`) en adresse IP. Sans cette étape, il ne saurait pas où envoyer ses paquets.
