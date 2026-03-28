# ZanoxIA — Contexte Projet Complet

## Vue d'ensemble

ZanoxIA est un SaaS B2B : un standard téléphonique IA destiné aux restaurants
indépendants (kebab, tacos, fast-food, restaurants traditionnels...).
Les clients appellent le restaurant, un agent IA répond, prend les réservations
et/ou les commandes selon l'abonnement souscrit.

Le restaurateur gère tout depuis une app mobile (zanoxia-app).
Les commandes passées par l'IA arrivent en temps réel sur une tablette en cuisine
(zanoxia-kitchen — 4ème dépôt, développement futur, NE PAS inclure ici).
L'équipe ZanoxIA gère tous les clients depuis un dashboard web (zanoxia-admin).

---

## Dépôts

```
ZanoxIA/
  ├── zanoxia-api/      Backend NestJS — Railway
  ├── zanoxia-app/      App mobile restaurateur — Expo EAS
  ├── zanoxia-admin/    Dashboard web équipe ZanoxIA — Vercel
  └── CONTEXT.md        Ce fichier
```

Trois dépôts Git séparés. Pas de monorepo.

---

## Stack technique

### Backend (zanoxia-api)
- NestJS + TypeScript strict
- Déployé sur Railway (Hobby $5/mois en dev, pas de cold start)
- En dev local : ngrok pour exposer localhost aux webhooks Vapi et Stripe

### App mobile restaurateur (zanoxia-app)
- React Native 0.81.5 + Expo SDK 54 + Expo Router v6
- TypeScript strict
- **Dark mode exclusif** — fond `#08080F`, surface `#121220`, surface élevée `#1A1A2E`
- **Accent principal** : ambre chaud `#E8914D` (premium, restaurant-approprié)
- **Palette sémantique dark** : success `#34D399`, warning `#FBBF24`, error `#F87171`, info `#60A5FA`
- **Texte** : primaire `#EEEEF5`, secondaire `#6868A0`, muet `#404060`
- **Bordures** : `#232340` (standard), `#353560` (fort)
- Statistiques mises en avant : hero card avec grande valeur, grilles de métriques, heatmap activité

### Dashboard admin (zanoxia-admin)
- Next.js 14 (App Router) + TypeScript strict
- Déployé sur Vercel (gratuit)
- TailwindCSS + shadcn/ui
- TanStack Query v5 + React Hook Form + Zod
- Supabase service role côté serveur uniquement (Server Components)

### Base de données
- Supabase (PostgreSQL + Auth + Realtime + Storage)
- Free tier en développement, Pro ($25/mois) en production

### Pipeline vocal IA
- Vapi.ai — orchestration des appels inbound
- ElevenLabs — Text-to-Speech réaliste (voix française)
- Deepgram — Speech-to-Text (streaming, ~300ms)
- GPT-4o mini — LLM (~500ms, sweet spot rapidité/prix)
- Latence totale visée : < 1.5 secondes

### Services tiers
- Stripe — abonnements récurrents + appels supplémentaires
- Twilio — SMS de confirmation (restaurateur + client)
- Google Calendar API — synchronisation des réservations
- Expo Notifications — push notifications restaurateur

---

## Modèle de prix ZanoxIA

### Abonnements mensuels

| Plan    | Prix      | Appels inclus | Fonctionnalités                          |
|---------|-----------|---------------|------------------------------------------|
| Starter | 79€/mois  | 200 appels    | Réservations uniquement                  |
| Growth  | 149€/mois | 400 appels    | Réservations + Commandes click & collect |
| Premium | 249€/mois | 800 appels    | Réservations + Commandes + Livraison     |

### Appels supplémentaires
- 0.18€/appel au-delà du forfait mensuel
- Coût réel ZanoxIA : ~0.08€/appel
- Marge : ~125%

