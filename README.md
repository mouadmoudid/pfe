<div align="center">

<img src="docs/images/logo-emsi.png" alt="Logo de l'EMSI" width="300">

# SMS ONCF

**Digitalisation du Système de Management de la Sécurité ferroviaire**

Application mobile et web réalisée pour la Direction Régionale Infrastructure Centre (DRIC) de l'ONCF<br>
Projet de Fin d'Études, EMSI Rabat, 2025-2026

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.3-6DB33F?logo=springboot&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.83-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo_SDK-55-000020?logo=expo&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)

<img src="docs/images/tableau-de-bord.png" alt="Tableau de bord de l'application avec les dossiers SMS" width="850">

</div>

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Rôles et droits d'accès](#rôles-et-droits-daccès)
- [API REST](#api-rest)
- [Structure du projet](#structure-du-projet)
- [Avant une mise en production](#avant-une-mise-en-production)
- [Perspectives](#perspectives)
- [Auteur et encadrement](#auteur-et-encadrement)

## Présentation

À la DRIC, le suivi de la sécurité ferroviaire reposait sur du papier, des fichiers Excel et des documents Word éparpillés : informations difficiles à retrouver, doubles saisies et aucune vision partagée du terrain.

SMS ONCF réunit ces processus dans une seule application, utilisable sur Android, iOS et navigateur web. Elle permet de :

- saisir les check lists de contrôle directement sur le terrain ;
- générer les documents réglementaires en PDF (comptes rendus KN1, RACI, rapports périodiques) ;
- suivre les risques, les incidents et les actions correctives ;
- mesurer la culture de sécurité par des questionnaires anonymes ;
- gérer les congés, les astreintes et les éléments de solde ;
- adapter les écrans et les données visibles au rôle de chaque utilisateur.

## Fonctionnalités

| Dossier | Contenu |
|---|---|
| **1. Contrôle et Inspection** | Planning annuel (Gantt S01 à S53 et liste), K Check List collaborateur ou chantier, compte rendu KN1, rapport périodique, RACI |
| **2. Veille** | Planning K collaborateur, fiche de suivi individuel, tableau des 22 indicateurs d'alerte FOH, liste des collaborateurs de sécurité |
| **3. Gestion des Risques** | Cartographie des risques avec criticité (fréquence × gravité), registre des dangers sur 5 ans |
| **4. REX** | Fiches de retour d'expérience et rapports d'analyse complémentaire d'événement (RACE) |
| **5. Culture Positive** | Questionnaire anonyme de 42 questions par campagne annuelle, remontées d'information du terrain |
| **6. Référentiels** | Bibliothèque de procédures, normes et règlements en PDF |
| **7. Capital Humain** | Suivi des congés, planning des astreintes, éléments de solde |
| **Dossier CSPr / CT N2** | Plans de veille sécurité (PDVS), planning, rapport et synthèse KN2, contrôle management, journal CSSPr, surveillance IFOH, registre des dangers N2, contribution PASF, actions Été / Ramadan |

Les rubriques Accident Travail, Stages, Tableau de Service et Règlement C.H. apparaissent dans le menu Capital Humain mais ne sont pas encore développées.

## Aperçu

### Contrôle et inspection

| Planning annuel (vue Gantt) | Évaluation d'une check list |
|:---:|:---:|
| <img src="docs/images/planning-gantt.png" alt="Planning annuel en vue Gantt"> | <img src="docs/images/checklist-evaluation.png" alt="Évaluation des points de contrôle avec cotation S, A, M, I"> |

### Risques et retour d'expérience

| Cartographie des risques | Registre des dangers |
|:---:|:---:|
| <img src="docs/images/cartographie-risques.png" alt="Cartographie des risques par niveau de criticité"> | <img src="docs/images/registre-dangers.png" alt="Registre des dangers par année"> |

<details>
<summary><b>Voir les autres écrans</b></summary>

| Connexion | Rapport périodique |
|:---:|:---:|
| <img src="docs/images/connexion.png" alt="Écran de connexion"> | <img src="docs/images/rapport-periodique.png" alt="Rapport périodique et bilan automatique"> |
| **Indicateurs d'alerte FOH** | **Fiche REX** |
| <img src="docs/images/indicateurs-alerte.png" alt="Tableau des indicateurs d'alerte"> | <img src="docs/images/rex.png" alt="Formulaire de retour d'expérience"> |
| **Questionnaire culture de sécurité** | **Planning des astreintes** |
| <img src="docs/images/questionnaire-culture.png" alt="Questionnaire anonyme sur la culture de sécurité"> | <img src="docs/images/suivi-astreintes.png" alt="Planning hebdomadaire des astreintes"> |
| **Suivi des congés** | |
| <img src="docs/images/suivi-conges.png" alt="Tableau de suivi des congés"> | |

</details>

## Architecture

L'application suit une architecture trois tiers.

```mermaid
flowchart TD
    A["<b>Présentation</b><br/>React Native, Expo SDK 55, Axios<br/>Android, iOS, Web"]
    B["<b>Métier</b><br/>Spring Boot 4, Spring Security, JWT<br/>API REST, port 8080"]
    C[("<b>Données</b><br/>PostgreSQL 16<br/>port 5432")]
    A -- "HTTP REST + JWT" --> B
    B -- "JSON" --> A
    B -- "JPA / Hibernate" --> C
```

| Couche | Technologies |
|---|---|
| Back-end | Java 21, Spring Boot 4.0.3, Spring Data JPA, Bean Validation, Lombok, Maven |
| Sécurité | Spring Security, JWT (jjwt 0.12.3, validité de 24 h), mots de passe hachés avec BCrypt |
| Front-end | React Native 0.83, React 19, Expo SDK 55, React Navigation, Axios, AsyncStorage |
| Documents | `expo-print` et `expo-sharing` pour les PDF, `expo-document-picker` pour l'import |
| Base de données | PostgreSQL 16, PDF des référentiels stockés en base |

<details>
<summary><b>Diagramme de classes (modèle de conception)</b></summary>

<img src="docs/images/diagramme-classes.png" alt="Diagramme de classes de SMS ONCF">

Ce diagramme vient du rapport de PFE. Il présente les entités principales, sans celles du dossier CSPr / CT N2.

</details>

## Installation

### Prérequis

- JDK 21
- Node.js 20.19 ou plus récent, avec npm
- PostgreSQL 16, installé localement ou lancé avec Docker
- Expo Go ou un émulateur pour tester sur mobile (facultatif)

Maven n'a pas besoin d'être installé, le dépôt contient le Maven Wrapper.

### 1. Cloner le dépôt

```bash
git clone https://github.com/mouadmoudid/pfe.git
cd pfe
```

### 2. Créer la base de données

Avec Docker :

```bash
docker run -d --name sms-db -p 5432:5432 \
  -e POSTGRES_DB=sms_oncf \
  -e POSTGRES_USER=sms_user \
  -e POSTGRES_PASSWORD=sms_password_2024 \
  postgres:16
```

Ou avec un PostgreSQL local, depuis `psql` :

```sql
CREATE USER sms_user WITH PASSWORD 'sms_password_2024';
CREATE DATABASE sms_oncf OWNER sms_user;
```

Hibernate crée les tables au premier démarrage du back-end.

### 3. Lancer le back-end

```bash
sh mvnw spring-boot:run        # Linux / macOS
.\mvnw.cmd spring-boot:run     # Windows
```

L'API répond sur `http://localhost:8080`.

### 4. Créer le premier compte administrateur

La base est vide au départ. Le back-end étant lancé :

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Administrateur","email":"admin@example.com","password":"ChangezMoi123","role":"ADMIN"}'
```

Sous Windows, lancez cette commande dans Git Bash ou envoyez la même requête avec Postman. Les comptes créés avec un autre rôle doivent changer leur mot de passe à la première connexion.

### 5. Lancer l'application

Indiquez d'abord l'adresse du back-end dans [`sms-oncf-mobile/app/services/authService.js`](sms-oncf-mobile/app/services/authService.js) :

```js
export const API_URL = 'http://localhost:8080/api/auth';
```

Sur un téléphone, remplacez `localhost` par l'adresse IP locale de votre ordinateur. Les deux appareils doivent être sur le même réseau.

```bash
cd sms-oncf-mobile
npm install
npm run web        # navigateur, http://localhost:8081
npm start          # QR code pour Expo Go
npm run android    # émulateur Android
npm run ios        # simulateur iOS, macOS uniquement
```

### Tests

Le projet contient un test de démarrage du contexte Spring. Il a besoin de la base de données lancée.

```bash
sh mvnw test
```

## Configuration

Les réglages du back-end sont dans [`application.properties`](src/main/resources/application.properties). Spring Boot permet de les remplacer par des variables d'environnement, sans modifier le fichier.

| Propriété | Variable d'environnement | Rôle |
|---|---|---|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` | Adresse de la base |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` | Utilisateur PostgreSQL |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` | Mot de passe PostgreSQL |
| `app.jwt.secret` | `APP_JWT_SECRET` | Clé de signature des tokens |
| `app.jwt.expiration` | `APP_JWT_EXPIRATION` | Durée de validité en millisecondes (24 h par défaut) |
| `server.port` | `SERVER_PORT` | Port de l'API (8080 par défaut) |

La taille maximale d'un fichier importé est de 50 Mo.

## Rôles et droits d'accès

| Rôle | Profil |
|---|---|
| `ADMIN` | Administrateur système |
| `CGPX` | Chef de groupement ou de district, niveau KN1 (noté CPGX dans le rapport) |
| `CSPR` | Chef de sécurité de proximité, niveau KN2 |
| `CET` | Chef d'équipe technique, niveau KN3 |
| `AGENT` | Agent de terrain |

Le tableau suit les règles appliquées par l'API.

| Fonctionnalité | ADMIN | CGPX | CSPR | CET | AGENT |
|---|:---:|:---:|:---:|:---:|:---:|
| Gérer les utilisateurs | ✅ | ❌ | ❌ | ❌ | ❌ |
| Créer ou modifier le planning | ✅ | ✅ | ❌ | ❌ | ❌ |
| Créer et consulter les check lists | ✅ | ✅ | ✅ | ✅ | ❌ |
| Supprimer une check list | ✅ | ✅ | ❌ | ❌ | ❌ |
| Consulter le RACI | ✅ | ✅ | ✅ | ✅ | ✅ |
| Fiches de suivi, REX et RACE | ✅ | ✅ | ✅ | ✅ | ❌ |
| Modifier la cartographie des risques | ✅ | ✅ | ✅ | ✅ | ❌ |
| Modifier le registre des dangers | ✅ | ✅ | ❌ | ❌ | ❌ |
| Répondre au questionnaire, envoyer une remontée | ✅ | ✅ | ✅ | ✅ | ✅ |
| Gérer les campagnes de questionnaire | ✅ | ✅ | ❌ | ❌ | ❌ |
| Consulter les résultats des campagnes | ✅ | ✅ | ✅ | ✅ | ❌ |
| Consulter les référentiels | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ajouter ou supprimer un référentiel | ✅ | ✅ | ✅ | ✅ | ❌ |
| Saisir congés, astreintes et éléments de solde | ✅ | ✅ | ❌ | ❌ | ❌ |
| Consulter le dossier CSPr / CT N2 | ✅ | ✅ | ✅ | ✅ | ❌ |
| Modifier le dossier CSPr / CT N2 | ✅ | ❌ | ✅ | ❌ | ❌ |

Certaines données sont aussi filtrées par entité. Pour les éléments de solde, `ADMIN` et `CET` voient tout, `CSPR` voit les entités qui lui sont rattachées, `CGPX` voit la sienne et `AGENT` voit seulement sa propre ligne.

## API REST

Hors `/api/auth/**`, chaque requête doit porter l'en-tête `Authorization: Bearer <token>`. Le token est renvoyé par `POST /api/auth/login`.

| Préfixe | Domaine |
|---|---|
| `/api/auth` | Connexion, inscription, changement de mot de passe |
| `/api/admin` | Utilisateurs, agents et collaborateurs |
| `/api/planning` | Planning annuel et données du rapport périodique |
| `/api/tasks` | Tâches assignées |
| `/api/checklists` | Check lists et RACI |
| `/api/fiche-suivi` | Fiches de suivi individuel |
| `/api/risques` | Cartographie des risques |
| `/api/registre` | Registre des dangers |
| `/api/rex`, `/api/rex/race` | Retours d'expérience et RACE |
| `/api/questionnaire` | Campagnes et réponses au questionnaire |
| `/api/remontee` | Campagnes et remontées d'information |
| `/api/referentiels` | Documents PDF |
| `/api/conges` | Congés |
| `/api/astreinte` | Astreintes |
| `/api/solde` | Éléments de solde |
| `/api/pdvs/*` | Dossier CSPr / CT N2 |

## Structure du projet

```text
pfe/
├── src/main/java/com/oncf/pfe/
│   ├── auth/  security/  config/     # Authentification, filtre JWT, règles d'accès, CORS
│   ├── user/                         # Utilisateurs, rôles, visibilité par entité
│   ├── planning/  task/  checklist/  # Contrôle et inspection
│   ├── fichesuivi/                   # Veille
│   ├── risque/  registre/            # Gestion des risques
│   ├── rex/                          # REX et RACE
│   ├── questionnaire/  remontee/     # Culture positive
│   ├── referentiel/                  # Documents PDF
│   ├── conges/  astreinte/  solde/   # Capital humain
│   └── pdvs/                         # Dossier CSPr / CT N2
├── src/main/resources/               # application.properties
├── sms-oncf-mobile/                  # Application React Native / Expo
│   ├── App.js                        # Navigation
│   └── app/
│       ├── screens/                  # Écrans
│       ├── components/               # Composants partagés
│       ├── context/                  # Session utilisateur
│       ├── services/                 # Adresse de l'API et appels d'authentification
│       └── utils/                    # Export PDF
├── docs/images/                      # Images de ce README
├── RAPPORT_INTERFACES.md             # Description détaillée de chaque écran
└── pom.xml
```

## Avant une mise en production

La configuration du dépôt est prévue pour le développement. Avant un déploiement réel :

- remplacer le mot de passe PostgreSQL et la clé JWT par des valeurs secrètes, passées en variables d'environnement ;
- protéger `POST /api/auth/register`, qui est public et accepte le rôle demandé, y compris `ADMIN` ;
- limiter les origines autorisées dans `CorsConfig` ;
- servir l'API en HTTPS ;
- remplacer `ddl-auto=update` par des migrations versionnées (Flyway ou Liquibase).

## Perspectives

- Notifications push pour alerter les utilisateurs en temps réel
- Reporting et statistiques avancées
- Mode hors ligne pour les zones sans réseau
- Conteneurisation du back-end avec Docker Compose
- Extension à d'autres directions régionales de l'ONCF

## Auteur et encadrement

Projet réalisé par **MOUDID Mouad**, 5ᵉ année Ingénierie Informatique et Réseaux à l'EMSI Rabat, pendant un stage à l'ONCF (DRIC, Kénitra) en 2026.

- Tuteur académique : Pr. ELYAZIDI Achraf (EMSI Rabat)
- Tuteur entreprise : M. RAJI Youssef (ONCF, DRIC)
