# Péristyle

> Marketplace de location de vêtements entre créateurs, conçue et développée pour des étudiants en mode de l'École Duperré. Site en production à [peri-style.com](https://peri-style.com), déployé sur Vercel, paiements Stripe Connect, backend Supabase.

---

## En une lecture diagonale

- **Contexte** — projet client, conçu pour des étudiants en mode de l'École Duperré (Paris)
- **Périmètre** — marketplace peer-to-peer, prêt et location de pièces de mode entre créateurs
- **Statut** — en production, ouvert au public sur [peri-style.com](https://peri-style.com)
- **Stack** — React + TypeScript + Vite côté front, Supabase + Stripe Connect côté back
- **Particularité** — Stripe Connect complet avec gestion des dépôts, extensions de location et reversement aux loueurs

---

## L'origine du projet

Une équipe d'étudiants en mode de l'École Duperré m'a contacté avec un besoin clair : ils observaient autour d'eux des armoires saturées de pièces uniques — des projets d'école, des expérimentations textiles, des vêtements de défilé — qui ne sortaient jamais d'un placard. Le double constat tenait en deux phrases : il existe une offre dormante de vêtements de qualité chez les créateurs, et il existe une demande latente chez d'autres créateurs et étudiants qui aimeraient porter ces pièces ponctuellement, le temps d'un événement, sans devoir les acheter.

Le besoin s'est traduit en une commande nette : une marketplace en ligne, accessible au grand public, où un créateur peut publier une pièce à la location, recevoir des demandes, accepter ou refuser, encaisser le paiement, et où le locataire peut découvrir, réserver, payer une caution, recevoir et restituer la pièce — le tout en respectant un cadre juridique et financier propre.

J'ai abordé la mission comme une commande end-to-end : depuis l'identité visuelle jusqu'à la passerelle de paiement, en passant par la modération, la messagerie et le tableau de bord du loueur. L'objectif n'était pas de prouver une compétence technique mais de livrer un produit que les fondatrices pouvaient présenter à leurs premiers utilisateurs sans dépendre de moi pour faire fonctionner la plateforme au quotidien.

---

## Ce que fait l'outil

Le site fonctionne comme une marketplace classique, avec quelques particularités liées au métier de la location :

- **Publier une pièce** — un créateur dépose une annonce avec photos, description, taille, fourchette de prix, durée minimale et caution
- **Demander une pièce** — un utilisateur peut soit réserver directement à partir d'une annonce, soit publier une demande à laquelle les créateurs peuvent répondre
- **Négocier** — les deux parties échangent en messagerie, peuvent envoyer des contre-propositions structurées (prix, durée), et acter une réservation finale
- **Payer** — Stripe Connect prélève au locataire le loyer et la caution, le loyer est acheminé au loueur après validation de la remise
- **Suivre la location** — confirmation de la remise, traçabilité de l'état de la pièce, demande d'extension si nécessaire avec paiement complémentaire
- **Conclure** — restitution validée par les deux parties, libération de la caution, possibilité de laisser un avis

L'application est en français, dans une logique de proximité avec la communauté de mode parisienne ciblée à l'origine.

---

## Architecture technique

**Frontend** — React 18 + TypeScript, bundlé par Vite. Stylage Tailwind + shadcn/ui (composants Radix). Gestion d'état serveur via TanStack React Query. Routage React Router. Internationalisation via context React.

**Backend** — Supabase (PostgreSQL avec Row-Level Security activée sur l'ensemble des tables). Pas de serveur applicatif dédié : toute la logique métier vit dans des **Edge Functions Deno** déployées sur Supabase.

**Paiements** — Stripe Connect, en mode plateforme. Les loueurs s'onboardent en Stripe Connected Accounts ; la plateforme prélève une commission sur chaque réservation. Gestion fine des cycles : Checkout, capture différée des dépôts de garantie, paiement d'extensions, webhooks pour synchroniser le statut côté Supabase.

**Hébergement** — Vercel pour le front (SPA), Supabase pour le back, domaine personnalisé `peri-style.com`.

### Edge Functions Supabase

| Fonction | Rôle |
|---|---|
| `stripe-connect` | Onboarding du loueur sur Stripe Connect |
| `create-checkout` | Création des sessions de paiement Stripe |
| `create-booking` | Création de la réservation côté Supabase |
| `confirm-booking` | Cycle de vie d'une réservation (remise, retour, validation) |
| `stripe-webhook` | Réception et traitement des événements Stripe |
| `pay-extension` | Paiement d'une prolongation de location |
| `capture-deposit` | Capture d'une caution mise en hold |
| `fix-missing-payment-intents` | Recovery automatique en cas d'incohérence |
| `cleanup-stripe-account` | Nettoyage Stripe à la suppression d'un compte |

### Modèle de données

Les tables principales : `profiles`, `offers`, `requests`, `bookings`, `rental_extensions`, `rental_proposals`, `conversations`, `messages`, `reviews`, `saved_items`, `payout_details`, `portfolio_images`, `follows`. Toutes sont sous RLS, avec des policies adaptées au rôle (locataire, loueur, public).

---

## Stack résumée

| Couche | Outil |
|---|---|
| Front | React 18, TypeScript, Vite |
| Style | Tailwind CSS, shadcn/ui (Radix) |
| État serveur | TanStack React Query |
| Backend & DB | Supabase (PostgreSQL + RLS) |
| Logique serveur | Supabase Edge Functions (Deno) |
| Paiements | Stripe Connect |
| Hébergement | Vercel (front), Supabase (back) |
| Domaine | peri-style.com |

---

## Pourquoi le repo est privé

Péristyle est un produit en exploitation, avec des utilisatrices et utilisateurs réels et des données de paiement actives. Le code n'a pas vocation à être public. Le présent dépôt sert de référence interne pour les évolutions à venir et pour la documentation à destination des fondatrices. Le site lui-même est, lui, totalement public — c'est la vitrine du projet.

---

## Auteur

**Mancef Ferrah** — étudiant en master, candidat à un stage d'AI Engineer.
Mission réalisée en autonomie pour un projet client.
