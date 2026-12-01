# Gestion PFA

API Spring Boot destinée à la gestion des projets de fin d'études (PFA) à l'ENICarthage.

Elle permet aux enseignants et au chef de département de gérer les sujets, aux étudiants de créer des binômes et de choisir leurs sujets, puis d'utiliser un moteur d'affectation pour répartir les sujets. Elle propose également des recommandations de sujets assistées par Ollama.

## Fonctionnalités

- Inscription, authentification JWT et réinitialisation du mot de passe
- Validation des comptes des enseignants et étudiants par le chef de département
- Gestion des sujets PFA et du profil étudiant
- Création des binômes et classement des choix de sujets
- Affectation automatique des sujets selon les moyennes et les préférences
- Recommandation des sujets avec une analyse IA via Ollama
- Rôles `ETUDIANT`, `ENSEIGNANT` et `CHEF_DEPT`
- Notifications par email
- Configuration CORS pour les applications front-end locales

## Technologies

- Java 17
- Spring Boot 3.5.4
- Spring Web, Spring Data JPA et Spring Security
- MySQL
- JWT avec JJWT
- Spring Mail
- Ollama
- Maven
- Lombok

## Prérequis

- JDK 17
- Maven (ou Maven Wrapper fourni)
- MySQL
- Ollama, si les recommandations IA doivent être utilisées
- Un compte SMTP pour l'envoi des emails

## Installation

### 1. Cloner le projet

```bash
git clone <URL_DU_DEPOT>
cd gestion_pfa
```

### 2. Créer la base de données

MySQL peut créer automatiquement la base configurée dans `application.properties` :

```sql
CREATE DATABASE IF NOT EXISTS pfa_manager;
```

### 3. Configurer l'application

Les valeurs locales actuelles se trouvent dans `src/main/resources/application.properties`.

Pour ne pas conserver les identifiants dans le dépôt, remplacez-les ou surchargez-les au démarrage avec des variables d'environnement.

Principales propriétés :

| Propriété | Description |
|---|---|
| `spring.datasource.url` | URL JDBC de MySQL |
| `spring.datasource.username` | Utilisateur MySQL |
| `spring.datasource.password` | Mot de passe MySQL |
| `spring.mail.username` | Compte SMTP |
| `spring.mail.password` | Mot de passe ou mot de passe d'application SMTP |
| `spring.mail.from` | Adresse affichée comme expéditeur |
| `chef.departement.email` | Adresse du chef de département |
| `app.base-url` | URL publique de l'API |
| `app.frontend-url` | URL du front-end |
| `jwt.secret` | Clé secrète JWT |
| `jwt.expiration` | Durée de validité du token en millisecondes |
| `ollama.url` | URL du serveur Ollama |
| `ollama.model` | Modèle Ollama utilisé |

Sur Windows PowerShell, une variable Spring peut être transmise directement avec une commande comme :

```powershell
$env:SPRING_DATASOURCE_USERNAME="root"
$env:SPRING_DATASOURCE_PASSWORD="votre_mot_de_passe"
$env:SPRING_MAIL_USERNAME="adresse@example.com"
$env:SPRING_MAIL_PASSWORD="mot_de_passe_application"
$env:JWT_SECRET="une_cle_secrete_longue"
.\mvnw.cmd spring-boot:run
```

La correspondance automatique porte d'un nom de propriété en majuscules avec des tirets remplacés par des underscores. Exemple : `spring.datasource.password` devient `SPRING_DATASOURCE_PASSWORD`.


### 4. Installer et démarrer Ollama

Dans un autre terminal :

```bash
ollama pull gemma2:2b
ollama serve
```

Le serveur Ollama doit être disponible à `http://localhost:11434`. Les recommandations restent possibles sans Ollama, mais leur analyse IA sera remplacée par un message d'indisponibilité.

### 5. Démarrer l'application

Depuis PowerShell à la racine du projet :

```powershell
.\mvnw.cmd spring-boot:run
```

Ou avec Maven installé :

```bash
mvn spring-boot:run
```

Le serveur démarre par défaut sur :

```text
http://localhost:8085
```

Au démarrage, `DataInitializer` crée si nécessaire le compte initial du chef de département à partir des informations configurées dans le code.

## Tests

Exécuter les tests :

```powershell
.\mvnw.cmd test
```

## Principales routes API

Toutes les routes sont préfixées par `/api`.

| Groupe | Routes principales |
|---|---|
| Authentification | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/login-etudiant`, `POST /api/auth/mot-de-passe-oublie`, `POST /api/auth/reinitialiser-mdp`, `GET /api/auth/confirmer` |
| Étudiants | `GET /api/etudiants/profil`, `PUT /api/etudiants/profil`, `GET /api/etudiants/recommandations` |
| Sujets | `POST /api/sujets`, `GET /api/sujets`, `GET /api/sujets/disponibles`, `GET /api/sujets/mes-sujets`, `DELETE /api/sujets/{id}` |
| Binômes | `POST /api/binomes`, `GET /api/binomes/{id}`, `GET /api/binomes/etudiant/{etudiantId}` |
| Choix | `POST /api/choix`, `GET /api/choix/binome/{binomeId}` |
| Affectations | `POST /api/affectations/lancer`, `GET /api/affectations`, `GET /api/affectations/binome/{binomeId}` |
| IA | `GET /api/recommandation-ia/{etudiantId}` |

La plupart des routes nécessitent un jeton JWT dans l'en-tête `Authorization` :

```text
Authorization: Bearer <VOTRE_JWT>
```

## Structure du projet

```text
src/
  main/
    java/tn/enicarthage/projetspring/
      config/       # Sécurité, CORS et gestion globale des exceptions
      controller/   # API REST
      dto/          # Objets de requête et réponse
      entity/       # Entités JPA
      repository/   # Accès aux données
      security/     # Filtre JWT et détails utilisateur
      service/      # Logique métier, email, Ollama et affectation
    resources/
      application.properties
  test/
    java/...
```

## Front-end associé

La configuration CORS autorise les origines locales suivantes :

- `http://localhost:5173`
- `http://localhost:5174`
- `http://localhost:5175`
- `http://localhost:3000`