# BudgetShare – Projet d'examen

> Application web (PWA) de gestion de budget personnel et partagé.
> Projet réalisé dans le cadre de l'examen de développement web.
>
> **Pour lancer l'application et avoir les comptes de test : voir la
> [section 7](#7-installation-et-lancement).**

---

## 1. Présentation du projet

### Le contexte

Pour l'examen, il fallait réaliser une application web complète avec une
base de données, une authentification et une partie « métier ».
J'ai choisi de faire une application de **gestion de budget**, parce que
c'est un problème concret : savoir combien on a dépensé dans le mois, dans
quelle catégorie, et combien il reste.

J'ai ajouté une partie **partagée** (les groupes) parce que c'est un cas
très courant entre colocataires ou entre amis en voyage : qui a payé quoi,
et qui doit combien à qui.

### L'objectif

- Enregistrer ses dépenses rapidement (même depuis le téléphone).
- Les classer par **catégories** et **tags**.
- Fixer un **budget mensuel** et voir en direct ce qu'il reste.
- Visualiser ses dépenses avec des **graphiques**.
- Partager des dépenses dans un **groupe**.
- Pouvoir **installer** l'application et la consulter **hors ligne**.

La règle principale de l'application est simple :

```
budget restant = budget du mois - total des dépenses du mois
```

---

## 2. Fonctionnalités

### Fonctionnalités de base

| Fonctionnalité | Page |
|---|---|
| Inscription, connexion, déconnexion | `login.html` |
| Ajouter / modifier / supprimer une dépense | `expenses.html` |
| Catégories personnalisées (nom + couleur) | `expenses.html`, `budgets.html` |
| Tags multiples sur une dépense | `expenses.html` |
| Filtres par date, catégorie et tag | `expenses.html` |
| Budget mensuel et montant restant | `dashboard.html` |
| Statistiques et graphiques (camembert + courbe) | `stats.html` |

### Fonctionnalités en plus

- **Budget par catégorie** avec barres de progression.
- **Alertes** à 80 % du budget et en cas de dépassement (+ notifications du
  navigateur si l'utilisateur les autorise).
- **Ajout rapide** depuis le tableau de bord.
- **Export CSV** de la liste des dépenses filtrées (ouvrable dans Excel).
- **Groupes** : on ajoute des membres par e-mail, on partage une dépense en
  **parts égales** ou **personnalisées**, et l'application calcule les soldes
  (qui doit combien).
- **PWA** : installable sur l'écran d'accueil, avec une bannière
  « Installer BudgetShare » (sur iPhone, une explication s'affiche à la place
  car Safari ne propose pas le bouton d'installation automatique).
- **Mode hors ligne** grâce au service worker et à la persistance de Firestore.
- Interface **responsive** (barre latérale sur ordinateur, bandeau sur mobile).

---

## 3. Technologies utilisées

| Outil | Pourquoi je l'ai choisi |
|---|---|
| **HTML / CSS / JavaScript (ES6+)** | Pas de framework : je voulais bien maîtriser les bases (DOM, événements, `async/await`). |
| **Firebase Authentication** | Gère les comptes et les mots de passe de façon sécurisée, sans écrire de serveur. |
| **Cloud Firestore** | Base de données NoSQL en temps réel, accessible directement depuis le navigateur. |
| **Chart.js** | Bibliothèque simple pour faire des graphiques. |
| **Lucide** et **Geist** | Icônes et police, pour avoir une interface propre. |
| **Manifest + Service Worker** | Pour transformer le site en PWA installable et hors ligne. |

Il n'y a **pas de back-end à développer** : le front-end parle directement à
Firebase. La sécurité est gérée par les **règles Firestore**
(`firestore.rules`), qui sont vérifiées côté serveur par Firebase.

---

## 4. Organisation du code

```
├─ index.html          → redirige vers login ou dashboard selon la connexion
├─ login.html          → connexion / inscription
├─ dashboard.html      → tableau de bord (résumé du mois, dernières dépenses)
├─ expenses.html       → liste des dépenses, ajout, modification, filtres
├─ budgets.html        → budget du mois, budgets par catégorie, alertes
├─ groups.html         → groupes et dépenses partagées
├─ stats.html          → statistiques et graphiques
├─ seed-demo.html      → page pour insérer des données de démonstration
│
├─ css/
│   ├─ reset.css       → remise à zéro des styles du navigateur
│   ├─ styles.css      → styles communs (barre latérale, formulaires, boutons)
│   ├─ dashboard.css   → styles propres au tableau de bord
│   └─ responsive.css  → adaptations mobile / tablette
│
├─ js/
│   ├─ config.js       → connexion à Firebase
│   ├─ auth.js         → inscription, connexion, messages d'erreur en français
│   ├─ utils.js        → fonctions utiles partout (formatage, déconnexion…)
│   ├─ expenses.js     → CRUD des dépenses
│   ├─ categories.js   → CRUD des catégories
│   ├─ tags.js         → gestion des tags
│   ├─ filters.js      → lecture et application des filtres
│   ├─ budget.js       → budget mensuel et budgets par catégorie (données)
│   ├─ budgets.js      → affichage de la page Budgets
│   ├─ alerts.js       → calcul des alertes + notifications
│   ├─ dashboard.js    → logique du tableau de bord
│   ├─ stats.js        → calculs des statistiques
│   ├─ charts.js       → création des graphiques Chart.js
│   ├─ groups.js       → groupes, parts, soldes
│   ├─ export.js       → export CSV
│   └─ install.js      → bannière d'installation de la PWA
│
├─ icons/              → icônes de l'application (192 et 512 px)
├─ img/                → image de fond du tableau de bord
├─ manifest.json       → description de la PWA (nom, icônes, couleurs)
├─ service-worker.js   → mise en cache pour le mode hors ligne
└─ firestore.rules     → règles de sécurité de la base de données
```

J'ai séparé les fichiers JS par **thème** (un fichier = une partie de
l'application) pour que le code soit plus facile à relire et à corriger.

---

## 5. Base de données (Firestore)

Firestore est une base **NoSQL** : on n'a pas de tables avec des jointures,
mais des **collections** de **documents**.

| Collection | Contenu |
|---|---|
| `users` | Profil de l'utilisateur (nom complet) |
| `categories` | Catégories (nom, couleur, propriétaire) |
| `expenses` | Dépenses (montant, date, description, `categoryId`, `tags[]`) |
| `budgets` | Budget mensuel – id du document : `uid_année_mois` |
| `category_budgets` | Limite par catégorie – id : `uid_idCatégorie` |
| `groups` | Groupes (nom, propriétaire, `memberIds`, membres) |
| `groups/{id}/expenses` | Dépenses partagées (payeur, part de chaque membre) |
| `userLookup` | Correspondance e-mail → compte, pour ajouter un membre |

**Choix que j'ai faits :**

- Les **tags** sont stockés directement dans la dépense sous forme de tableau.
  En NoSQL c'est plus simple qu'une table de liaison comme en SQL.
- L'id d'un budget est construit avec `uid_année_mois`, comme ça il y a
  forcément **un seul budget par mois** et par utilisateur.
- Les dépenses d'un groupe sont dans une **sous-collection** du groupe.

### Sécurité

Les clés Firebase dans `js/config.js` sont **publiques** (c'est normal pour
une application web, elles servent juste à identifier le projet).
Ce qui protège les données, ce sont les **règles** dans `firestore.rules` :

- un utilisateur ne peut lire et modifier **que ses propres** dépenses,
  catégories et budgets ;
- seuls les **membres d'un groupe** peuvent voir ses dépenses partagées.

---

## 6. Difficultés rencontrées

- **Tableau de bord bloqué au début du mois** : quand le budget du mois
  n'existait pas encore, la lecture du document était refusée par les règles
  Firestore et toute la page plantait. J'ai corrigé en cherchant le budget
  parmi les budgets de l'utilisateur au lieu de lire directement le document.
- **Installation sur iPhone** : l'événement `beforeinstallprompt` n'existe
  pas sur Safari. J'ai donc affiché un message d'explication
  (Partager → Sur l'écran d'accueil) à la place du bouton.
- **Mise à jour du cache** : après une modification, l'ancienne version
  restait affichée. Il faut changer le numéro de version du cache dans
  `service-worker.js` pour forcer la mise à jour.
- **Affichage mobile** : il y avait un débordement horizontal sur petit
  écran, que j'ai dû corriger.
- **Suppression d'une catégorie** : il fallait décider quoi faire des
  dépenses liées. Elles passent en « Sans catégorie » et la limite de
  budget associée est supprimée.

---

## 7. Installation et lancement

L'application est **déjà reliée à mon projet Firebase** (`js/config.js`) :
il n'y a rien à configurer, pas de fichier `.env` et pas de dépendances à
installer. Le projet n'a qu'une seule partie (front-end statique + Firebase
comme back-end), donc un seul dossier.

### Prérequis

- Git
- Un navigateur récent (Chrome, Edge, Firefox ou Safari)
- Python 3 **ou** Node.js (seulement pour lancer un petit serveur local)

### Étape 1 – Récupérer le projet

```bash
git clone https://github.com/Alpha-tech-CG/esame.git
cd esame
```

### Étape 2 – Lancer en local

Une PWA doit être servie en HTTP (ouvrir `index.html` en double-cliquant
ne marche pas pour le service worker) :

```bash
python -m http.server 5500
# ou
npx serve -l 5500 .
```

Puis ouvrir **http://localhost:5500**.

### Étape 3 – Se connecter avec un compte de test

| Compte | E-mail | Mot de passe |
|---|---|---|
| Principal (Démo Exam) | `demo@budgetshare.test` | `Test1234!` |
| Colocataire (Coloc Test) | `coloc@budgetshare.test` | `Test1234!` |

**Compte principal :** budget de 1 200 € pour novembre et décembre 2026,
catégories Alimentation (limite de 50 €/mois), Transport, Loisirs et
Logement, et plusieurs dépenses de démonstration.

**Groupe « Coloc »** (créé par Démo Exam, avec Coloc Test comme membre),
pour tester les dépenses partagées :

- « Courses de la semaine » : 60 € payés par Démo, en **parts égales** (30 / 30)
- « Pizza » : 30 € payés par Coloc, en **parts personnalisées** (Démo 20 € / Coloc 10 €)
- Résultat affiché : **Coloc Test doit 10 € à Démo Exam**

> ⚠️ Le tableau de bord n'affiche que le **mois en cours**. Si on l'ouvre
> un autre mois, il paraît vide : il suffit d'ouvrir `seed-demo.html`
> (en étant connecté) pour ajouter des dépenses du mois. Les catégories
> existantes sont réutilisées, il n'y a pas de doublons.

On peut aussi créer son propre compte depuis la page de connexion
(mot de passe de 6 caractères minimum).

### Étape 4 – Données de démonstration (optionnel)

Pour remplir un nouveau compte avec des exemples :

1. Se connecter.
2. Ouvrir **http://localhost:5500/seed-demo.html** et cliquer sur
   **Insérer les données de démonstration**.

### Utiliser son propre projet Firebase (optionnel)

1. Créer un projet sur [console.firebase.google.com](https://console.firebase.google.com).
2. **Authentication** → *Sign-in method* → activer **E-mail / Mot de passe**.
3. **Firestore Database** → créer la base (emplacement Europe, mode production).
4. Onglet **Règles** → coller le contenu de `firestore.rules` → **Publier**.
5. **Paramètres du projet** → *Vos applications* → icône Web `</>` →
   copier l'objet `firebaseConfig` dans `js/config.js`.

### Déploiement

Le projet est entièrement statique, il peut être mis en ligne sur
**Firebase Hosting**, **GitHub Pages**, **Netlify** ou **Vercel**.
Il faut ensuite ajouter le domaine du site dans Firebase :
*Authentication → Settings → Authorized domains*.

---

## 8. Améliorations possibles

- Dépenses **récurrentes** (loyer, abonnements) ajoutées automatiquement.
- **Comparaison** entre deux mois dans les statistiques.
- **Remboursements** dans les groupes (marquer une dette comme réglée).
- Mode **sombre**.
- **Tests automatisés** sur les fonctions de calcul (budget, parts, soldes).

---

## 9. Ce que j'ai appris

- Utiliser une base **NoSQL** et réfléchir à la structure des données
  différemment d'une base SQL.
- Sécuriser une application **sans back-end** grâce aux règles Firestore.
- Le fonctionnement d'une **PWA** (manifest, service worker, cache).
- Organiser un projet JavaScript en plusieurs fichiers.
- Rendre une interface **responsive** et utilisable sur téléphone.
