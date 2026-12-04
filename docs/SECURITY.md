# Vérifications de sécurité avant production

Ce document liste les contrôles à effectuer. Les points non testés ne doivent pas être présentés comme des garanties.

## Authentification et autorisation

- [ ] Vérifier les flux de connexion, expiration de session et déconnexion.
- [ ] Activer RLS sur toutes les tables exposées via l’API Supabase.
- [ ] Tester les politiques avec au moins deux utilisateurs et deux entreprises.
- [ ] Vérifier les droits Storage et les documents privés.
- [ ] Ne pas faire confiance aux identifiants ou rôles stockés côté navigateur.

## Données et opérations métier

- [ ] Rendre les ventes et mouvements de stock atomiques.
- [ ] Ajouter des clés d’idempotence pour les synchronisations hors ligne.
- [ ] Gérer les échecs partiels sans perdre les éléments de la file.
- [ ] Vérifier les contraintes de cohérence entre ventes, produits et entreprise.
- [ ] Mettre en place sauvegardes et procédure de restauration testée.

## Front-end

- [ ] Éviter d’injecter des données non fiables avec `innerHTML`.
- [ ] Valider les URL utilisées dans les attributs `src`.
- [ ] Éviter `localStorage.clear()` à la déconnexion ; supprimer uniquement les clés appartenant à l’application et préserver les données hors ligne nécessaires selon une politique explicite.
- [ ] Ne pas utiliser de fallback d’identité provenant du stockage local.
- [ ] Vérifier les dépendances externes et leur version.

## Vie privée et communication

- [ ] Vérifier les durées de conservation réellement configurées.
- [ ] Vérifier les lieux et prestataires de traitement des données.
- [ ] Vérifier les adresses de contact publiées.
- [ ] Ne pas annoncer de niveau TLS, chiffrement au repos, certification ou conformité sans preuve.
- [ ] Définir la procédure d’accès, export et suppression des données.

## Points déjà repérés dans une première lecture statique

- `js/offline.js` utilise un identifiant utilisateur de secours depuis LocalStorage. Cette valeur ne doit jamais être considérée comme une autorité.
- `js/auth-check.js` et `js/settings-manager.js` construisent certains fragments HTML avec des valeurs issues du stockage local. Ces injections doivent être remplacées par des API DOM sûres et des validations d’URL.
- `js/auth-check.js` utilise `localStorage.clear()` lors de la déconnexion, ce qui peut effacer des préférences et des files hors ligne.
- Les fichiers de synchronisation hors ligne doivent être revus pour l’identité, l’idempotence, les doublons et les erreurs partielles.
- Les opérations vente + stock doivent être garanties atomiques côté base.

Cette liste est issue d’une lecture statique partielle du dépôt. Elle ne remplace pas un audit complet du schéma Supabase, des politiques RLS, du Storage et des parcours exécutés.