### Essai gratuit
- 14 jours offerts sur tous les plans
- CB obligatoire dès l'inscription (Stripe trial)
- Le trial démarre IMMÉDIATEMENT après l'onboarding self-service
  (restaurateur saisit lui-même un menu basique en ~20 min)
- Stripe gère : vérification CB sans débit, email J-3, débit au J14

### Service d'onboarding white-glove (APRÈS premier paiement confirmé)
- Starter  → self-service uniquement (tutoriels vidéo + support tickets)
- Growth   → setup complet par l'équipe ZanoxIA dans les 48h
- Premium  → setup premium dans les 24h + account manager dédié

Setup white-glove comprend (Growth/Premium) :
- Reprise et amélioration du menu saisi pendant le trial
- Configuration avancée de l'agent (voix, message, horaires, limites)
- Session de test en conditions réelles
- Formation restaurateur (visio Growth / sur place ou visio Premium)

Condition interne de déclenchement du setup (non visible client) :
- Premier paiement J14 réussi
- ET (≥ 3 appels pendant le trial OU restaurateur clique "Demander mon setup")

---

## Rôles et permissions

### Côté restaurateur
- `owner` : accès complet à son restaurant uniquement

### Côté équipe ZanoxIA (table zanoxia_team)
- `super_admin` : accès total, gestion comptes équipe, modification manuelle
  des plans, accès à toutes les données, statistiques globales ZanoxIA
- `support` : voir tous les restaurants, gérer les tickets, accéder aux
  call_logs et transcripts, ne peut pas modifier les abonnements ni les plans
- `commercial` : voir stats globales, liste restaurants, pipeline de
  conversion trial→payant, ne voit pas les données sensibles clients

---

## Schéma base de données Supabase

