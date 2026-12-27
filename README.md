# CRM.studio — Gestion des contacts et suivi du risque

Un projet personnel de développement full-stack : centraliser les fiches clients, leurs informations de contact et leur niveau de risque dans une interface web, puis transformer ces données en indicateurs simples.

L'application a d'abord été réalisée en PHP/MySQL (version conservée dans `old_php_version/`), puis portée vers Next.js, TypeScript et Supabase.

## Aperçu et démonstration

![Capture réelle du CRM, trois clients fictifs](docs/CRM_Capture_Clients.png)

[▶ Voir la démonstration (50 secondes)](docs/CRM_Demo.gif)

*Montage de captures issues d'un test réel de l'application locale, avec données fictives et une API PostgREST simulée en mémoire. Aucun accès à une base de production ; la persistance PostgreSQL réelle n'est pas validée par ce test.*

## Fonctionnalités

- Consulter les clients, leurs coordonnées et leur niveau de risque.
- Créer et modifier une fiche avec un formulaire commun, des champs obligatoires et un état de chargement.
- Retrouver les données dans une table PostgreSQL via Supabase.
- Visualiser la répartition des risques, les villes les plus représentées et les taux de complétude des coordonnées.
- Accéder à un espace de démonstration avec session et déconnexion.

La suppression existe côté serveur, mais n'est pas exposée par un bouton dans la liste actuelle.

## Technologies

| Couche | Technologies |
| --- | --- |
| Interface | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Logique serveur | Next.js Server Actions |
| Données | Supabase JS, API PostgREST, PostgreSQL |
| Outils | Git, npm, ESLint, configuration Vercel |

## Architecture

```mermaid
flowchart LR
    A["Formulaire React"] -->|"ClientFormData"| B["Server Actions"]
    B -->|"insert / update / select"| C["Client Supabase"]
    C --> D[("PostgreSQL · clients")]
    D --> C
    C --> B
    B -->|"succès : revalidation puis redirection"| E["Liste des clients"]
    B -->|"erreur : retour au formulaire"| A
    E --> F["Tableau analytique"]
```

- [`src/components/ClientForm.tsx`](src/components/ClientForm.tsx) : collecte des champs, création/modification, chargement et gestion des erreurs.
- [`src/app/actions/clientActions.ts`](src/app/actions/clientActions.ts) : lecture, création, modification et suppression des clients côté serveur.
- [`src/lib/supabaseClient.ts`](src/lib/supabaseClient.ts) : connexion serveur à Supabase.
- [`src/types/client.ts`](src/types/client.ts) : types partagés pour les données d'une fiche.
- [`src/app/analytiques/page.tsx`](src/app/analytiques/page.tsx) : calcul des indicateurs de risque, de localisation et de qualité des données.

## Focus technique — ne pas annoncer un enregistrement qui a échoué

Une fiche peut être validée par le navigateur mais refusée par le service de données (contrainte de base, erreur réseau ou autre erreur d'écriture). Afficher la liste comme si l'enregistrement était réussi induirait l'utilisateur en erreur.

L'implémentation actuelle distingue les deux issues :

1. La Server Action attend la réponse de Supabase et vérifie `error`.
2. En cas d'échec, elle renvoie le message d'erreur ; le composant React le présente et reste sur le formulaire.
3. En cas de succès seulement, `revalidatePath('/')` invalide la vue de liste et `redirect('/')` revient à la liste actualisée.

Lors du test documenté ci-dessus, le service de test a renvoyé un HTTP 503 à la première tentative : le formulaire a affiché l'erreur et conservé les champs saisis. Une seconde tentative a renvoyé HTTP 201 ; la liste et le tableau analytique sont passés de deux à trois fiches, et la nouvelle fiche n'est apparue qu'une seule fois. Cette vérification couvre le parcours applicatif local, pas une base PostgreSQL réelle. Voir le [code du formulaire et des actions serveur](https://github.com/aminuw/projetCRM/commit/c9c284a3992571585722ab14cf65abb93f9e7ff8).

## Installation locale

Pré-requis : Node.js 20.9+ (ou une version LTS compatible avec Next.js 16), npm et un **projet Supabase de test**, sans données personnelles.

```bash
git clone https://github.com/aminuw/projetCRM.git
cd projetCRM
npm ci
```

Créer un fichier `.env.local` (non versionné) avec les paramètres de l'environnement de test :

```env
SUPABASE_URL=<url-du-projet-test>
SUPABASE_SERVICE_ROLE_KEY=<clé-serveur-du-projet-test>
CRM_ADMIN_EMAIL=<email-de-test>
CRM_ADMIN_PASSWORD=<mot-de-passe-de-test>
CRM_SESSION_SECRET=<secret-long-indépendant>
```

Les valeurs sont des exemples de noms de variables : **ne jamais publier les clés ni les secrets** et ne pas connecter un environnement de production à ce prototype.

Le projet attend une table `clients`. Exemple de schéma compatible à créer dans le projet de test :

```sql
create table clients (
  id bigint generated always as identity primary key,
  nom text not null,
  prenom text not null,
  tel text,
  adresse text,
  "codePostal" text,
  ville text,
  mail text,
  risque text check (risque in ('Faible', 'Moyen', 'Élevé')),
  commentaire text
);
alter table clients enable row level security;
```

Puis lancer l'application :

```bash
npm run dev
# http://localhost:3000
```

Commande de vérification : `npm run lint`. La configuration permet également `npm run build` et `npm start`.

## État du projet et améliorations envisagées

Ce CRM est un prototype pédagogique, non un produit de gestion de données sensibles prêt pour la production. Les axes de progression incluent le renforcement de l'authentification et des contrôles d'accès serveur, la validation des données côté serveur, l'amélioration de la gestion des erreurs de lecture, des migrations SQL versionnées et des tests automatisés d'intégration.

## Auteur

Amine Agnaou · [Portfolio](https://amine-agnaou.vercel.app) · [LinkedIn](https://www.linkedin.com/in/amineagnaou/) · [GitHub](https://github.com/aminuw)
