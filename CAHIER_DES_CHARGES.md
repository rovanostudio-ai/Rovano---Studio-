# Cahier des charges — ROVANO STUDIO

## Objectif
Créer un site vitrine premium, rapide, responsive et bien référencé pour ROVANO STUDIO, avec commandes principalement sur WhatsApp et un véritable espace de gestion partagé avec les partenaires autorisés. Le site doit être exploitable sur téléphone et ordinateur.

## Identité visuelle
- Nom exact : ROVANO STUDIO. Signature : « Vos idées prennent vie ».
- Direction : noir profond, or discret, blanc cassé ; rendu professionnel, élégant, lisible, non surchargé et naturel.
- Conserver une hiérarchie claire, des prix lisibles, des animations légères et de bonnes performances mobiles.
- Ne pas inventer de logos clients, de réalisations, de photos ou de témoignages. Utiliser uniquement les médias fournis par Rovano Studio. Prévoir une galerie vide propre tant que les vrais exemples ne sont pas chargés.

## Positionnement et contenu
- Mettre en avant la création de chansons personnalisées comme service signature : un cadeau émotionnel construit autour du prénom, de l'histoire, des souvenirs et du message du client.
- Présenter les autres services sans détourner le positionnement : logos, flyers, présentations de produits, retouche de photos anciennes, décorations photo d'événements, cartes d'invitation/de fidélité/de visite, calendriers et poèmes.
- Mettre en avant le « pack émotionnel » : chanson personnalisée + décoration photo + carte/invitation + retouche d'une ancienne photo. Ne pas afficher de prix pour ce pack si non validé.
- Les prix doivent être modifiables depuis le tableau de bord. Ne pas inventer de délais ou garanties.

## Coordonnées
- WhatsApp principal : +237 683 612 043 (lien wa.me/237683612043).
- Contacts complémentaires : +237 683 406 209 et +237 682 153 398. Afficher les trois clairement, sans les confondre.
- E-mail : rovanostudio@gmail.com.
- Zone : Douala, Cameroun ; possibilité de demandes à distance.
- Tous les boutons de commande ouvrent une conversation WhatsApp avec un message prérempli et le bon numéro.

## Pages et sections publiques
1. Accueil : proposition de valeur claire, CTA WhatsApp.
2. Chansons personnalisées : fonctionnement, exemples audio réels à ajouter, formules validées et CTA.
3. Services : cartes avec description, prix modifiable et CTA.
4. Réalisations : galerie administrable, images réelles fournies par le propriétaire, catégories et descriptions.
5. Avis clients : afficher uniquement des témoignages authentiques fournis et autorisés ; aucun faux avis.
6. Processus de commande : prise de brief, confirmation du prix/délai, création, validation/livraison.
7. FAQ et contact.

## Tableau de bord multi-utilisateur
- Connexion sécurisée avec Supabase Auth (ou solution équivalente gratuite au démarrage).
- Rôles : propriétaire/administrateur et partenaires avec permissions limitées. Le propriétaire peut inviter, activer/désactiver et retirer les accès des partenaires.
- Modules : services/prix, réalisations et médias, témoignages, textes/FAQ, demandes/commandes et paramètres du site.
- Historique minimal des modifications et confirmation avant suppression.
- Données partagées entre tous les appareils autorisés.
- Sécurité obligatoire : RLS sur chaque table, contrôle des rôles côté serveur/base, validation des entrées, stockage privé lorsque nécessaire. Aucune protection uniquement en JavaScript/localStorage. Aucune clé secrète dans le front-end.

## Commandes
- Les commandes publiques peuvent démarrer sur WhatsApp, sans paiement intégré obligatoire.
- Préremplir le message avec le service choisi et les informations utiles, sans demander de données sensibles.
- Le tableau de bord peut enregistrer et suivre les demandes ajoutées par les membres autorisés.

## Référencement et visibilité
- Titre/meta description uniques, Open Graph, favicon, sitemap.xml, robots.txt, URLs propres, données structurées Organization/LocalBusiness lorsque correctes.
- Cohérence du nom « Rovano Studio », des contacts et de la zone Douala/Bonamoussadi.
- Prévoir Google Search Console et Google Business Profile ; ne pas promettre une apparition immédiate en première position.
- Domaine souhaité : `rovano-studio.com` si disponible et acquis ; ne pas prétendre qu'il est acheté ou connecté sans vérification.

## Hébergement
- Priorité à une solution gratuite ou avec offre gratuite adaptée, compatible avec domaine personnalisé, HTTPS et déploiement Git.
- Fournir des instructions simples pour importer le dépôt, configurer les variables publiques, déployer et connecter le domaine.
- Expliquer clairement les limites des offres gratuites et les éventuels coûts du domaine.

## Critères de validation avant publication
- Tester sur Android et ordinateur, plusieurs tailles d'écran et navigateurs.
- Vérifier chaque bouton WhatsApp, chaque numéro, chaque lien et chaque formulaire.
- Tester les permissions avec un compte partenaire et un compte non autorisé.
- Vérifier que les modifications du tableau de bord sont visibles publiquement après publication et partagées entre appareils.
- Vérifier l'accessibilité, les performances, les images optimisées, l'absence de faux avis et l'absence de données de démonstration.
- Ne jamais annoncer le site comme final tant que l'authentification, la base partagée et les tests ne sont pas terminés.
