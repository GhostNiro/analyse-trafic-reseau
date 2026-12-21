# Expérience 4 : le DNS en détail avec `nslookup`

## Objectif

Regarder de plus près une résolution DNS : les différents types de requêtes (`A`, `AAAA`, `PTR`), la structure d'une réponse et son transport en UDP.

## Contexte

- Cache DNS vidé avant la capture : `ipconfig /flushdns`
- Commande exécutée : `nslookup example.com`
- Mon PC : `10.110.49.184`
- Serveur DNS : `10.110.49.19`
- Filtre Wireshark : `dns`
- Capture brute conservée hors du dépôt (`04-nslookup.pcapng`)

![Requêtes DNS de nslookup](../captures/08-nslookup.png)

## Paquets clés

Une seule commande déclenche **trois** échanges question/réponse :

| Question (n°) | Type | Réponse (n°) | Contenu de la réponse | Latence |
|---------------|------|--------------|-----------------------|---------|
| 3 | `PTR 19.49.110.10.in-addr.arpa` | 4 | `No such name` | ~45 ms |
| 5 | `A example.com` | 6 | `104.20.23.154` et `172.66.147.243` | ~32 ms |
| 7 | `AAAA example.com` | 8 | `2606:4700:10::6814:179a` et `2606:4700:10::ac42:93f3` | ~47 ms |

Chaque réponse reprend l'identifiant de sa question (`0x0001`, `0x0002`, `0x0003`).

## Explication

### 1. Les types de requêtes

- **A** : « quelle est l'adresse **IPv4** de ce nom ? »
- **AAAA** : la même chose en **IPv6** (adresses plus longues, quatre fois plus de bits, d'où « quad A »).
- **PTR** : la recherche **inverse**, « quel nom correspond à cette adresse ? ».

### 2. La recherche inversée en premier (paquets 3 et 4)

Avant ma vraie question, `nslookup` cherche le **nom du serveur DNS lui-même** pour l'afficher dans son résultat. Il demande donc le nom de `10.110.49.19`, écrit à l'envers : `19.49.110.10.in-addr.arpa`. Réponse `No such name` : cette adresse n'a pas de nom enregistré. C'est pourquoi `nslookup` affiche `Server: UnKnown`. Ce n'est pas une erreur.

### 3. Les adresses IPv6 et IPv4 correspondent

Les deux adresses IPv6 contiennent les adresses IPv4 : `6814:179a` en hexadécimal vaut `104.20.23.154`, et `ac42:93f3` vaut `172.66.147.243`. Ce sont les mêmes serveurs (Cloudflare), joignables en IPv4 et en IPv6.

### 4. L'ordre des adresses change

Ici `104.20.23.154` arrive en premier, alors que dans l'expérience 1 c'était `172.66.147.243`. Le serveur DNS fait tourner l'ordre pour répartir la charge entre ses serveurs. Un client utilise en général la première adresse.

### 5. Le détail d'une réponse

![Détail de la réponse DNS](../captures/09-dns-detail.png)

**Transport (UDP)** :

| Champ | Valeur | Signification |
|-------|--------|---------------|
| Source Port | 53 | Port du service DNS |
| Destination Port | 65214 | Port choisi au hasard par mon PC |
| Length | 69 | 8 octets d'en-tête UDP + 61 octets de données |

Le DNS utilise **UDP** : pas de handshake, une simple question et une simple réponse.

**Message DNS** :

| Champ | Valeur | Signification |
|-------|--------|---------------|
| Transaction ID | `0x0002` | Le même que celui de la question (n° 5) |
| Flags | `0x8180` | Réponse standard, sans erreur |
| Questions | 1 | Une seule question posée |
| Answer RRs | 2 | Deux réponses (les deux IPv4) |
| Authority / Additional RRs | 0 / 0 | Aucune information supplémentaire |
| Time | ~32 ms | Délai entre la question et la réponse |

## Ce qu'on retient

- Une seule commande `nslookup` déclenche **plusieurs requêtes** DNS de types différents.
- Une réponse DNS peut contenir **plusieurs adresses**, dans un ordre qui peut changer.
- Le DNS est un échange très court et léger : **UDP, port 53**, entre 30 et 50 ms ici.
- L'identifiant de transaction permet d'associer chaque réponse à sa question.
