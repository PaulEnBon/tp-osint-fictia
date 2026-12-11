# Réponses du TP – Reconnaissance passive de Fictia SAS

Les numéros `[n]` renvoient aux lignes de `modeles/journal.csv`. Les expositions `E*` sont dans `modeles/expositions.csv`.

## 2. Identifier la cible

| | fictia.example [3] | fictia-group.example [4] |
|---|---|---|
| Titulaire | Fictia SAS (nom du contact masqué) | Fictia Group SRL |
| Pays | FR (Courbevoie 92400) | BE (Liège 4000) |
| Création | 2019-03-12 (expire 2027-03-12) | 2021-06-01 |
| Registraire | Registraire Fictif SARL | non indiqué |
| Serveurs DNS | ns1 / ns2.hebergeurx.example | dns1.autrehebergeur.example |
| Verdict | **Cible** | **Hors périmètre** |

Justification : les mentions légales [5] indiquent : « Fictia SAS n'a aucun lien avec Fictia Group (Belgique) ». Elles nomment aussi l'hébergeur HébergeurX, ce qui concorde avec les serveurs DNS `hebergeurx`.

## 3. Cartographie des sous-domaines (11 noms)

| Nom | DNS passif [9] | Vu 1re fois | Vu dernière fois | Dans CT [7][8] |
|---|---|---|---|---|
| fictia.example | A 203.0.113.10 (+ MX mail) | 2023-04-02 | 2026-12-09 | oui |
| www.fictia.example | A 203.0.113.10 | 2023-04-02 | 2026-12-09 | oui |
| mail.fictia.example | A 203.0.113.15 | 2023-04-02 | 2026-12-09 | oui |
| vpn.fictia.example | A 203.0.113.20 | 2024-11-12 | 2026-12-09 | oui |
| nexusops.fictia.example | A 203.0.113.30 | 2025-09-01 | 2026-12-09 | oui |
| api.fictia.example | A 203.0.113.31 | 2025-09-01 | 2026-12-09 | oui |
| staging-nexusops.fictia.example | A 203.0.113.24 | 2026-11-03 | 2026-12-09 | oui |
| grafana.fictia.example | A 203.0.113.40 | 2024-08-20 | 2026-12-09 | oui |
| jenkins-old.fictia.example | A 198.51.100.77 | 2024-02-09 | **2025-03-14** | oui (cert 2024) |
| shop.fictia.example | **CNAME** fictia-shop.paas-hebergeurx.example | 2024-05-30 | 2026-12-09 | oui (cert 2024) |
| intranet.fictia.example | A **10.30.0.12** | 2025-02-11 | 2026-12-09 | **non** |

Points relevés :
- Adresse privée : `intranet` pointe vers 10.30.0.12 (RFC 1918).
- Autre plateforme : `shop` est un CNAME vers un PaaS.
- N'est plus vu depuis longtemps : `jenkins-old` (dernière observation le 2025-03-14).
- Présent dans le DNS, absent des certificats : `intranet`.

Exclus du décompte : `*.fictia.example` (certificat générique, expiré le 2026-01-05), `fictia-group.example` et `www.fictia-group.example`.

## 4. Services et technologies

| IP:port | Nom | Produit / version (bannière [11]) | 2e source |
|---|---|---|---|
| 203.0.113.10:443 | www | nginx 1.24.0, WordPress 6.2.2 (generator [14]) | – |
| 203.0.113.15:25 | mail | Postfix smtpd | MX [9] |
| 203.0.113.20:443 | vpn | Fortinet SSL VPN, **FortiOS 7.0.12** (version donnée par la publication de T. Lefort [13]) | produit : offre [12] |
| 203.0.113.30:443 | nexusops | nginx 1.24.0 « NexusOps – Connexion » | site [14] |
| 203.0.113.31:443 | api | uvicorn, Swagger UI /docs | site [14], FastAPI [12] |
| 203.0.113.24:8080 | staging-nexusops | **Jenkins 2.346.3** | produit : offre [12], tableau blanc [22] |
| 203.0.113.24:5432 | staging-nexusops | **PostgreSQL 13** | **version confirmée** par l'offre [12] |
| 203.0.113.40:3000 | grafana | **Grafana 8.3.0** | produit : offre [12] |

