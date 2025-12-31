# TP14 - Client SOAP Android Kotlin avec KSOAP

## Objectif

L'objectif de ce TP est de créer une application Android en Kotlin utilisant le protocole SOAP pour gérer des comptes bancaires. L'application permet de :

- Afficher la liste des comptes bancaires
- Ajouter de nouveaux comptes (COURANT ou EPARGNE)
- Supprimer des comptes existants
- Communiquer avec un service web SOAP pour effectuer ces opérations

## Technologies utilisées

- **Kotlin** : Langage de programmation
- **Android SDK** : Framework de développement mobile
- **KSOAP2** : Bibliothèque pour la communication SOAP
- **RecyclerView** : Affichage de listes optimisées
- **Material Design** : Interface utilisateur moderne
- **Coroutines** : Gestion asynchrone des opérations réseau

## Structure du projet

```
app/src/main/java/ma/projet/soapclient/
├── beans/
│   └── Compte.kt              # Classe de données Compte et énumération TypeCompte
├── ws/
│   └── Service.kt             # Service SOAP pour communiquer avec le backend
├── adapter/
│   └── CompteAdapter.kt      # Adapter pour RecyclerView
└── MainActivity.kt            # Activité principale de l'application
```

## Configuration

### Dépendances principales

- `com.google.code.ksoap2-android:ksoap2-android:3.6.4`
- `com.google.android.material:material:1.4.0`
- `androidx.appcompat:appcompat:1.6.1`
- `androidx.recyclerview:recyclerview:1.3.2`
- `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3`

### Permissions

L'application nécessite la permission `INTERNET` pour communiquer avec le service SOAP.

### Configuration du service SOAP

Le service SOAP est configuré dans `Service.kt` avec :

- **URL** : `http://10.0.2.2:8082/services/ws` (pour l'émulateur Android)
- **Namespace** : `http://ws.soapAcount/`

## Démo

### Fonctionnalités principales

1. **Affichage de la liste des comptes**

   - Au lancement de l'application, la liste des comptes est chargée depuis le service SOAP
   - Chaque compte affiche :
     - Numéro de compte
     - Solde (en DH)
     - Type de compte (COURANT ou EPARGNE)
     - Date de création

2. **Ajout d'un compte**

   - Cliquer sur le bouton "Ajouter" en bas de l'écran
   - Remplir le formulaire :
     - Saisir le solde initial
     - Sélectionner le type de compte (COURANT ou EPARGNE)
   - Cliquer sur "Ajouter" pour créer le compte
   - Un message de confirmation s'affiche

3. **Suppression d'un compte**
   - Cliquer sur le bouton "Supprimer" d'un compte dans la liste
   - Confirmer la suppression dans la boîte de dialogue
   - Le compte est supprimé et retiré de la liste

### Interface utilisateur

- **RecyclerView** : Liste scrollable des comptes
- **Material Design** : Interface moderne avec Material Components
- **Dialogs** : Boîtes de dialogue Material pour les actions
- **Toast Messages** : Notifications pour les succès et erreurs

### Exemple d'utilisation

```
1. Lancer l'application
2. La liste des comptes s'affiche automatiquement
3. Pour ajouter un compte :
   - Cliquer sur "Ajouter"
   - Entrer un solde (ex: 1000.0)
   - Sélectionner "COURANT" ou "EPARGNE"
   - Cliquer sur "Ajouter"
4. Pour supprimer un compte :
   - Cliquer sur "Supprimer" sur un compte
   - Confirmer dans la boîte de dialogue
```

## Notes importantes

- L'URL `10.0.2.2` est l'adresse spéciale de l'émulateur Android pour accéder à `localhost` de la machine hôte
- Pour un appareil physique, remplacer `10.0.2.2` par l'adresse IP de votre machine
- Assurez-vous que le service SOAP est démarré et accessible avant de lancer l'application
