# calmtechnology-site

Application web **Node.js / Express** connectée à **PostgreSQL (Supabase)** et prête pour un déploiement sur **Render**. Elle fournit un tableau de bord dynamique permettant de gérer et d'accéder aux différents outils du site (`calmtechnology.ch`).

## Fonctionnalités

- **Vitrine publique (`/`)** : Page d'accueil (`public/index.html`) présentant CalmTechnology, le répétiteur d'anglais sur ESP32-S3 à la une, les réalisations open source et les tutoriels.
- **Mes outils (`/outils`)** : Tableau de bord personnel (`public/outils.html`) affichant dynamiquement les cartes des outils actifs stockés dans la table PostgreSQL `pages`.
- **Supabase Manager (`/supabase`)** : Interface CRUD pour consulter, ajouter, modifier et supprimer des enregistrements dans les tables PostgreSQL.
- **Gestion des pages (`/pages-admin`)** : Interface d'administration pour ajouter, modifier, réorganiser ou activer/désactiver les cartes affichées sur le dashboard.
- **Horloge & Calendrier (`/clock.html`)** : Horloge analogique et calendrier mensuel.

Au premier démarrage, le serveur crée automatiquement la table `pages` et insère les pages par défaut si elles n'existent pas encore.

## Prérequis

- [Node.js](https://nodejs.org/) (v18+ recommandé)
- Une base de données PostgreSQL (ex. [Supabase](https://supabase.com/))

## Installation et lancement en local

1. **Installer les dépendances :**
   ```bash
   npm install
   ```

2. **Configurer les variables d'environnement :**
   Copiez `.env.example` vers `.env` à la racine du projet et renseignez vos valeurs :
   ```env
   DATABASE_URL=postgresql://utilisateur:motdepasse@host:port/database
   API_TOKEN=votre_token_secret
   ```
   *(Pour générer un token sécurisé : `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)*

3. **Vérifier la connexion à la base de données (optionnel) :**
   ```bash
   node check-db.js
   ```

4. **Démarrer le serveur :**
   ```bash
   npm start
   ```
   Le site est accessible sur **http://localhost:4000** (ou sur le port défini par la variable `PORT`).

## Structure du projet

```text
calmtechnology-site/
├── public/
│   ├── index.html          # Page d'accueil (dashboard)
│   ├── supabase.html       # Interface Supabase Manager
│   ├── pages-admin.html    # Administration des cartes du dashboard
│   └── clock.html          # Horloge analogique & calendrier
├── server.js               # Serveur Express & routes API
├── check-db.js             # Script de diagnostic PostgreSQL / Supabase
├── render.yaml             # Configuration de déploiement Render
├── DEPLOY_TO_RENDER.md     # Guide de déploiement sur Render
├── .env.example            # Exemple de configuration d'environnement
└── package.json
```

## Endpoints API principaux

Les routes protégées attendent un en-tête `Authorization: Bearer <API_TOKEN>` lorsque `API_TOKEN` est défini.

| Méthode | Route | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/health` | État du serveur | Non |
| `GET` | `/api/pages` | Liste des pages actives du dashboard | Non |
| `GET` | `/api/pages/all` | Liste complète des pages | Oui |
| `POST` / `PUT` / `DELETE` | `/api/pages[/:id]` | Création, modification et suppression de pages | Oui |
| `GET` | `/api/pg/tables` | Liste des tables PostgreSQL (`public`) | Oui |
| `GET` | `/api/pg/:table/columns` | Colonnes et clé primaire d'une table | Oui |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/pg/:table[/:id]` | Opérations CRUD sur une table | Oui |

## Déploiement sur Render

Consultez le guide détaillé dans [DEPLOY_TO_RENDER.md](DEPLOY_TO_RENDER.md).

## Dépannage (Windows)

Si le port `4000` est déjà occupé, vérifiez quel processus l'utilise :

```powershell
netstat -ano | findstr ":4000"
```

## Licence

Voir le fichier [LICENSE](LICENSE).
