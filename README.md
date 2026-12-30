# Broker financier : client-serveur TCP en C

Simulation d’un broker : plusieurs clients se connectent à un serveur, consultent un catalogue d’actions, achètent et vendent.

Projet de L3 MIASHS, programmation systèmes et réseaux, 2025-2026.

## Fonctionnalités

- Serveur multi-clients (un processus par client avec `fork()`)
- Consultation du catalogue et du détail d’un produit
- Ordres d’achat et de vente, avec contrôle du stock et des fonds du broker
- Portefeuille local côté client (budget initial : 10 000 USD)
- Journal horodaté dans `broker.log`

## Prérequis

Linux, macOS ou Windows avec WSL (le code utilise des API POSIX), et `gcc`.

Sous Ubuntu / WSL :

```bash
sudo apt update && sudo apt install build-essential git
```

## Installation et compilation

```bash
git clone https://github.com/yaozanzineametowossi-lab/projet_broker.git
cd projet_broker
gcc -Wall -Wextra broker.c -o broker
gcc -Wall -Wextra client.c -o client
```

## Utilisation

Terminal 1, le serveur (port 8080, arrêt avec `Ctrl+C`) :

```bash
./broker
```

Terminal 2 et suivants, les clients :

```bash
./client                # serveur local (127.0.0.1)
./client 192.168.1.20   # serveur distant
```

## Commandes

Les commandes s’écrivent en majuscules.

| Commande | Effet |
|---|---|
| `CATALOGUE` | Liste les produits, prix et stocks |
| `INFO <nom>` | Détaille un produit |
| `ACHAT <nom> <qte>` | Achète des actions |
| `VENTE <nom> <qte>` | Vend des actions |
| `PORTEFEUILLE` | Affiche le portefeuille (commande locale) |
| `AIDE` | Affiche l’aide du serveur |
| `QUITTER` | Se déconnecte |

Produits : `APPLE`, `GOOGLE`, `AMAZON`, `TESLA`, `MICROSOFT` (prix fixes).

## Exemple

```text
> ACHAT APPLE 5
Achat confirme : 5 x APPLE a 182.50 USD/action
Montant total  : 912.50 USD
Stock restant  : 95 actions
Portefeuille mis a jour. Fonds restants : 9087.50 USD
```

## Architecture

| Fichier | Rôle |
|---|---|
| `broker.c` | Serveur : catalogue, traitement des ordres, journal |
| `client.c` | Client : saisie des commandes, portefeuille |

## Limites connues

- Chaque processus fils travaille sur sa propre copie du catalogue : les stocks ne sont pas partagés entre clients.
- Le budget du client n’est pas vérifié avant un achat (le solde peut devenir négatif).
- La possession des actions n’est vérifiée que par le client, pas par le serveur.
- Utilisez les noms de produits en majuscules : le portefeuille local distingue la casse.
- Le protocole suppose qu’un `recv()` correspond à un message complet.
- Le portefeuille est perdu à la déconnexion.

## Pistes d’amélioration

- Mémoire partagée et sémaphore (ou threads et mutex) pour un catalogue commun
- Portefeuilles et soldes gérés par le serveur
- Messages délimités par `\n`
- Montants en centimes (entiers) plutôt qu’en `float`
- `Makefile` et tests automatisés

## Auteurs

Yao, Izidine Nebie et Michel.
