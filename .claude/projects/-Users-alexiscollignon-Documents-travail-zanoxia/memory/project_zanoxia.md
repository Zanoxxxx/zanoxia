---
name: ZanoxIA — Architecture et état du projet
description: Structure des 3 repos, stack technique, état du code, commandes de démarrage
type: project
---

SaaS B2B — standard téléphonique IA pour restaurants indépendants (kebab, tacos, fast-food…).
L'IA répond aux appels, prend réservations et commandes selon l'abonnement.

**Why:** Projet en cours de développement initial (mars 2026), code de base généré, connexions API à brancher.
**How to apply:** Toujours vérifier l'état "implémenté vs à faire" avant de coder une feature.

---

## Repos

Tous dans `~/Documents/travail/zanoxia/` :

- `zanoxia-api/` — NestJS + TypeScript strict, Supabase, Railway
- `zanoxia-app/` — React Native 0.81.5 + Expo SDK 54 + Expo Router v6, Zustand + TanStack Query
- `zanoxia-admin/` — Next.js 14 App Router, NextAuth, Tailwind + shadcn/ui, Vercel

Un 4ème repo `zanoxia-kitchen/` est prévu (interface tablette cuisine) mais pas encore commencé.

---

## Commandes de démarrage (3 terminaux)

```bash
cd zanoxia-api && npm run start:dev          # port 3000, Swagger sur /api
cd zanoxia-admin && npm run dev              # port 3001
cd zanoxia-app && npx expo start             # port 8081
```

---

## zanoxia-api — Modules NestJS

auth, restaurants, menu (+ options/choix), reservations, orders, agent (Vapi), subscriptions (Stripe), stocks, calendar (Google), stats, support, admin

Guards : `SupabaseAuthGuard` (JWT → req.userId), `AdminAuthGuard` (+ vérif zanoxia_team)

## zanoxia-app — Écrans

Tabs : Dashboard, Menu, Réservations, Stats, Aide (Support), Paramètres (hors tabs)
Onboarding 4 étapes : infos restaurant → plan → menu → agent vocal
Auth : Supabase (AsyncStorage), Zustand authStore

Couleur principale : `#FF6B35` (orange)

**Non encore implémenté dans l'app :**
- Onglet Commandes (Orders — pour plans Growth/Premium)
- Stocks journaliers
- Notifications push Expo

## zanoxia-admin — Pages

Dashboard (mock-data), Liste restaurants + détail, Tickets support, FAQ, Gestion équipe, Settings
Auth : NextAuth Credentials → Supabase → zanoxia_team

**À faire dans l'admin :**
- Remplacer lib/mock-data.ts par vraies requêtes Supabase
- Guards de rôle sur pages sensibles
- Pipeline commercial conversion trial→payant

---

## Modèle de prix

| Plan | Prix | Appels inclus |
|---|---|---|
| Starter | 79€/mois | 200 |
| Growth | 149€/mois | 400 |
| Premium | 249€/mois | 800 |

Appels supplémentaires : 0,18€/appel. Trial 14 jours, CB obligatoire dès inscription.

---

## Services tiers

- **Supabase** — PostgreSQL + Auth + Realtime + Storage (service role côté server uniquement)
- **Vapi.ai** — orchestration appels inbound
- **ElevenLabs** — TTS français
- **Deepgram** — STT streaming
- **GPT-4o mini** — LLM
- **Stripe** — abonnements récurrents + graduated tiered billing
- **Twilio** — SMS confirmation
- **Google Calendar API** — sync réservations
- **Railway** — hosting API
- **Vercel** — hosting admin
