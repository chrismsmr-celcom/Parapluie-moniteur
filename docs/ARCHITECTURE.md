# Architecture du dépôt

## 1. État observé

L’application est actuellement un front-end statique HTML/CSS/JavaScript. Les pages HTML sont à la racine, les scripts partagés sont dans `js/`, les styles sont répartis entre `UI/` et les pages, et les ressources sont dans `assets/`.

Cette organisation est fonctionnelle pour une première version, mais elle rend les dépendances difficiles à comprendre et augmente le risque de régression lors d’un déplacement de fichiers.

## 2. Structure cible proposée

La cible est une organisation progressive par couche et par domaine :

```text
/
├── index.html
├── pages/
│   ├── dashboard.html
│   ├── sales.html
│   ├── inventory.html
│   ├── expenses.html
│   ├── staff.html
│   ├── clients.html
│   ├── history.html
│   ├── reporting.html
│   └── settings.html
├── legal/
│   ├── privacy.html
│   ├── terms.html
│   └── mentions.html
├── assets/
│   ├── images/
│   ├── icons/
│   └── manifest.webmanifest
├── styles/
│   ├── base.css
│   ├── layout.css
│   ├── components/
│   └── pages/
├── src/
│   ├── app/
│   │   ├── bootstrap.js
│   │   └── config.js
│   ├── core/
│   │   ├── supabase.js
│   │   ├── auth/
│   │   ├── tenancy/
│   │   ├── errors/
│   │   └── security/
│   ├── modules/
│   │   ├── sales/
│   │   ├── inventory/
│   │   ├── expenses/
│   │   ├── staff/
│   │   ├── clients/
│   │   └── reporting/
│   ├── shared/
│   │   ├── ui/
│   │   ├── utils/
│   │   └── storage/
│   └── offline/
│       ├── queue/
│       └── sync/
├── supabase/
│   ├── migrations/
│   ├── seed.sql
│   └── tests/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
├── sw.js
└── README.md
```

Cette arborescence est une cible, pas la description de fichiers déjà présents.

## 3. Règles de responsabilité

- **pages/** : structure HTML et points de montage ; pas de logique métier complexe.
- **styles/** : styles partagés et styles propres à une page.
- **src/core/** : initialisation Supabase, authentification, contexte d’entreprise, gestion des erreurs et contrôles transverses.
- **src/modules/** : logique métier isolée par domaine.
- **src/shared/** : composants et fonctions génériques sans dépendance métier.
- **src/offline/** : stockage local, file d’attente, synchronisation et résolution de conflits.
- **supabase/migrations/** : historique versionné du schéma, contraintes, fonctions et politiques RLS.
- **supabase/tests/** : tests SQL des autorisations et de l’isolation des tenants.
- **tests/** : tests navigateur et tests des flux métier.

## 4. Stratégie de migration

Ne pas déplacer tous les fichiers en une seule opération.

1. Ajouter les documents d’architecture et définir les conventions.
2. Ajouter les migrations Supabase et les tests RLS sans toucher aux pages.
3. Extraire les services métier domaine par domaine, en gardant temporairement les chemins historiques.
4. Extraire les styles communs.
5. Déplacer les pages seulement lorsque les chemins relatifs, liens internes, scripts, manifest et service worker sont couverts par des tests.
6. Supprimer les anciens fichiers uniquement après vérification qu’ils ne sont plus référencés.

## 5. Conventions

- Noms de fichiers en kebab-case.
- Un module métier par dossier.
- Pas de nouvelle variable globale si un module ou un namespace explicite peut être utilisé.
- Les fonctions d’accès aux données doivent centraliser les filtres métier, mais RLS reste l’autorité de sécurité.
- Les erreurs Supabase doivent être propagées et traitées explicitement.
- Les opérations financières et de stock qui doivent être atomiques doivent être exécutées dans une transaction côté base de données ou via une fonction RPC contrôlée.
