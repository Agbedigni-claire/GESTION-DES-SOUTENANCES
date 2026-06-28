# Gestion des Soutenances



## Informations du projet


## Fonctionnalités

### Rôle Administrateur
- Tableau de bord avec indicateurs statistiques (étudiants, enseignants, salles, soutenances)
- Gestion complète des **étudiants** (CRUD + recherche par nom/prénom)
- Gestion complète des **enseignants** (CRUD + recherche + création de compte de connexion)
- Gestion complète des **salles** (CRUD)
- Planification et suivi des **soutenances** (CRUD + filtre par date + changement de statut)

### Rôle Enseignant
- Tableau de bord personnel (ses jurys, ses étudiants)
- Consultation de ses soutenances et participations aux jurys

### Contraintes métier automatiques
- Un étudiant ne peut avoir qu'une seule soutenance
- Une salle ne peut accueillir qu'une seule soutenance par créneau horaire
- Un enseignant ne peut pas être membre de deux jurys simultanés
- Le président, le rapporteur et l'examinateur doivent être trois enseignants distincts



## Stack technique

| Composant | Technologie |

| Backend | PHP 8.4 / Symfony 6.4 |
| ORM | Doctrine ORM 3.6 + Migrations |
| Base de données | MySQL 8.0 |
| Templates | Twig 3 | |
| Sécurité | Symfony Security Bundle |
| Formulaires | Symfony Form + Validator |




## Prérequis

- PHP **>= 8.4
- Composer 
- MySQL 
- Symfony CLI 



 Installation

### 1. Cloner ou extraire le projet

```bash
cd mon_projet
```

### 2. Installer les dépendances PHP

```bash
composer install
```
 3. Configurer la base de données

Copiez le fichier d'environnement et éditez-le :

```bash
cp .env .env.local
```

Dans `.env.local`, renseignez vos paramètres de connexion :

```dotenv
DATABASE_URL="mysql://UTILISATEUR:MOT_DE_PASSE@127.0.0.1:3306/gestion_soutenances?serverVersion=8.0.32&charset=utf8mb4"

### 4. Créer la base de données

```bash
php bin/console doctrine:database:create
```

### 5. Exécuter les migrations

```bash
php bin/console doctrine:migrations:migrate
```

Confirmez avec `yes` lorsque demandé.

### 6. Créer le premier compte administrateur

```bash
php bin/console app:create-admin
```



```bash
php bin/console app:create-admin admin@exemple.com VotreMotDePasse
```

### 7. Lancer le serveur de développement

Avec Symfony CLI :

```bash
symfony server:start
```

Ou avec le serveur PHP intégré :

```bash
php -S localhost:8000 -t public/
```

L'application est accessible sur **http://localhost:8000**.



## Commandes utiles

```bash
# Vider le cache
php bin/console cache:clear

# Afficher toutes les routes
php bin/console debug:router

# Créer une migration après modification d'une entité
php bin/console make:migration

# Appliquer les migrations
php bin/console doctrine:migrations:migrate

# Valider le mapping Doctrine
php bin/console doctrine:schema:validate



## Sécurité

- Authentification par email/mot de passe avec hachage bcrypt
- Protection CSRF sur tous les formulaires de suppression et de changement de statut



