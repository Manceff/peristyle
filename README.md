# Péristyle

Marketplace de location de vêtements entre créateurs, en production sur [peri-style.com](https://peri-style.com).

Projet client réalisé pour des étudiants en mode de l'École Duperré.

![Page d'accueil de Péristyle](docs/screenshots/peristyle-hero.png)

## Le besoin

Des étudiants de Duperré avaient des armoires pleines de pièces uniques. Des projets d'école, des vêtements de défilé qui ne sortaient jamais d'un placard. Autour d'eux, d'autres créateurs qui auraient bien aimé porter ces pièces le temps d'un événement.

Ils voulaient une plateforme grand public pour louer ces vêtements entre eux, avec gestion des paiements, des cautions et de la messagerie.

## Ce que fait le site

- Publication d'annonces (photos, taille, prix, durée, caution)
- Réservation directe ou demande à laquelle les loueurs répondent
- Messagerie avec contre-propositions structurées
- Paiement Stripe Connect : loyer + caution prélevée, reversement au loueur après remise validée
- Suivi de la location : remise, extension, restitution, avis croisés

Le tout en français.

![Fiche produit Péristyle](docs/screenshots/peristyle-detail.png)

## Stack

React 18 + TypeScript + Vite côté front (Tailwind, shadcn/ui, TanStack Query). Supabase côté back (PostgreSQL avec RLS), avec 9 Edge Functions Deno pour la logique métier et l'intégration Stripe Connect. Hébergement Vercel.
