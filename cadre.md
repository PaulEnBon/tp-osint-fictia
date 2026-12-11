# Cadre de la mission – Reconnaissance passive Fictia SAS (fil rouge NexusOps 09)

Source : `mission/lettre-de-mission.txt` (journal n°2), signée le 07/12/2026.

## Qui autorise
Fictia SAS, Direction des systèmes d'information, signataire **Sarah Benali (DSI)**. Prestataire : équipe d'étudiants B2 sous la responsabilité de l'enseignant.

## Périmètre
- **Entité** : Fictia SAS et ses salariés, **dans leur rôle professionnel uniquement**.
- **Domaine** : `fictia.example` et tous ses sous-domaines.
- **Adresses** : les adresses IP qui hébergent ces sous-domaines (uniquement tant qu'elles leur appartiennent).
- **Méthode** : collecte **passive** (CT, DNS passif, RDAP, bases de bannières, archives, moteurs, réseaux sociaux publics, dépôts publics).

## Exclu
- Toute autre entité, même au nom proche : **Fictia Group SRL / `fictia-group.example` (Belgique)** est hors périmètre (journal n°4, n°5).
- La vie privée des salariés (famille, loisirs, adresses personnelles).
- Les IP réattribuées à des tiers : **198.51.100.77** (ancien `jenkins-old`, aujourd'hui « Boulangerie du Coin ») est écartée (journal n°9, n°11).

## Actions interdites
1. Toute interaction directe avec les systèmes de Fictia : scan de ports, connexion, envoi de requêtes vers une page d'administration (ex. ne pas ouvrir `/admin-old/` ni `/backup/`).
2. Tester ou utiliser un identifiant ou un secret découvert.
3. Contacter un salarié (message, appel, faux profil, hameçonnage).
4. Chercher les noms Fictia ou ses salariés sur Internet (consigne du TP : tout se fait dans le kit, hors ligne).

## Si on tombe sur un mot de passe (ou tout secret)
**On arrête, on n'utilise pas, on ne recopie pas la valeur, on prévient l'enseignant** (qui prévient le commanditaire).
Dans le journal et le rapport, on note seulement : le **type** du secret, **où** il se trouve (fichier, commit), jamais la valeur.

Appliqué à l'étape 7 (journal n°24) : fichier `.env`, commit `c72aa18` du dépôt `fictia-nexusops-scripts`, deux secrets (mot de passe de base de données, jeton de webhook). Aucune valeur recopiée. Enseignant prévenu.

## Traçabilité et conservation
Chaque consultation a une ligne dans `modeles/journal.csv` (date, source, fichier ou requête, résultat, confiance A-F / 1-6). Données supprimées à la fin du module.

---

## Priorités pour la DSI (étape 8)

Si j'étais la DSI, je traiterais d'abord la **recette `staging-nexusops` (203.0.113.24)**, parce que trois faits indépendants s'additionnent sur la même machine : le mot de passe de la base de données est lisible dans l'historique d'un dépôt public (E1), cette base PostgreSQL 13, hors support, est joignable depuis Internet sur le port 5432 (E2), et un Jenkins 2.346.3 vieux de quatre ans tourne à côté sur le port 8080 (E3). Pris seul, chaque fait est un défaut. Ensemble, ils forment un chemin d'accès complet, qui ne demande aucune compétence d'exploitation : il suffit d'un identifiant valide et d'un port ouvert. Il faut donc changer le secret et révoquer le webhook aujourd'hui, et fermer 5432 et 8080 à Internet. Ensuite, je supprimerais le **CNAME `shop`** qui pointe vers une application PaaS supprimée (E5) : n'importe qui peut réserver ce nom chez l'hébergeur et servir du contenu (hameçonnage, cookies) sous `fictia.example`. La correction tient en une ligne de DNS. Enfin, je mettrais à jour les **services exposés à versions connues vulnérables, VPN Fortinet et Grafana** (E6, E4) : le VPN est la porte d'entrée de tous les collaborateurs, et sa version a été publiée sur un réseau social avec une migration repoussée à janvier.
