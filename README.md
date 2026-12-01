# Gestion PFA

Gestion PFA est une application backend Spring Boot destinée à la gestion des projets de fin d'année (PFA). Elle fournit le modèle métier nécessaire pour gérer les utilisateurs, les étudiants, les professeurs encadrants, les sujets, les binômes, les choix de sujets, les affectations et les soutenances.

## Fonctionnalités prévues

- Gestion des utilisateurs avec des rôles définis
- Gestion des étudiants et de leurs moyennes
- Gestion des professeurs et de leurs départements
- Création et consultation des sujets de PFA
- Association d'un sujet à un professeur encadrant
- Constitution des binômes d'étudiants
- Classement des sujets choisis par les binômes
- Gestion des affectations et des créneaux de soutenance
- Suivi des disponibilités des professeurs

## Technologies

- Java 17
- Spring Boot 4.0.5
- Spring Web MVC
- Spring Data JPA / Hibernate
- MySQL
- Lombok
- Maven
- JUnit 5


## Prérequis

- JDK 17 ou supérieur
- Maven 3.9+ ou le wrapper Maven fourni
- MySQL
- IDE recommandé : IntelliJ IDEA, Eclipse ou VS Code

## Installation

### 1. Cloner le projet

```bash
git clone <URL_DU_DEPOT>
cd gestion_pfa
```

### 2. Créer la base de données

Dans MySQL, créez une base nommée `pfa_db` :

```sql
CREATE DATABASE pfa_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 3. Configurer l'application

Copiez le fichier d'exemple :

```powershell
Copy-Item src\main\resources\application.properties.example src\main\resources\application.properties
```

Puis adaptez les informations de connexion dans `src/main/resources/application.properties` :

```properties
spring.application.name=gestion-pfa
spring.datasource.url=jdbc:mysql://localhost:3306/pfa_db
spring.datasource.username=root
spring.datasource.password=VOTRE_MOT_DE_PASSE
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
server.port=8081
spring.jpa.open-in-view=false
```

Le fichier `application.properties` contient les paramètres locaux et est ignoré par Git grâce au `.gitignore`.

## Lancer l'application

Sous Windows, utilisez le wrapper Maven fourni :

```powershell
.\mvnw.cmd spring-boot:run
```

Avec Maven installé :

```bash
mvn spring-boot:run
```

Une fois démarrée, l'application est disponible par défaut sur :

```text
http://localhost:8081
```

## Tests

Exécuter les tests du projet :

```powershell
.\mvnw.cmd test
```

## Générer le fichier exécutable

```powershell
.\mvnw.cmd clean package
```

Le fichier JAR est ensuite généré dans le dossier `target/`.

## Modèle principal

- `Utilisateur` : informations communes aux utilisateurs
- `Etudiant` : hérite de `Utilisateur` et contient le matricule et la moyenne
- `Professeur` : hérite de `Utilisateur` et contient le département
- `Sujet` : titre, description, difficulté, disponibilité et professeur encadrant
- `Binome` : association de deux étudiants et moyenne calculée
- `ChoixSujet` : préférence d'un binôme pour un sujet
- `Affectation`, `Creneau`, `DisponibiliteProf` et `Soutenance` : gestion future des affectations et planifications

## Conventions

- Utiliser des noms de classes et méthodes explicites
- Utiliser Lombok pour les méthodes d'accès générées
- Externaliser les paramètres sensibles ou locaux dans `application.properties`
- Ne jamais committer les mots de passe de base de données

## Licence

À définir selon les besoins du projet.