```sql
-- ============================================================
-- ÉQUIPE ZANOXIA
-- ============================================================

create table zanoxia_team (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users not null unique,
  email text not null,
  full_name text not null,
  role text check (role in ('super_admin', 'support', 'commercial')) not null,
  is_active boolean default true,
  created_at timestamptz default now()
);

-- ============================================================
-- RESTAURANTS
-- ============================================================

create table restaurants (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid references auth.users not null,
  name text not null,
  phone text not null,
  address text,
  cuisine_type text,
  subscription_tier text check (subscription_tier in ('starter', 'growth', 'premium')) default 'starter',
  subscription_status text check (subscription_status in ('active', 'inactive', 'trial', 'past_due')) default 'trial',
  stripe_customer_id text,
  stripe_subscription_id text,
  google_calendar_token jsonb,
  vapi_assistant_id text,
  agent_phone_number text,
  is_open boolean default false,
  monthly_calls_included integer default 200,
  monthly_calls_used integer default 0,
  calls_reset_date date,
  trial_started_at timestamptz,
  trial_ends_at timestamptz,
  setup_completed_at timestamptz,
  setup_requested_at timestamptz,
  assigned_to uuid references zanoxia_team,
  internal_notes text,
  created_at timestamptz default now()
);

-- ============================================================
-- MENU
-- ============================================================

create table menu_categories (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  name text not null,
  position integer default 0,
  is_active boolean default true
);

create table menu_items (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  category_id uuid references menu_categories,
  name text not null,
  description text,
  price decimal(10,2) not null,
  prep_time_minutes integer not null default 10,
  can_parallel boolean default true,
  is_available boolean default true,
  image_url text,
  allergens text[],
  position integer default 0,
  created_at timestamptz default now()
);

create table item_option_groups (
  id uuid primary key default gen_random_uuid(),
  item_id uuid references menu_items not null,
  name text not null,
  is_required boolean default false,
  is_multiple boolean default false,
  min_choices integer default 0,
  max_choices integer default 1,
  position integer default 0
);

create table item_option_choices (
  id uuid primary key default gen_random_uuid(),
  group_id uuid references item_option_groups not null,
  name text not null,
  price_extra decimal(10,2) default 0,
  is_available boolean default true,
  position integer default 0
);

-- ============================================================
-- RÉSERVATIONS & COMMANDES
-- ============================================================

create table reservations (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  customer_name text not null,
  customer_phone text not null,
  party_size integer not null,
  reservation_date date not null,
  reservation_time time not null,
  status text check (status in ('pending', 'confirmed', 'cancelled', 'completed')) default 'pending',
  notes text,
  google_event_id text,
  created_at timestamptz default now()
);

create table orders (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  customer_name text not null,
  customer_phone text not null,
  order_type text check (order_type in ('pickup', 'delivery')) not null,
  status text check (status in ('pending', 'confirmed', 'preparing', 'ready', 'delivered', 'cancelled')) default 'pending',
  total_price decimal(10,2) not null,
  estimated_ready_at timestamptz,
  delivery_address text,
  notes text,
  created_at timestamptz default now()
);

create table order_items (
  id uuid primary key default gen_random_uuid(),
  order_id uuid references orders not null,
  menu_item_id uuid references menu_items not null,
  quantity integer not null default 1,
  unit_price decimal(10,2) not null,
  choices jsonb
);

-- ============================================================
-- AGENT VOCAL
-- ============================================================

create table agent_configs (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null unique,
  voice_id text default 'eleven_multilingual_v2',
  agent_name text default 'Sophie',
  welcome_message text,
  max_items_per_order integer default 5,
  max_order_price decimal(10,2) default 100.00,
  language text default 'fr',
  active_hours jsonb,
  average_ticket decimal(10,2) default 20.00,
  is_active boolean default false
);

-- ============================================================
-- STOCKS JOURNALIERS
-- ============================================================

create table daily_stocks (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  menu_item_id uuid references menu_items not null,
  quantity_available integer not null,
  service_date date not null default current_date,
  created_at timestamptz default now(),
  unique(restaurant_id, menu_item_id, service_date)
);

-- ============================================================
-- LOGS D'APPELS ET STATISTIQUES
-- ============================================================

create table call_logs (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  vapi_call_id text unique,
  started_at timestamptz not null,
  ended_at timestamptz,
  duration_seconds integer,
  concurrent_calls_at_start integer default 1,
  outcome text check (outcome in (
    'reservation_created', 'order_created', 'info_provided',
    'transferred', 'no_answer', 'out_of_scope'
  )),
  reservation_id uuid references reservations,
  order_id uuid references orders,
  transcript text,
  customer_phone text,
  created_at timestamptz default now()
);

create table call_peaks (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  peaked_at timestamptz not null,
  concurrent_count integer not null,
  date date not null
);

-- ============================================================
-- SUPPORT — TICKETS
-- ============================================================

create table support_tickets (
  id uuid primary key default gen_random_uuid(),
  restaurant_id uuid references restaurants not null,
  assigned_to uuid references zanoxia_team,
  subject text not null,
  status text check (status in (
    'open', 'in_progress', 'waiting_customer', 'resolved', 'closed'
  )) default 'open',
  priority text check (priority in ('low', 'medium', 'high', 'urgent')) default 'medium',
  category text check (category in (
    'technical', 'billing', 'setup', 'menu', 'feature', 'other'
  )) default 'other',
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  resolved_at timestamptz
);

create table ticket_messages (
  id uuid primary key default gen_random_uuid(),
  ticket_id uuid references support_tickets not null,
  sender_type text check (sender_type in ('restaurant', 'team')) not null,
  sender_id uuid not null,
  sender_name text not null,
  content text not null,
  attachments jsonb,
  is_internal boolean default false,
  created_at timestamptz default now()
);

-- ============================================================
-- SUPPORT — FAQ
-- ============================================================

create table faq_categories (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  icon text,
  position integer default 0
);

create table faq_articles (
  id uuid primary key default gen_random_uuid(),
  category_id uuid references faq_categories,
  title text not null,
  content text not null,
  is_published boolean default false,
  helpful_yes integer default 0,
  helpful_no integer default 0,
  position integer default 0,
  created_by uuid references zanoxia_team,
  updated_at timestamptz default now(),
  created_at timestamptz default now()
);

-- ============================================================
-- ROW LEVEL SECURITY
-- ============================================================

alter table restaurants enable row level security;
alter table menu_categories enable row level security;
alter table menu_items enable row level security;
alter table item_option_groups enable row level security;
alter table item_option_choices enable row level security;
alter table reservations enable row level security;
alter table orders enable row level security;
alter table order_items enable row level security;
alter table agent_configs enable row level security;
alter table daily_stocks enable row level security;
alter table call_logs enable row level security;
alter table call_peaks enable row level security;
alter table support_tickets enable row level security;
alter table ticket_messages enable row level security;
alter table faq_articles enable row level security;

-- Restaurateurs : leurs données uniquement
create policy "owner_access" on restaurants
  for all using (owner_id = auth.uid());
create policy "restaurant_access" on menu_categories
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on menu_items
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on reservations
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on orders
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on agent_configs
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on call_logs
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
create policy "restaurant_access" on support_tickets
  for all using (restaurant_id in (select id from restaurants where owner_id = auth.uid()));
-- Restaurateurs ne voient jamais les notes internes
create policy "restaurant_ticket_messages" on ticket_messages
  for all using (
    ticket_id in (
      select id from support_tickets where restaurant_id in (
        select id from restaurants where owner_id = auth.uid()
      )
    ) and is_internal = false
  );
-- FAQ publique pour tous les utilisateurs authentifiés
create policy "public_faq" on faq_articles
  for select using (is_published = true);

-- zanoxia-admin utilise le service role côté serveur → bypass RLS
```

