# 🌐 Webservice — Amaury Lecoq

> Exploration pratique des architectures de services web modernes : **REST**, **SOAP** et **analytics temps réel** via Node.js.

---

## 📁 Structure du projet

```
Amaury-Lecoq/
├── rest/            # API REST avec PostgreSQL + Swagger
├── soap/            # Service SOAP avec WSDL + PostgreSQL
├── REST-MONGODB/    # API REST avec MongoDB + Socket.io
└── REST-ANALYTICS/  # API REST d'analytics avec MongoDB
```

---

## 🚀 Modules

### 🔷 `rest` — API REST + PostgreSQL

API RESTful complète connectée à une base **PostgreSQL**, avec validation des données via **Zod** et documentation **Swagger**.

**Stack :** `Express` · `PostgreSQL` · `Zod` · `Swagger UI`

**Endpoints disponibles :**

| Méthode | Route | Description |
|--------|-------|-------------|
| `GET` | `/products` | Liste tous les produits (filtres: `title`, `about`, `price`) |
| `POST` | `/products` | Crée un produit |
| `GET` | `/products/:id` | Récupère un produit par ID |
| `DELETE` | `/products/:id` | Supprime un produit |
| `GET` | `/users` | Liste tous les utilisateurs |
| `POST` | `/users` | Crée un utilisateur (mot de passe hashé SHA-512) |
| `GET` | `/users/:id` | Récupère un utilisateur par ID |
| `PUT` | `/users/:id` | Met à jour un utilisateur |
| `PATCH` | `/users/:id` | Mise à jour partielle |
| `DELETE` | `/users/:id` | Supprime un utilisateur |
| `GET` | `/paniers` | Liste toutes les commandes |
| `POST` | `/paniers` | Crée une commande (calcul TVA 20%) |
| `GET` | `/paniers/:id` | Récupère une commande |
| `DELETE` | `/paniers/:id` | Supprime une commande |
| `GET` | `/f2p-games` | Jeux gratuits via API FreeToGame |
| `GET` | `/f2p-games/:id` | Détail d'un jeu par ID |

**Lancer le serveur :**
```bash
cd rest
npm install
node server.js
# → http://localhost:8000
# → Swagger: http://localhost:8000/api-docs
```

---

### 🔶 `soap` — Service SOAP + WSDL

Service web **SOAP** exposant des opérations sur des produits, défini via un fichier **WSDL**, connecté à **PostgreSQL**.

**Stack :** `soap` · `PostgreSQL` · `http`

**Opérations disponibles :**

| Opération | Description |
|-----------|-------------|
| `CreateProduct` | Crée un produit en base |
| `GetProducts` | Récupère un produit par ID |

**Lancer le serveur :**
```bash
cd soap
npm install
node server.js
# → http://localhost:8000/products?wsdl
```

**Exemple de requête SOAP :**
```bash
node client.js
```

---

### 🟢 `REST-MONGODB` — API REST + MongoDB + WebSockets

API REST connectée à **MongoDB** avec agrégation (lookup), et communication temps réel via **Socket.io**.

**Stack :** `Express` · `MongoDB` · `Socket.io` · `Zod`

**Endpoints disponibles :**

| Méthode | Route | Description |
|--------|-------|-------------|
| `POST` | `/categories` | Crée une catégorie |
| `POST` | `/products` | Crée un produit avec catégories |
| `GET` | `/products` | Liste les produits avec leurs catégories (lookup) |
| `PUT` | `/products/:productId` | Met à jour un produit |
| `DELETE` | `/products/:productId` | Supprime un produit |

**Lancer le serveur :**
```bash
cd REST-MONGODB
npm install
node server.js
# → http://localhost:8000
```

---

### 📊 `REST-ANALYTICS` — API REST Analytics + MongoDB

Système de **tracking comportemental** : vues, actions et objectifs des visiteurs, avec agrégation MongoDB.

**Stack :** `Express` · `MongoDB` · `Zod`

**Endpoints disponibles :**

| Méthode | Route | Description |
|--------|-------|-------------|
| `POST` | `/views` | Enregistre une vue de page |
| `GET` | `/views` | Liste toutes les vues |
| `PUT` | `/views/:viewId` | Met à jour une vue |
| `DELETE` | `/views/:viewId` | Supprime une vue |
| `POST` | `/actions` | Enregistre une action utilisateur |
| `GET` | `/actions` | Liste toutes les actions |
| `PUT` | `/actions/:actionId` | Met à jour une action |
| `DELETE` | `/actions/:actionId` | Supprime une action |
| `POST` | `/goals` | Enregistre un objectif |
| `GET` | `/goals` | Liste tous les objectifs |
| `PUT` | `/goals/:goalId` | Met à jour un objectif |
| `DELETE` | `/goals/:goalId` | Supprime un objectif |
| `GET` | `/goals/:goalId/details` | Détails d'un objectif avec vues & actions associées |

**Lancer le serveur :**
```bash
cd REST-ANALYTICS
npm install
node server.js
# → http://localhost:8000
```

---

## 🛠️ Prérequis

- **Node.js** v18+
- **PostgreSQL** exposé sur le port `5436` (pour `rest` et `soap`)
- **MongoDB** sur `localhost:27017` (pour `REST-MONGODB` et `REST-ANALYTICS`)

---

## 👤 Auteur

**Amaury Lecoq** — [@lcqamau](https://github.com/lcqamau)
