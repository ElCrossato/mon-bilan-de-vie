# Mon Bilan de Vie

Application React + Firebase, avec journal d'événements, filtres, étoiles, bilan annuel et export PDF via impression du navigateur.

## Firebase
1. Créer un projet sur https://console.firebase.google.com/.
2. Ajouter une application Web dans les paramètres du projet et relever `apiKey`, `authDomain`, `projectId`, `appId`.
3. Dans Authentication > Sign-in method, activer Google. Dans Settings > Authorized domains, ajouter le domaine GitHub Pages `elcrossato.github.io` (ou votre domaine réel).
4. Créer Firestore Database, puis copier le contenu de `firestore.rules` dans Firestore > Rules et publier. Les règles n'autorisent que le compte Google indiqué.

## GitHub
1. Créer un dépôt `mon-bilan-de-vie` et y téléverser **tout le contenu** de ce ZIP, y compris `.github`.
2. Settings > Secrets and variables > Actions > New repository secret : créer les 4 secrets `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_APP_ID` avec les valeurs Firebase.
3. Settings > Pages > Build and deployment > Source : **GitHub Actions**.
4. Actions > Publier le site > Run workflow (ou pousser un commit).
5. Ouvrir l'adresse GitHub Pages indiquée par le workflow. Le `base` Vite est relatif pour fonctionner dans un sous-dossier GitHub Pages.

## Android
Actions > APK Android de test > Run workflow. Télécharger l'artefact `mon-bilan-de-vie-debug-apk` puis installer l'APK de test. **Attention** : la connexion Google par popup peut ne pas fonctionner dans la WebView Capacitor Android. Pour une connexion native fiable, une intégration Google Sign-In native et ses identifiants OAuth Android doivent être ajoutés avant usage réel. Cet APK est donc une version de test, pas une version Android validée. Ne pas diffuser ni utiliser comme APK définitif. Une signature de production permanente est aussi nécessaire pour les mises à jour.

## Développement local
Copier `.env.example` vers `.env`, remplir les quatre valeurs, puis `npm install` et `npm run dev`.

## Notes
- Les réponses sont sauvegardées en quittant un champ, les événements en cliquant Enregistrer.
- Pour un PDF, utiliser le bouton d'aperçu puis « Imprimer / Enregistrer en PDF ».
- Les événements sont inclus par défaut; « Tout décocher » permet de choisir ceux à inclure. Cette sélection reste locale à la session et n'est pas synchronisée.
- Ne jamais mettre de clé privée ou de fichier keystore dans le dépôt.
- Le texte des exercices est une adaptation structurée du cahier fourni, sans ses images ni sa mise en page.

## Mise à jour catégories
- Publier à nouveau le contenu de `firestore.rules` dans Firebase > Firestore Database > Rules : les catégories personnalisées utilisent la collection `categories`.
- Les cinq catégories de base sont Finances, Santé, Voyages, Sport et Activités.
- Les événements antérieurs sans catégorie restent visibles avec l'étiquette « Sans catégorie ».
- Les catégories personnalisées sont synchronisées dans Firebase. Une catégorie utilisée ne peut être supprimée sans reclasser ses événements.
- Le filtre du bilan sert à examiner les événements; l'export PDF inclut tous les événements cochés.