---

## Variables d'environnement

### zanoxia-api/.env
```
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=xxx                     ← clé publique ok
SUPABASE_SERVICE_ROLE_KEY=               ← AJOUTER MANUELLEMENT
STRIPE_SECRET_KEY=                       ← AJOUTER MANUELLEMENT
STRIPE_WEBHOOK_SECRET=                   ← AJOUTER MANUELLEMENT
TWILIO_ACCOUNT_SID=                      ← AJOUTER MANUELLEMENT
TWILIO_AUTH_TOKEN=                       ← AJOUTER MANUELLEMENT
TWILIO_PHONE_NUMBER=                     ← AJOUTER MANUELLEMENT
VAPI_API_KEY=                            ← AJOUTER MANUELLEMENT
ELEVENLABS_API_KEY=                      ← AJOUTER MANUELLEMENT
OPENAI_API_KEY=                          ← AJOUTER MANUELLEMENT
GOOGLE_CLIENT_ID=                        ← AJOUTER MANUELLEMENT
GOOGLE_CLIENT_SECRET=                    ← AJOUTER MANUELLEMENT
GOOGLE_REDIRECT_URI=http://localhost:3000/calendar/callback
PORT=3000
NODE_ENV=development
```

### zanoxia-app/.env
```
EXPO_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=xxx         ← clé publique ok
EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY=xxx    ← clé publique ok
EXPO_PUBLIC_API_URL=http://localhost:3000
EXPO_PUBLIC_GOOGLE_CLIENT_ID=            ← AJOUTER MANUELLEMENT
```

### zanoxia-admin/.env
```
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=               ← AJOUTER MANUELLEMENT
NEXTAUTH_SECRET=                         ← AJOUTER MANUELLEMENT
NEXTAUTH_URL=http://localhost:3001
NEXT_PUBLIC_API_URL=http://localhost:3000
```

---

## Règles de sécurité absolues
- Jamais de clé secrète dans zanoxia-app
- zanoxia-admin utilise UNIQUEMENT le service role Supabase en Server Components
- Jamais de service role exposé côté client dans zanoxia-admin
- Les endpoints Vapi (webhook) sont protégés par secret Vapi, pas JWT
- TypeScript strict partout, aucun `any`
- Toute logique Vapi / Twilio / ElevenLabs dans zanoxia-api uniquement
- Les notes internes (is_internal = true) ne sont JAMAIS exposées aux restaurateurs
- Les membres de l'équipe ZanoxIA s'authentifient via NextAuth dans zanoxia-admin,
  pas via l'app mobile