Bilan du recoupement des versions : PostgreSQL 13 est confirmé par deux sources (bannière et offre). Les versions de Jenkins et de Grafana n'ont qu'une source, la bannière. Celle de FortiOS n'a qu'une source, la publication sur un réseau social : la bannière confirme le produit, pas la version.

- **IP réattribuée : 198.51.100.77.** Le DNS passif ne l'associe plus à `jenkins-old` depuis le 2025-03-14 [9]. La bannière du 2026-12-08 la montre chez « AutreFournisseur (client sans lien avec Fictia) », avec le site « Boulangerie du Coin » [11]. Elle est écartée et sort du périmètre.
- **Cible du CNAME shop** (198.51.100.200) : la page répond « 404 - Aucune application n'est déployée à cette adresse » [11]. Le nom pointe donc vers une ressource libre chez le PaaS : c'est un risque de prise de contrôle de sous-domaine (E5).

## 5. Personnes, e-mails, messagerie

- **Format d'adresse : `prenom.nom@fictia.example`**. Trois sources le confirment : `julie.petit@fictia.example` sur equipe.html [15], `hugo.martin@fictia.example` comme auteur des commits [23], et « comptes au format prenom.nom » dans l'offre d'alternance [12]. Le login interne semble suivre un autre format, initiale + nom (`mdurand`, métadonnées du PDF [19]).
- Adresses fonctionnelles : contact@ [14], recrutement@ [16], dmarc@ [17].
- **Rôles exposés** (rôle professionnel uniquement) : DSI (S. Benali), administrateur systèmes et réseaux (T. Lefort), développeur NexusOps (H. Martin), chargée de communication (M. Durand), RH (J. Petit) [15][13].
- **SPF `~all`** : un message envoyé par un serveur non autorisé est seulement marqué « échec souple ». Il n'est pas rejeté et arrive souvent en boîte de réception.
- **DMARC `p=none`** : Fictia demande aux destinataires de ne rien faire des messages qui échouent aux contrôles. Un faux e-mail « @fictia.example » a donc de bonnes chances d'être distribué [17] (E7).
- Le TXT `MS=` et l'include `outlook` indiquent que Fictia utilise Microsoft 365.

## 6. Métadonnées et images

- **PDF** [19] : identifiant **`mdurand`**, logiciel **Microsoft Word 2016**, serveur de fichiers **`\\FS-PARIS01`** (partage Marketing\Plaquettes). Document créé le 2026-09-14.
- **Photo** [21] : appareil Fictiphone FP-12 Pro (FP-OS 14.2), auteur « T. Lefort », date 2026-11-18 17:42:05, position **48,89180 N, 2,23860 E**. La date correspond à la publication du 18/11 [13]. Placé sur une carte [29] : le point tombe sur le **parvis de La Défense**, entre la Grande Arche et le CNIT (adresse renvoyée : Le Parvis, 92800 Puteaux). C'est à la limite de Courbevoie, donc cohérent avec le siège « Tour Fictia, 92400 Courbevoie » des mentions légales [5]. La photo révèle ainsi l'emplacement de la salle technique.
- **Tableau blanc** [22] : Migration 12/2026 ; VLAN 10 serveurs ; VLAN 30 admin ; Wi-Fi invités « Fictia-Guest » ; Jenkins vers GitLab CI (janvier) ; sauvegardes Veeam.

## 7. Dépôt de code public

