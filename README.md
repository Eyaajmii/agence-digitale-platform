# 🚀 Lezarts Digital Hub – Plateforme intelligente pour agence digitale

**Lezarts Digital Hub** est une plateforme web interne développée dans le cadre d'un projet de stage. Elle a pour objectif de faciliter la gestion des activités d'une agence digitale en centralisant la génération de contenu marketing par intelligence artificielle, le suivi des performances publicitaires et l'optimisation du référencement sur les moteurs de recherche basés sur l'IA (AEO/GEO).

Le projet vise à automatiser certaines tâches répétitives, améliorer le suivi des campagnes marketing et accompagner les agences dans l'exploitation des nouvelles technologies d'intelligence artificielle.

> **Statut du projet : En cours de développement**
>
> Une première version de la plateforme a été développée et déployée sur Vercel. Cependant, le projet n'est pas encore entièrement finalisé. Certaines intégrations avec les services Google nécessitent des validations supplémentaires, notamment la vérification de l'application OAuth et l'autorisation des accès aux différentes API. Ces procédures dépendent également des exigences de Google concernant la configuration du domaine, la politique de confidentialité et les autorisations demandées.

---

## 📌 1. Objectifs du projet

L'objectif principal est de développer une plateforme permettant à une agence digitale de :

- Centraliser la gestion des clients et des collaborateurs.
- Générer automatiquement des contenus marketing grâce à l'intelligence artificielle.
- Organiser et planifier les publications à travers un calendrier éditorial.
- Suivre les indicateurs de performance des campagnes publicitaires.
- Analyser les performances marketing et identifier les anomalies.
- Optimiser les contenus pour les moteurs de recherche basés sur l'IA.
- Suivre la visibilité des clients dans les réponses générées par les moteurs IA.

## 🧩 2. Modules principaux

### Module 1 – Génération de contenu marketing par IA

Ce module permet de générer des contenus publicitaires adaptés aux besoins et à l'identité de chaque client.

**Fonctionnalités :**
- Gestion des profils clients : secteur d'activité, ton rédactionnel, mots interdits et exemples de contenus.
- Génération de publications marketing à partir d'un sujet et d'un objectif.
- Production de plusieurs variantes de contenu.
- Adaptation des textes aux contraintes des différentes plateformes.
- Gestion des statuts des contenus.
- Calendrier éditorial pour organiser les publications.

### Module 2 – Dashboard KPIs Meta & Google

Ce module a pour objectif de centraliser les indicateurs de performance marketing provenant de différentes plateformes.

**Intégrations prévues :**
- Meta Ads API.
- Google Ads API.
- Google Analytics 4 (GA4).
- Google Search Console.

**Indicateurs suivis :**
- Impressions et clics.
- Dépenses publicitaires.
- CPC et CPM.
- CTR et ROAS.
- Conversions.
- Trafic et performances SEO.

**Fonctionnalités :**
- Visualisation des indicateurs sous forme de graphiques.
- Filtrage par client, plateforme et période.
- Centralisation et mise en cache des données.
- Analyse des performances des campagnes à l'aide de l'IA.
- Identification des anomalies et génération de recommandations.

### Module 3 – Référencement IA (AEO / GEO)

Ce module vise à améliorer la visibilité des sites web dans les réponses produites par les moteurs d'intelligence artificielle.

**Fonctionnalités :**
- Audit du contenu d'un site web.
- Analyse de la structure HTML et des balises.
- Évaluation de la qualité du contenu selon des critères AEO.
- Attribution d'un score d'optimisation sur 100.
- Génération d'articles optimisés pour les moteurs IA.
- Création de FAQ et structuration des informations.
- Monitoring des citations dans les réponses des moteurs IA, notamment Perplexity.

## 🛠️ 3. Technologies utilisées

| Catégorie | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Style | Tailwind CSS |
| Backend | Next.js API Routes |
| Base de données | Supabase, PostgreSQL |
| Authentification | NextAuth.js |
| Intelligence artificielle | Groq API (Llama 3.3 70B) |
| APIs publicitaires | Meta Ads API, Google Ads API |
| Analytics | GA4 Data API, Google Search Console |
| Référencement IA | Perplexity API |
| Visualisation | Recharts |
| Export PDF | Puppeteer |
| Email | Resend |
| Déploiement | Vercel |

## 🏗️ 4. Architecture du projet

L'application repose sur une architecture organisée autour de Next.js et Supabase.