---

## Stripe — Abonnements et Trial

### Endpoints (`zanoxia-api`, controller préfixe `/subscription`)

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/subscription` | Statut abonnement + infos trial (tier, status, trial_ends_at, calls_used…) |
| `POST` | `/subscription/checkout` | Crée une session Stripe Checkout — retourne `{ url }` |
| `POST` | `/subscription/portal` | URL portail client Stripe — retourne `{ portalUrl }` |
| `POST` | `/subscription/start-trial` | Démarre le trial sans paiement (met à jour Supabase) |
| `GET` | `/subscription/usage` | Quota d'appels du mois (used, included, percentage) |
| `POST` | `/subscription/webhook` | Webhook Stripe (signature vérifiée) |

### Trial 14 jours
- `trial_period_days: 14` passé dans `subscription_data` à la création du Checkout
- CB obligatoire dès l'inscription, aucun débit pendant 14 jours (géré par Stripe)
- Stripe envoie `customer.subscription.trial_will_end` à J-3 (TODO: email Resend)
- Webhook `customer.subscription.updated` : Stripe `trialing` → DB `subscription_status = 'trial'`

### Webhooks Stripe gérés
- `customer.subscription.trial_will_end` — log + TODO email
- `customer.subscription.updated` — met à jour tier, status, monthly_calls_included
- `invoice.paid` — reset compteur appels mensuel, status → active
- `invoice.payment_failed` — status → past_due
- `customer.subscription.deleted` — status → inactive, désactive l'agent

### Affichage trial
- **App dashboard** : bandeau jaune "Période d'essai : X jours restants"
- **App settings/subscription** : même bandeau + données temps réel via `useSubscription()`
- **Admin restaurant detail** : sidebar + onglet Facturation (bloc jaune avec date de fin)

### Prix Stripe (env vars)
```
STRIPE_PRICE_STARTER   # prix_... Starter 79€/mois, 200 appels inclus
STRIPE_PRICE_GROWTH    # prix_... Growth 149€/mois, 400 appels inclus
STRIPE_PRICE_PREMIUM   # prix_... Premium 249€/mois, 800 appels inclus
```
Prix configurés en **Graduated tiered billing** :
- Tranche 1 : 1→N appels = prix fixe mensuel
- Tranche 2 : au-delà = 0,18€/appel supplémentaire

---

## MCP connectés (Claude Code)

Les MCP suivants sont connectés et utilisables librement pour tester, debugger et inspecter l'état réel des services :

| MCP | Usage |
|-----|-------|
| **Supabase** | Requêtes SQL directes, inspection des tables, RLS, données en live |
| **Railway** | Inspection des déploiements, logs, variables d'environnement, services |
| **Stripe** | Clients, abonnements, paiements, webhooks, factures |
| **Gmail** | Lecture des emails transactionnels, vérification des envois |
| **Google Calendar** | Vérification des événements, synchronisation réservations |
| **Context7** | Documentation des librairies (NestJS, Expo, Supabase, Stripe…) |

Ces MCP doivent être utilisés activement à tout moment : pour trouver les bugs et erreurs (vérifier les données réelles en base, inspecter les logs Railway, contrôler l'état Stripe…), mais aussi pendant le développement pour valider le schéma Supabase existant avant d'écrire du code, vérifier les ressources Railway/Stripe déjà en place, et s'assurer que le code produit correspond à l'état réel des services.

---

## App cuisine (futur)
Un 4ème dépôt zanoxia-kitchen sera développé ultérieurement :
initialisation stocks, suivi commandes temps réel, interface tablette.
NE PAS inclure dans les dépôts actuels.
