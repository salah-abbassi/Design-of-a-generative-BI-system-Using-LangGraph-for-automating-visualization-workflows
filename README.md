# 📊 Dashboard Intelligent avec Agent

Bienvenue dans le dépôt du **Dashboard Intelligent avec Agent**, développé dans le cadre de mon Projet de Fin d'Année (PFA). 

Il s'agit d'une application web complète permettant de générer et d'analyser des données via un tableau de bord interactif, propulsé par des agents d'intelligence artificielle.

## 🏗️ Architecture du Projet

Le projet est divisé en deux parties principales orchestrées via Docker :

*   **Frontend (`frontend_bi/`)** : Interface utilisateur développée en **React** et propulsée par **Vite**. 
*   **Backend (`pfa_backend/`)** : API robuste développée avec **Django**. Elle intègre **LangGraph** et **LangChain** pour l'orchestration des agents IA, et utilise **SQLite** pour la persistance des données.

---

## 🚀 Démarrage Rapide (avec Docker)

Le projet a été entièrement conteneurisé. Vous n'avez **pas besoin d'installer Python ou Node.js** sur votre machine. Tout fonctionne grâce à Docker, garantissant que l'application s'exécute exactement de la même manière sur tous les ordinateurs.

### 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé les outils suivants sur votre machine :
*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) ou Docker Engine (Linux).
*   **Git** (pour cloner le projet).

### 🛠️ Étapes d'installation

**1. Cloner le dépôt**
Ouvrez votre terminal et exécutez :
```bash
git clone <URL_DE_VOTRE_REPO>
cd "Dashboard Inteligent Avec Agent"
```

**2. Configurer les variables d'environnement**
Le backend a besoin de certaines clés API (notamment pour l'IA) pour fonctionner. 
Allez dans le dossier `pfa_backend/` et copiez le fichier d'exemple fourni pour créer votre fichier `.env` local :

*Sur Windows (PowerShell) :*
```powershell
Copy-Item pfa_backend\.env.example pfa_backend\.env
```
*Sur Mac/Linux (Terminal) :*
```bash
cp pfa_backend/.env.example pfa_backend/.env
```

> [!IMPORTANT]
> **N'oubliez pas !** Ouvrez le nouveau fichier `pfa_backend/.env` avec votre éditeur de texte et remplacez les valeurs manquantes par vos propres clés API (par exemple, `OPENAI_API_KEY`).

**3. Lancer l'application**
Revenez à la racine du projet (là où se trouve le fichier `docker-compose.yml`) et exécutez la commande magique :
```bash
docker-compose up --build
```
*Le premier lancement prendra quelques minutes, le temps que Docker télécharge les images nécessaires et installe les dépendances.*

---

## 🌐 Accéder à l'application

Une fois que les logs dans le terminal se sont stabilisés (vous verrez des messages indiquant que Vite et Django sont prêts), vous pouvez accéder à l'application depuis votre navigateur web :

*   🖥️ **Interface Utilisateur (Frontend)** : [http://localhost:5173](http://localhost:5173)
*   ⚙️ **API (Backend)** : [http://localhost:8000](http://localhost:8000)

### 💾 Persistance des données
Les bases de données SQLite (`db.sqlite3` et `entreprise_test.db`) sont sauvegardées localement sur votre ordinateur grâce à un "volume" Docker. **Vous ne perdrez aucune donnée** en arrêtant ou redémarrant les conteneurs.

---

## 🛑 Arrêter l'application

Pour stopper les serveurs proprement, retournez dans le terminal où s'exécute Docker et appuyez simultanément sur `Ctrl + C`.

Si vous avez lancé Docker en arrière-plan (mode détaché avec `-d`), utilisez la commande suivante pour tout arrêter :
```bash
docker-compose down
```
