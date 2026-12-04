# Conception multi-tenant

## Statut

Le dépôt contient actuellement des requêtes filtrées par `user_id` dans plusieurs vues. Cela ne suffit pas à établir une isolation multi-entreprises. Aucun dossier de migrations SQL versionnées n’est présent dans le dépôt au moment de la rédaction.

Ce document définit la cible. Il ne prétend pas que le multi-tenancy est déjà implémenté.

## 1. Modèle de données cible

- `organizations` : une entreprise/tenant.
- `organization_memberships` : association entre un utilisateur Supabase Auth et une entreprise, avec un rôle.
- `profiles` : profil utilisateur, sans servir d’autorité d’accès aux données métier.
- Tables métier : chaque ligne appartient à une entreprise via `organization_id`.
- `audit_logs` : événements importants, rattachés à l’entreprise et à l’acteur lorsque cela est nécessaire.

Rôles initiaux recommandés :
- `owner` : contrôle de l’entreprise et gestion des membres.
- `admin` : administration opérationnelle.
- `manager` : gestion des domaines autorisés.
- `member` : accès limité aux fonctions nécessaires.

Les permissions doivent être définies par action et domaine ; le nom du rôle seul ne doit pas remplacer les politiques RLS.

## 2. Règles de sécurité non négociables

1. Le tenant actif doit être validé à partir d’une appartenance persistée côté serveur.
2. Toute table contenant des données d’entreprise doit avoir RLS activé.
3. Les politiques doivent vérifier l’appartenance à `auth.uid()` et l’entreprise de la ligne.
4. Un identifiant d’entreprise fourni par le navigateur est un sélecteur, jamais une preuve d’autorisation.
5. `user_id`, `organization_id`, rôle et propriétaire ne doivent jamais être acceptés aveuglément depuis LocalStorage ou un formulaire.
6. Les opérations sensibles doivent vérifier les droits au niveau de la base, y compris les insertions, mises à jour, suppressions et lectures.
7. Les fichiers Storage doivent être cloisonnés par entreprise et protégés par des politiques Storage ; éviter les URL publiques pour les documents privés.
8. Les contraintes relationnelles doivent empêcher les références croisées entre deux entreprises.
9. Les tests doivent démontrer qu’un utilisateur de l’entreprise A ne peut ni lire ni modifier les données de l’entreprise B.
10. Une erreur d’autorisation doit échouer de manière fermée.

## 3. Schéma conceptuel

```text
auth.users
    │
    ├── profiles
    │
    └── organization_memberships ─── organizations
                                        │
                                        ├── sales
                                        ├── inventory
                                        ├── expenses
                                        ├── staff
                                        ├── clients
                                        ├── settings
                                        └── audit_logs
```

Chaque table métier doit porter `organization_id`. Pour les relations entre tables métier, préférer des clés étrangères composites qui incluent `organization_id`, afin d’empêcher qu’une vente d’une entreprise référence un produit d’une autre.

## 4. Fonction d’appartenance

Les politiques RLS devraient s’appuyer sur une fonction SQL stable et sécurisée qui vérifie qu’un utilisateur appartient à l’organisation ciblée. Cette fonction doit être conçue avec attention aux privilèges `SECURITY DEFINER`, au `search_path` et aux droits d’exécution.

Ne pas copier une politique générique sans l’adapter à chaque table et à chaque opération.

## 5. Migration depuis le modèle user_id

La migration doit être progressive et réconciliée avec le schéma réel :

1. Inventorier les tables, colonnes, clés étrangères, triggers, vues, fonctions et politiques RLS existantes.
2. Déterminer comment les données actuelles correspondent à une entreprise. Ne pas supposer qu’un utilisateur équivaut toujours à une entreprise.
3. Créer les organisations et memberships.
4. Ajouter `organization_id` nullable aux tables métier.
5. Backfiller chaque ligne à partir d’une correspondance vérifiée.
6. Contrôler les lignes orphelines et les associations ambiguës.
7. Ajouter contraintes, index et clés étrangères composites.
8. Rendre `organization_id` obligatoire.
9. Activer et tester les politiques RLS et Storage.
10. Adapter les requêtes front-end pour sélectionner le contexte d’entreprise, tout en laissant la base vérifier l’autorisation.
11. Ajouter des tests de non-régression et tests négatifs multi-utilisateurs.
12. Ne retirer les anciens filtres `user_id` qu’après validation complète.

Ne pas exécuter de backfill automatique si plusieurs utilisateurs peuvent appartenir à la même entreprise ou si les données historiques ne permettent pas d’identifier le tenant sans ambiguïté.

## 6. Tests d’acceptation minimaux

- Un utilisateur membre de A peut lire les données autorisées de A.
- Le même utilisateur ne peut pas lire les données de B, même en connaissant les UUID.
- Un utilisateur de A ne peut pas insérer une ligne avec le `organization_id` de B.
- Un utilisateur de A ne peut pas modifier ou supprimer une ligne de B.
- Un membre retiré perd immédiatement l’accès.
- Un utilisateur sans membership n’accède à aucune donnée métier.
- Les rôles limités ne peuvent pas effectuer les actions réservées à owner/admin.
- Les fichiers privés d’une entreprise ne sont pas accessibles depuis une autre.
- Les requêtes hors ligne ne peuvent pas être synchronisées sous une autre identité.
- Les opérations de vente et de décrément de stock restent atomiques et idempotentes.

## 7. Décision préalable

Avant d’écrire les migrations, récupérer le schéma Supabase réel et les politiques RLS actuellement déployées. Le dépôt seul ne contient pas ces informations. Toute migration écrite sans cet inventaire risquerait de casser les données ou de créer une fausse impression de sécurité.
