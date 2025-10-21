# Application de Gestion de Centre de Beauté

Cette application est conçue pour gérer les opérations complètes d'un centre de beauté, incluant la gestion des clients, des employés, des services et des rendez-vous.

## Description

L'Application de Gestion de Centre de Beauté est un système complet développé en C++ qui permet aux centres de beauté de gérer efficacement leurs ressources, services et clientèle. Le système offre une interface console intuitive pour la gestion des différentes entités liées aux activités d'un centre de beauté.

## Fonctionnalités principales

- **Gestion des centres de beauté** : Enregistrement et gestion des informations sur le centre
- **Gestion des clients** : Suivi des clients avec leurs services et factures
- **Gestion des employés** : Suivi des employés avec leurs professions et salaires
- **Gestion des services** : Organisation des différents types de services (coiffure, soins du visage)
- **Gestion des rendez-vous** : Planification et suivi des rendez-vous clients
- **Calcul automatique** : Facturation et calcul des recettes

## Structure du projet

```
├── src/                              # Fichiers sources (.cpp)
│   ├── personne.cpp                  # Classe de base pour les personnes
│   ├── Employe.cpp                   # Gestion des employés
│   ├── client.cpp                    # Gestion des clients
│   ├── cente_de_beaute.cpp          # Classe principale du centre
│   ├── service.cpp                   # Classe de base pour les services
│   ├── Facial_service.cpp           # Services de soins du visage
│   ├── hair_cut_service.cpp         # Services de coiffure (base)
│   ├── hair_cut_femme.cpp           # Services de coiffure pour femmes
│   ├── hair_cut_homme.cpp           # Services de coiffure pour hommes
│   ├── Rendez_vous.cpp              # Gestion des rendez-vous
│   ├── Map.cpp                       # Structures de données
│   └── tableau.cpp                   # Gestion des tableaux
├── include/                          # Fichiers d'en-tête (.h)
│   ├── personne.h
│   ├── Employe.h
│   ├── client.h
│   ├── cente_de_beaute.h
│   ├── service.h
│   ├── Facial_service.h
│   ├── hair_cut_service.h
│   ├── hair_cut_femme.h
│   ├── hair_cut_homme.h
│   ├── Rendez_vous.h
│   ├── Map.h
│   └── tableau.h
├── obj/                              # Fichiers objets compilés
├── bin/                              # Exécutables
├── main.cpp                          # Point d'entrée principal
├── centre_de_beaute.cbp             # Projet Code::Blocks
└── employe.txt                       # Fichier de données des employés
```

## Classes principales

### Hiérarchie des Personnes
- **personne** : Classe de base avec nom, prénom, téléphone
- **Employe** : Hérite de personne, ajoute profession et salaire
- **client** : Hérite de personne, gère les services et factures

### Services
- **service** : Classe abstraite de base pour tous les services
- **Facial_service** : Services de soins du visage avec gestion des crèmes
- **hair_cut_service** : Classe de base pour les services de coiffure
- **hair_cut_femme** : Services de coiffure spécialisés pour femmes
- **hair_cut_homme** : Services de coiffure spécialisés pour hommes

### Gestion du Centre
- **cente_de_beaute** : Classe principale gérant le centre avec vector de personnes
- **Rendez_vous** : Gestion des rendez-vous avec date, heure et acompte

### Utilitaires
- **Map** : Structures de données pour la gestion
- **tableau** : Gestion des collections d'objets

## Fonctionnalités détaillées

### Gestion des Employés
- Création et modification des profils employés
- Gestion des salaires et professions
- Sauvegarde dans fichier `employe.txt`
- Opérations : remplir, afficher, ajouter

### Gestion des Clients
- Profils clients avec informations personnelles
- Association de services multiples par client
- Calcul automatique des factures
- Gestion des rendez-vous

### Services Disponibles
- **Soins du visage** : Avec gestion des produits/crèmes utilisés
- **Coiffure femme** : Services spécialisés pour la clientèle féminine
- **Coiffure homme** : Services adaptés à la clientèle masculine
- Chaque service a : ID, numéro de salle, prix, durée

### Interface Utilisateur
- Menu principal avec deux modes :
  1. **Fichier des employés** : Gestion des données employés
  2. **Manipulation des objets** : Gestion interactive des entités
- Sous-menus pour chaque type d'objet (client, employé, services)

## Prérequis

- **Compilateur C++** : GCC ou équivalent
- **Code::Blocks IDE** : Recommandé (projet configuré)
- **Système d'exploitation** : Windows/Linux/macOS

## Installation

1. Clonez ce dépôt
2. Ouvrez le projet `centre_de_beaute.cbp` dans Code::Blocks
3. Compilez le projet (Build → Build)
4. Exécutez l'application (Build → Run)

## Utilisation

L'application propose une interface console avec menus interactifs :

1. **Gestion des employés** :
   - Remplir les données des employés
   - Afficher la liste des employés
   - Ajouter de nouveaux employés

2. **Manipulation des objets** :
   - Gestion des clients
   - Gestion des employés
   - Gestion des services de coiffure (homme/femme)
   - Gestion des services faciaux

3. **Fonctionnalités avancées** :
   - Calcul automatique des factures clients
   - Calcul des recettes du centre
   - Gestion des rendez-vous avec acomptes

## Contributeurs

Développé par **Abderrahmen Ghroubi** 
