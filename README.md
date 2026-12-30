# TontApp

**Application de gestion de tontines**

[**Essayer la démo**](https://fils-kris.github.io/tontapp-demo/) · [Portfolio](https://portfolio-kris-memiaghe.onrender.com)

![TontApp](screenshots/tontapp-web.webp)

## Le besoin

Une tontine repose sur la confiance. Quand tout passe par un cahier ou une discussion de groupe, il devient difficile de savoir qui est à jour.

## Fonctionnalités

- Cotisations, ordre de passage et tirage au sort
- Validation des paiements en espèces
- Score de confiance des membres
- Messagerie et espace d'administration

## Architecture du projet complet

```mermaid
flowchart LR
  W[Web React] --> A[API Fastify]
  M[Mobile Expo] --> A
  A --> P[(PostgreSQL via Prisma)]
  A --> R[(Redis)]
```

**Technologies :** React, TypeScript, Tailwind CSS, Fastify, Prisma, PostgreSQL, Redis, Expo.

## Ce que contient ce dépôt

La version de démonstration de l'interface, déjà compilée. L'application est pensée pour le téléphone. Membres et montants sont fictifs, aucun paiement n'est réel.

Le code source et le serveur ne sont pas publiés ici. Ce dépôt ne contient ni base de données, ni clé, ni donnée d'utilisateur.

## Lancer en local

Avec Node.js installé :

```bash
git clone https://github.com/Fils-kris/tontapp-demo.git
cd tontapp-demo
npx serve .
```

## Droits

Contenu présenté à titre de démonstration. Tous droits réservés à ses auteurs.