- **Frontend :** interfaces utilisateur développées avec React et Next.js.
- **Backend :** API Routes Next.js pour gérer les traitements et les communications avec les services externes.
- **Base de données :** Supabase pour la gestion des utilisateurs, clients, contenus, calendriers et données analytiques.
- **Authentification :** NextAuth.js pour la gestion des sessions et des rôles.
- **Intelligence artificielle :** intégration de modèles de langage pour la génération et l'analyse des contenus.
- **Services externes :** intégrations OAuth pour accéder aux données publicitaires et analytiques.

## 🔐 5. Authentification et gestion des rôles

La plateforme distingue deux types d'utilisateurs :

**Manager :**
- Gestion des clients.
- Gestion des collaborateurs.
- Consultation et suivi des activités.
- Accès aux différents modules de la plateforme.

**Collaborateur :**
- Consultation des clients qui lui sont affectés.
- Gestion des contenus marketing.
- Utilisation des outils de génération IA.
- Consultation des données et des performances autorisées.

La gestion des accès est assurée par NextAuth.js et les règles de sécurité de Supabase.

## ⚙️ 6. Installation et configuration

### Prérequis

- Node.js (version compatible avec le projet).
- npm.
- Un compte Supabase.
- Une clé API Groq.
- Les identifiants des services externes utilisés.

### Cloner le projet

```bash
git clone <URL_DU_DEPOT_GITHUB>
cd agence-digitale-platform
```

### Installer les dépendances

```bash
npm install
```

### Configurer les variables d'environnement

Créer un fichier `.env.local` à la racine du projet.

Exemple de configuration :

```env
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

GROQ_API_KEY=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

META_APP_ID=
META_APP_SECRET=

RESEND_API_KEY=
EMAIL_FROM=
```

Les variables doivent être renseignées avec les identifiants de vos propres services. Ne jamais publier les clés secrètes dans le dépôt GitHub.

### Lancer le projet

```bash
npm run dev
```

L'application sera accessible à l'adresse :

```text
http://localhost:3000
```

## ☁️ 7. Déploiement

Le frontend de l'application est déployé sur **Vercel**.

Le déploiement permet de rendre la plateforme accessible en ligne pour la démonstration et les tests.

**Environnement de démonstration :**

https://agence-digitale-platforme.vercel.app/

*Remarque : remplacer cette URL par l'adresse actuelle du déploiement si nécessaire.*

## ⚠️ 8. État d'avancement et limitations

Le projet a permis de développer une première version de la plateforme et de mettre en place plusieurs fonctionnalités essentielles.

Toutefois, certaines fonctionnalités restent en cours de finalisation.

### Validation des API Google

L'intégration des services Google représente l'une des principales difficultés rencontrées durant le développement.

L'utilisation des API Google Ads, Google Analytics 4 et Search Console nécessite notamment :

- La configuration du projet dans Google Cloud Console.
- La configuration des identifiants OAuth 2.0.
- La déclaration des URL de la page d'accueil et de la politique de confidentialité.
- La vérification du domaine utilisé en production.
- La validation de l'application OAuth lorsque les autorisations demandées l'exigent.
- La configuration des accès et des autorisations propres à chaque API.

Certaines de ces démarches nécessitent une validation externe par Google et ne peuvent donc pas être finalisées uniquement par le développement de l'application.

### Autres points à finaliser

- Finalisation et tests des intégrations Meta Ads et Google.
- Validation des flux OAuth en environnement de production.
- Vérification de la récupération des données publicitaires et analytiques réelles.
- Tests complets des différents modules.
- Amélioration et finalisation de certaines fonctionnalités.

**Important :** le projet n'est donc pas abandonné, mais reste un projet évolutif dont la finalisation dépend à la fois des développements restants et de certaines validations externes.


## 👩‍💻 10. Contexte de réalisation

Ce projet a été réalisé dans le cadre d'un stage en développement web et intelligence artificielle.

Il représente une mise en pratique de compétences en :

- Développement Full Stack.
- Conception et gestion de bases de données.
- Intégration d'API REST et OAuth 2.0.
- Intelligence artificielle et Prompt Engineering.
- Analyse de données et visualisation.
- Déploiement d'applications web.

---

**Projet : Lezarts Digital Hub**  
**Domaine : Développement Web & Intelligence Artificielle**  
**Statut : En cours de développement**  
**Déploiement : Vercel**
