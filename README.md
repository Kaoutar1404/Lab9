# Lab9
# Analyse de sécurité Android avec Drozer

## Introduction
Ce projet montre comment utiliser Drozer pour analyser les composants exposés d’une application Android vulnérable.

Objectifs :
- Identifier les composants exportés
- Vérifier leurs protections
- Documenter les risques de sécurité
- Collecter des preuves d’analyse

---

# Étape 1 : Configuration de l’environnement

## Lancer l’émulateur Android
Depuis Android Studio :

bash
Tools > AVD Manager > Start Emulator


## Installer Drozer Agent

bash
adb install drozer-agent.apk


## Installer l’application vulnérable

bash
adb install VulnerableApp.apk


## Activer le serveur Drozer
Sur l’émulateur :
- Ouvrir Drozer Agent
- Activer *Embedded Server*

## Configurer le port forwarding

bash
adb forward tcp:31415 tcp:31415


### Vérification
- Émulateur lancé
- Drozer Agent actif
- Application vulnérable installée
- Port forwarding configuré

---

# Étape 2 : Connexion à Drozer

## Connexion

bash
drozer console connect


## Vérifier l’appareil

bash
dz> device


## Lister les modules

bash
dz> list


## Informations système

bash
dz> run information.device


### Vérification
- Console connectée
- Commandes exécutables
- Informations de l’appareil affichées

---

# Étape 3 : Cartographie des composants exposés

## Lister les applications installées

bash
dz> run app.package.list


## Rechercher l’application vulnérable

bash
dz> run app.package.list -f vulnerable


## Informations détaillées

bash
dz> run app.package.info -a com.example.vulnerableapp


## Activités exportées

bash
dz> run app.activity.info -a com.example.vulnerableapp


## Services exportés

bash
dz> run app.service.info -a com.example.vulnerableapp


## Broadcast Receivers

bash
dz> run app.broadcast.info -a com.example.vulnerableapp


## Content Providers

bash
dz> run app.provider.info -a com.example.vulnerableapp


---

# Tableau des composants exposés

| Type | Nom | Exporté | Protection |
|---|---|---|---|
| Activity | LoginActivity | Oui | Aucune |
| Activity | UserProfileActivity | Oui | Permission |
| Service | DataSyncService | Oui | Aucune |
| Receiver | BootReceiver | Oui | Aucune |
| Provider | UserDataProvider | Oui | Lecture/Écriture |

---

# Étape 4 : Vérification des protections

## Analyse du manifeste

bash
dz> run app.package.manifest com.example.vulnerableapp


## Vérifier les intent-filters

bash
dz> run app.activity.info -a com.example.vulnerableapp -i


## Vérifier les permissions des providers

bash
dz> run app.provider.info -a com.example.vulnerableapp -p


## Rechercher les URI accessibles

bash
dz> run scanner.provider.finduris -a com.example.vulnerableapp


## Tester les URI

bash
dz> run app.provider.finduri com.example.vulnerableapp


### Résultats attendus
- Permissions analysées
- Intent-filters identifiés
- Providers vérifiés
- Faiblesses documentées

---

# Étape 5 : Collecte des preuves

## Structure du dossier

bash
/preuves/
 ├── activities/
 │    ├── exported_activities.txt
 │    └── activity_risks.md
 │
 ├── services/
 │    ├── exported_services.txt
 │    └── service_risks.md
 │
 ├── receivers/
 │    ├── exported_receivers.txt
 │    └── receiver_risks.md
 │
 ├── providers/
 │    ├── exported_providers.txt
 │    └── provider_risks.md
 │
 └── manifest/
      └── manifest_analysis.md


## Informations à documenter
Pour chaque composant :
- Nom complet
- État d’exportation
- Permissions
- Risques de sécurité
- Référence du code source

## Important
Ne jamais stocker :
- Données sensibles
- Mots de passe
- Tokens
- Informations personnelles

---

# Conclusion

Cette analyse avec Drozer permet :
- D’identifier les composants Android exposés
- De vérifier les mauvaises configurations
- De comprendre les risques liés aux composants exportés
- De produire une documentation claire pour un audit de sécurité Android
