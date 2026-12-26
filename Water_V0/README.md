# Projet Water — Application Flutter

Application mobile de suivi de consommation d'eau, de défis et d'analyse des factures, connectée au backend Flask du projet.

## Fonctionnalités

- Inscription et gestion des profils.
- Suivi des consommations et visualisation des factures.
- Défis, badges et classement des familles.
- Cartographie et invitations.

## Lancer l'application

Prérequis : SDK Flutter, émulateur ou appareil compatible, backend Flask configuré.

Depuis la racine du dépôt :

```bash
cd Water_V0
flutter pub get
flutter run
```

Vérifier que l'application cible l'adresse du backend accessible depuis l'appareil ou l'émulateur. Configurer les services Firebase et cartographiques selon l'environnement local.

## Organisation

`lib/main.dart` est le point d'entrée. Les dossiers `models/`, `providers/`, `screens/`, `services/` et `widgets/` séparent les modèles, l'état, les vues et les échanges avec l'API.

```bash
flutter analyze
flutter test
```

Pour démarrer le backend et PostgreSQL, consulter le [README principal](../README.md).
