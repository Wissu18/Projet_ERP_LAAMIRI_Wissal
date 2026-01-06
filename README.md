📌 Description du projet

Ce projet consiste en la conception, le développement et le déploiement d’un module personnalisé sous Odoo 17, dédié à la gestion des projets.
Il a été réalisé dans un cadre pédagogique afin de mettre en pratique les concepts fondamentaux du développement de modules Odoo ainsi que l’utilisation de Docker pour le déploiement d’applications.

Le module permet de gérer des projets via une interface intégrée à Odoo, en s’appuyant sur une base de données PostgreSQL pour la persistance des données.

🎯 Objectifs du projet

Comprendre l’architecture modulaire d’Odoo

Développer un module Odoo personnalisé

Créer des modèles, vues et règles de sécurité

Configurer et déployer Odoo 17 avec Docker

Utiliser PostgreSQL comme système de gestion de base de données

🛠️ Technologies utilisées

Odoo 17

Python

Docker & Docker Compose

PostgreSQL

XML (vues Odoo)

📁 Structure du projet
odoo-docker/
│
├── addons/
│   └── tp_gestion_projets/
│       ├── __init__.py
│       ├── __manifest__.py
│       ├── models/
│       ├── views/
│       └── security/
│
├── config/
│   └── odoo.conf
│
├── docker-compose.yml
└── README.md

⚙️ Prérequis

Avant de lancer le projet, assurez-vous d’avoir installé :

Docker

Docker Compose

▶️ Lancement du projet

Cloner le projet ou copier le dossier :

git clone https://github.com/Wissu18/Projet_ERP_LAAMIRI_Wissal.git
cd odoo-docker


Démarrer les conteneurs Docker :

docker-compose up -d


Accéder à l’interface Odoo :

http://localhost:8069


Activer le mode développeur, puis :

Aller dans Apps

Mettre à jour la liste des applications

Rechercher et installer TP – Gestion des Projets

🧩 Module TP Gestion des Projets

Nom du module : tp_gestion_projets

Version : 1.0

Type : Module pédagogique

Dépendance principale : base

👤 Auteur

Nom : Wissal Laamiri

Établissement : EMSI

Encadrant : Mr Mohammed Aitdaoud
