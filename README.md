# Mon Bilan de Vie · version 2

## Ce qui change
- Calendrier mensuel avec pastilles et légende de couleurs, navigation et retour à aujourd'hui.
- ⚙️ Paramètres : ajouter, modifier, supprimer et colorer les catégories, y compris les catégories initiales.
- Étoiles cliquables et modifiables à tout moment.
- Préparation du bilan, événements épinglés, liens avec les questions, suivi de progression.
- Sauvegarde automatique des réponses dans Firestore après 700 ms sans frappe.
- Rapport PDF via aperçu imprimable : cases indépendantes pour réponses, événements sélectionnés, événements épinglés et étoiles.

## Installation sur le dépôt GitHub existant
1. Faire une copie du dépôt avant toute modification.
2. Remplacer les fichiers du dépôt avec le contenu du ZIP, en conservant les quatre secrets `VITE_FIREBASE_*` déjà configurés. Le projet garde les chemins `users/{uid}/events` et `users/{uid}/answers` existants.
3. Dans Firebase Console > Firestore Database > Rules, remplacer les règles par `firestore.rules` et cliquer **Publish**. La collection `categories` et la collection `bilanMeta` sont autorisées pour le compte Google unique.
4. Dans GitHub > Actions, vérifier le workflow **Publier le site** et attendre un résultat vert.
5. Tester la connexion, le calendrier, une catégorie, une réponse au bilan et le PDF.

## Firebase
La connexion est réservée à `surfr1982@gmail.com`. Les quatre secrets du dépôt doivent exister : `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_APP_ID`. Le domaine GitHub Pages doit rester autorisé dans Firebase Authentication > Settings > Authorized domains.

## Notes et limites
- Les événements et réponses existants restent dans leurs collections. Les champs ajoutés (`pinned`, `included`, `links`, `topic`) sont facultatifs pour les anciens événements.
- Lorsqu'une catégorie utilisée est supprimée, ses événements sont transférés vers une catégorie existante choisie par l'utilisateur.
- L'aperçu PDF utilise la fonction d'impression du navigateur : choisir « Enregistrer en PDF ».
- Les événements épinglés peuvent apparaître deux fois si les deux cases « événements sélectionnés » et « événements mis en évidence » sont cochées, dans deux sections distinctes.
- L'APK Android produit par le workflow est une version de test. L'authentification Google native sous Capacitor nécessite une intégration complémentaire; le Web est la plateforme à tester d'abord.
- Les modifications sont préparées mais doivent être vérifiées sur votre environnement GitHub/Firebase avant un usage quotidien.
