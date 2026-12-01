# Gestion des stages

Application web de gestion des soutenances de stage : enregistrement des étudiants et des enseignants, planification des soutenances (jury, date, note) et suivi depuis un espace d'administration.

## Fonctionnalités

- CRUD des **étudiants** (numéro de carte d'étudiant, nom, prénom)
- CRUD des **enseignants** (matricule, nom, prénom)
- CRUD des **soutenances** : numéro de jury, date, note, enseignant responsable et étudiants concernés
- **Espace d'administration** (EasyAdmin) avec tableau de bord, accessible sur `/admin`
- Données de test générées automatiquement (fixtures)

## Modèle de données

```
Enseignant (1) ──── (N) Soutenance (1) ──── (N) Etudiant
```

Un enseignant peut gérer plusieurs soutenances, et une soutenance regroupe plusieurs étudiants.

## Technologies

- **Symfony 8**, PHP 8.4
- **Doctrine ORM** et migrations, base **MySQL / MariaDB**
- **EasyAdmin 5** pour l'administration
- **Twig**, Symfony UX Turbo et AssetMapper pour le frontend
- **Foundry** et DoctrineFixtures pour les données de test

## Lancer le projet

Prérequis : PHP 8.4, Composer, MySQL/MariaDB (XAMPP convient).

1. **Installer les dépendances** :
   ```bash
   composer install
   ```
2. **Configurer la base** : copie `.env` vers `.env.local` et adapte `DATABASE_URL` (utilisateur, mot de passe, nom de la base `stages`).
3. **Créer la base et les tables** :
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```
4. **Charger les données de test** (facultatif) :
   ```bash
   php bin/console doctrine:fixtures:load
   ```
5. **Démarrer le serveur** :
   ```bash
   php -S localhost:8000 -t public
   ```
   (ou `symfony server:start` si le CLI Symfony est installé).

L'application est disponible sur http://localhost:8000 et l'administration sur http://localhost:8000/admin.

## Auteure

**Eya Benali**