- Le commit `c72aa18` (2026-11-03 09:12, « Ajout configuration recette ») ajoute `.env`. Huit minutes plus tard, le commit `c866e00` (« Oups, retrait du .env ») le supprime et l'ajoute à `.gitignore` [23]. Le fichier reste lisible dans l'historique.
- Contenu (types seulement) [24] : `DB_HOST` (non secret : staging-nexusops.fictia.example), `DB_USER` (identifiant de base de données), **`DB_PASSWORD` (mot de passe de base de données)** et **`WEBHOOK_URL` (URL de webhook contenant un jeton, hôte chat.fictia.example)**. Procédure du cadre appliquée : aucune valeur recopiée, enseignant prévenu.
- **Lien avec l'étape 4.** Les identifiants visent `staging-nexusops`, c'est-à-dire 203.0.113.24. Sur cette même IP, la base de bannières montre **PostgreSQL 13 ouvert sur Internet (port 5432)** et Jenkins 2.346.3 [11]. Le `.env` a été poussé le jour même de la mise en ligne de la recette : le certificat, la première observation DNS et le commit datent tous du 2026-11-03.
- **Pourquoi c'est plus grave ensemble.** Un mot de passe fuité derrière un service fermé est un risque limité. Un port PostgreSQL ouvert mais protégé par un mot de passe inconnu est aussi un risque limité. Réunis, les deux donnent à n'importe qui un accès direct à la base de recette, sans exploit et sans bruit. Comme l'environnement est « accessible à l'équipe à distance » [12], le même mot de passe pourrait aussi servir ailleurs. C'est une hypothèse, non vérifiée, et elle ne doit pas être testée.

## Bonus – Cartographie (Mermaid)

```mermaid
graph LR
  D[fictia.example<br/>Fictia SAS · NS hebergeurx]:::dom
  D --> W[www / apex<br/>203.0.113.10<br/>nginx 1.24 · WordPress 6.2.2]
  D --> M[mail<br/>203.0.113.15<br/>Postfix :25 · M365 SPF ~all DMARC none]
  D --> V[vpn<br/>203.0.113.20<br/>Fortinet SSL VPN · FortiOS 7.0.12]:::high
  D --> N[nexusops<br/>203.0.113.30<br/>nginx · portail client]
  D --> A[api<br/>203.0.113.31<br/>uvicorn · Swagger /docs]
  D --> S[staging-nexusops<br/>203.0.113.24<br/>Jenkins 2.346.3 :8080<br/>PostgreSQL 13 :5432]:::crit
  D --> G[grafana<br/>203.0.113.40<br/>Grafana 8.3.0 :3000]:::high
  D --> SH[shop · CNAME<br/>fictia-shop.paas-hebergeurx.example<br/>404 = takeover]:::high
  D --> I[intranet<br/>10.30.0.12 privé]
  D -.-> J[jenkins-old<br/>198.51.100.77 réattribuée]:::out
  D -.-> C[chat ? piste .env]
  R[(github fictia-nexusops-scripts<br/>.env c72aa18 : mdp BDD + webhook)]:::crit --> S
  R --> C
  P1[S. Benali · DSI] --- D
  P2[T. Lefort · admin sys/réseaux<br/>photo EXIF + tableau blanc] --> V
  P3[H. Martin · dev NexusOps] --> R
  P4[M. Durand · com<br/>PDF : mdurand, FS-PARIS01] --- D
  P5[J. Petit · RH] --- D
  X[fictia-group.example<br/>Fictia Group SRL BE]:::out
  classDef crit fill:#f8d7da,stroke:#b00
  classDef high fill:#fff3cd,stroke:#c80
  classDef out fill:#eee,stroke:#999,stroke-dasharray:4
  classDef dom fill:#d1ecf1,stroke:#0b5d6b
```

## Bonus – Requêtes de moteur (à ne pas lancer aujourd'hui)

1. `site:fictia.example filetype:pdf OR filetype:docx OR filetype:xlsx` : documents publiés, et donc leurs métadonnées.
2. `site:fictia.example inurl:admin OR inurl:backup OR inurl:old` : chemins d'administration indexés.
3. `site:*.fictia.example -site:www.fictia.example` : sous-domaines indexés par le moteur.
4. `"fictia.example" site:github.com OR site:gitlab.com OR site:pastebin.com` : code et collages qui mentionnent le domaine.
5. `site:fictia.example intitle:"index of"` : listes de répertoires ouvertes.

## Bonus – Votre propre empreinte

Cette partie est personnelle : elle est à rédiger par chaque étudiant.
