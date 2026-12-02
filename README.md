# Carnet Auto — prototype Android natif

Version 0.1.0. Java, interfaces Android natives, aucune dépendance applicative externe. Interface française et montants en dirhams (DH).

## Ouverture et compilation
1. Installer Android Studio avec le SDK Android API 35 et JDK 17 (ou le JDK compatible fourni par Android Studio).
2. Extraire le ZIP, ouvrir le dossier `carnet-auto-android` en tant que projet Android Studio.
3. Accepter la synchronisation Gradle. Le projet utilise Android Gradle Plugin 8.7.3 et nécessite Gradle 8.9. Si Android Studio demande un wrapper Gradle, sélectionner la distribution Gradle 8.9 ou générer le wrapper avec `gradle wrapper --gradle-version 8.9` depuis une installation Gradle locale.
4. Lancer sur un émulateur ou un appareil Android (API 26 ou supérieure).
5. Pour générer un APK de test : Build > Generate App Bundles or APKs > Generate APKs (selon la version d'Android Studio). Ou exécuter `gradle assembleDebug` avec Gradle 8.9. Le résultat est `app/build/outputs/apk/debug/app-debug.apk`.

## Fonctionnalités implémentées dans les sources
- Plusieurs véhicules, sélection du véhicule actif, modification et suppression.
- Kilométrage courant, historique des entretiens, carburant et autres dépenses.
- Montants en DH, total du mois, sous-total du carburant.
- Échéances assurance, vignette, visite technique, vidange et autre, par date ou kilométrage.
- État des échéances dans l'application (à venir, bientôt, en retard, effectuée).
- Partage d'un relevé texte par le menu Android.
- Stockage local par SharedPreferences (JSON) ; aucune permission Internet.

## Limites
- Les sources n'ont pas été compilées ni exécutées dans l'environnement de création, qui ne dispose ni du SDK Android ni de Gradle. Aucun APK n'est fourni.
- Pas de notifications en arrière-plan, de compte utilisateur, de synchronisation, de photos, de PDF ni d'IA.
- Les dates d'échéance sont saisies manuellement. Aucun calcul réglementaire ni recommandation mécanique automatique.
- Effacer les données de l'application ou la désinstaller peut supprimer les données. La suppression d'un véhicule supprime ses opérations et échéances.
- Ce prototype n'est pas une version prête pour une publication sur Google Play.

## Compilation en ligne avec GitHub Actions
Créer un dépôt privé sur GitHub, puis importer le contenu de ce dossier à la racine du dépôt, y compris `.github/workflows/android.yml`. Si le dossier caché n'est pas importé, créer ce fichier avec le contenu fourni. Dans Actions, ouvrir « Compiler Carnet Auto APK », lancer « Run workflow » si nécessaire. Une fois le travail réussi, télécharger l'artifact « Carnet-Auto-APK » et extraire le fichier APK. Ce workflow est préparé mais n'a pas été exécuté ici. Utilisation soumise aux quotas GitHub Actions.
