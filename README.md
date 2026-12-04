# Moniteo

Moniteo est une application web de gestion d’activité destinée aux petites entreprises. Le dépôt contient actuellement une application front-end en HTML, CSS et JavaScript vanilla, avec une intégration Supabase côté navigateur.

> **État du projet :** application en évolution. Cette documentation décrit la structure observée dans le dépôt. Elle ne constitue pas une certification de sécurité ni une garantie que chaque fonctionnalité est prête pour un usage de production.

## Fonctionnalités présentes dans l’interface

Les pages du dépôt couvrent les domaines suivants :

- Tableau de bord et indicateurs d’activité.
- Ventes et historique.
- Gestion du stock et des produits.
- Dépenses.
- Personnel.
- Clients.
- Paramètres et préférences.
- Rapports et exports.
- Pages d’aide, conditions et confidentialité.

La présence d’une page ou d’un écran ne garantit pas que tous ses flux sont finalisés. Certaines données et opérations peuvent encore dépendre du stockage local ou de la configuration Supabase.

## Stack technique

- HTML5 et CSS3.
- JavaScript vanilla, sans framework front-end déclaré.
- Supabase JS pour l’authentification et l’accès aux données.
- LocalStorage pour certaines préférences et files d’attente hors ligne.
- Chart.js, jsPDF et html2canvas sont utilisés par certaines vues pour les graphiques et exports.

## Démarrage local

### Prérequis

- Git.
- Un navigateur moderne.
- Un projet Supabase configuré pour l’application.
- Un serveur HTTP local. L’ouverture directe des fichiers avec `file://` n’est pas recommandée, notamment à cause des modules navigateur, du service worker et des appels réseau.

### Installation

```bash
git clone https://github.com/chrismsmr-celcom/Parapluie-moniteur.git
cd Parapluie-moniteur
```

Démarrer un serveur statique depuis la racine du dépôt. Par exemple, avec Python :

```bash
python -m http.server 8000
```

Puis ouvrir [http://localhost:8000](http://localhost:8000).

Il est également possible d’utiliser l’extension Live Server de VS Code.

## Configuration Supabase

Le client Supabase est initialisé dans `js/supabase-config.js`.

Le navigateur utilise une **clé anon/publishable**. Cette clé est conçue pour être exposée dans une application cliente ; elle ne remplace jamais les règles d’accès. La sécurité des données dépend principalement de politiques RLS correctement activées et testées sur chaque table et bucket.

Avant d’utiliser l’application avec des données réelles :

1. Vérifier que le projet Supabase correspond à l’environnement voulu.
2. Configurer le fournisseur d’authentification utilisé par l’application.
3. Vérifier les tables et colonnes réellement attendues par les scripts.
4. Activer et tester Row Level Security (RLS) sur toutes les tables exposées.
5. Vérifier les politiques Storage pour les fichiers et justificatifs.
6. Ne jamais placer de clé `service_role`, mot de passe ou secret serveur dans le code front-end.

Aucun fichier de migration SQL n’est actuellement présent dans le dépôt. Le schéma et les politiques Supabase doivent donc être documentés et versionnés avant de considérer l’installation comme reproductible.

## Mode hors ligne

Le dépôt contient des mécanismes de mise en file locale dans `js/offline-manager.js` et `js/offline.js`. Ils ne doivent pas être considérés comme une synchronisation transactionnelle garantie.

Avant un usage réel, il faut notamment traiter :
- l’identité du compte propriétaire de chaque élément en attente ;
- l’idempotence pour éviter les doublons après une nouvelle tentative ;
- les conflits de modification ;
- la conservation des éléments en cas d’échec partiel ;
- la séparation des files entre utilisateurs et entreprises.

Ne jamais utiliser une valeur `user_id` ou `organization_id` stockée dans LocalStorage comme preuve d’autorisation.

## Structure actuelle

Le dépôt utilise encore une structure principalement plate :

```text
.
├── index.html
├── dashboard.html
├── sales.html
├── inventory.html
├── expenses.html
├── staff.html
├── clients.html
├── history.html
├── reporting.html
├── setting.html
├── aide.html
├── condition.html
├── confidentialite.html
├── mentions.html
├── UI/
├── assets/
├── js/
│   ├── auth-check.js
│   ├── common.js
│   ├── offline-manager.js
│   ├── offline.js
│   ├── settings-manager.js
│   └── ...
└── sw.js
```

La structure cible proposée et les règles de migration sont décrites dans [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Multi-tenant et isolation des données

Le multi-tenant est une **évolution à mettre en place**, pas une garantie que l’application offre déjà. La cible est qu’une entreprise (tenant) possède ses données et que les utilisateurs y accèdent selon leurs appartenances et rôles.

La conception proposée, les politiques de sécurité attendues et le plan de migration sont décrits dans [docs/TENANCY.md](docs/TENANCY.md).

Tant que les migrations SQL, contraintes, politiques RLS et tests d’isolation ne sont pas en place, ne pas considérer l’isolation inter-entreprises comme validée.

## Sécurité et données personnelles

Les pages légales doivent refléter les pratiques réellement déployées. Les durées de conservation, certifications, protocoles précis, rôles de responsable/sous-traitant et coordonnées de contact doivent être confirmés avant publication. Ne pas annoncer un chiffrement, une rétention ou une conformité qui n’a pas été vérifiée.

Consulter [docs/SECURITY.md](docs/SECURITY.md) pour la liste des vérifications préalables à la production.

## Contribution

1. Créer une branche dédiée.
2. Garder les changements petits et ciblés.
3. Ne pas déplacer les pages tant que leurs liens, scripts, styles, service worker et chemins d’assets ne sont pas adaptés.
4. Tester les parcours d’authentification, lecture/écriture, mode hors ligne et déconnexion.
5. Ne jamais committer de secrets.

## Licence

Aucun fichier de licence n’est actuellement présent dans le dépôt. Les conditions de réutilisation du code doivent être clarifiées avant toute distribution sous licence open source.
