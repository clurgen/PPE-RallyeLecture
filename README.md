# PPE Rallye Lecture — création de comptes élèves (C# Windows Forms)

> Application Windows Forms qui lit une liste d'élèves au format CSV, génère identifiants et mots de passe, et alimente la base de données du Rallye Lecture.

![C#](https://img.shields.io/badge/C%23-.NET_Framework-239120?logo=csharp&logoColor=white)
![WinForms](https://img.shields.io/badge/Windows_Forms-0078D6?logo=windows&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Contexte

Projet de **BTS SIO** (PPE — Projet Personnel Encadré), avril 2019. [À COMPLÉTER : travail individuel ou en groupe]

## Fonctionnalités

- Un enseignant sélectionne un dossier contenant les fichiers **CSV** des classes.
- L'application lit chaque classe (`LesEleves.LoadCsv`) et crée pour chaque élève un **login** et un **mot de passe** : soit *aléatoire*, soit *construit* (initiales du prénom et du nom).
- Mots de passe **hachés (SHA-256)** avant enregistrement ; export d'un CSV des mots de passe en clair pour l'enseignant.
- Alimentation de la base MySQL : niveaux, classes, élèves, enseignants, tables d'authentification.
- Modélisation fournie : schéma de la base, diagramme de classes, cas d'utilisation, classes métier.

## Stack technique

C# / Windows Forms, MySQL (connecteur MySQL), SQL, Visual Studio, Sublime Text.

## Architecture

Classes métier `Eleve`, `Enseignant`, `Classe`, `Niveau`, `LesEleves` ; accès aux données `Table*` et `ConnectionMySql` ; `Hash` et `PassWordType` pour les mots de passe ; formulaire `Form1`.

## Installation et lancement

Visual Studio (Windows), connecteur MySQL.Data, base MySQL locale dont le schéma figure en image dans le dépôt. [À COMPLÉTER : script SQL de création des tables, absent du dépôt] Ouvrir le projet, renseigner la connexion dans `ConnectionMySql.cs`, lancer.

## Captures d'écran

Le dépôt contient `Interface.JPG`, `schemaDbRallyeLecture.PNG`, `Diagramme de classe.PNG` : les insérer ici. [À COMPLÉTER : mise en forme des images]

## Ce que ce projet m'a appris

- Conception orientée objet (classes métier, diagramme de classes) à partir d'un besoin client.
- Lecture de fichiers CSV, génération sécurisée de mots de passe et hachage.
- Accès à une base MySQL depuis C#.

## Pistes d'amélioration

- Sortir la chaîne de connexion du code (le mot de passe de la base locale est écrit en clair).
- Utiliser un sel et un algorithme dédié (bcrypt/Argon2) plutôt qu'un SHA-256 simple ; générer les mots de passe avec un générateur cryptographique.
- Tests unitaires, gestion d'erreurs de lecture CSV, projet de solution (.sln) propre.
