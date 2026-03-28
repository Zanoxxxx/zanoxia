# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ZanoxIA** — SaaS vocal AI switchboard pour restaurants indépendants (réservations + commandes par téléphone). Trois sous-projets distincts (pas un monorepo) :

- `zanoxia-api/` — NestJS backend (port 3000)
- `zanoxia-admin/` — Next.js 14 dashboard équipe ZanoxIA (port 3001)
- `zanoxia-app/` — React Native + Expo app managers (port 8081)

## Commandes

```bash
# API
cd zanoxia-api && npm run start:dev     # hot-reload · Swagger: http://localhost:3000/api
npm run test / test:watch / test:cov / test:e2e
npm run format                          # Prettier (pas d'ESLint configuré)

# Admin
cd zanoxia-admin && npm run dev         # http://localhost:3001
npm run build / lint                    # ESLint : next/core-web-vitals uniquement

# App
cd zanoxia-app && npx expo start        # 'w' = browser · scan QR = Expo Go
npx expo start --ios / --android
npx jest --testPathPattern=onboarding   # lancer un sous-ensemble de tests
npx jest --coverage                     # couverture (config dans jest.config.js)
```

**État des tests :** zanoxia-app a 6 fichiers de tests (`__tests__/onboarding/`, `routing/`, `subscription/`) avec Jest + jest-expo. zanoxia-api a Jest configuré dans `package.json` mais aucun `.spec.ts` écrit. zanoxia-admin n'a pas de setup de test.

Webhooks Vapi + Stripe en local → ngrok requis :
```bash
ngrok http 3000
# Vapi dashboard  → /agent/vapi-webhook
# Stripe dashboard → /subscriptions/webhook
```

## Architecture

### Stack

| Sous-projet | Framework | Auth | DB |
|---|---|---|---|
| `zanoxia-api` | NestJS + TS strict | Supabase JWT guards | Supabase (PostgreSQL + RLS) |
| `zanoxia-admin` | Next.js 14 App Router | NextAuth → Supabase → `zanoxia_team` | Supabase service role (Server Components only) |
| `zanoxia-app` | RN 0.81 + Expo SDK 54 + Expo Router v6 | Supabase Auth (AsyncStorage) | — via API |

### Authentification

**Restaurateurs (app → API)** : Supabase Auth JWT → `Authorization: Bearer <token>` sur chaque requête. `SupabaseAuthGuard` valide et injecte `req.userId`. `AdminAuthGuard` vérifie aussi `zanoxia_team.is_active`. Décorateur `@CurrentUser()` dans `common/decorators/current-user.decorator.ts`.

**Équipe (admin)** : NextAuth CredentialsProvider → `supabase.auth.signInWithPassword()` → lookup `zanoxia_team` → JWT avec `role` + `teamId`. Rôles : `super_admin` | `support` | `commercial`. Server components : `getServerSession(authOptions)`.

### Clients Supabase — règles critiques

- `zanoxia-api/src/lib/supabase.ts` expose **deux clients distincts** (`persistSession: false` sur les deux) :
  - `supabaseAdmin` (service role) — toutes les opérations DB. **Jamais** `signInWithPassword()` / `signUp()` dessus (BUG-001 : pollue la session, RLS bloque ensuite tout INSERT).
  - `supabaseAuth` (anon key) — uniquement `signInWithPassword()`, `signUp()`, `signOut()`.
- `zanoxia-admin/lib/supabase-server.ts` → service role **Server Components uniquement**, jamais côté client.

### Schéma base de données

`zanoxia-api/supabase/migrations/001_initial.sql`. Tables : `zanoxia_team`, `restaurants`, `menu_categories`, `menu_items`, `menu_option_groups`, `menu_option_choices`, `reservations`, `orders`, `agent_configs`, `subscriptions`, `support_tickets`, `support_messages`, `call_logs`.

### Modules zanoxia-api

| Module | Préfixe | Rôle |
|---|---|---|
| `auth` | `/auth` | Inscription / connexion |
| `restaurants` | `/restaurants` | CRUD restaurant |
| `menu` | `/menu` | Catégories, items, options, choix |
| `reservations` | `/reservations` | Réservations |
| `orders` | `/orders` | Commandes pickup/delivery |
| `agent` | `/agent` | Config vocale + webhook Vapi |
| `subscriptions` | `/subscription` | Stripe checkout / portal / webhook |
| `stocks` | `/stocks` | Stocks journaliers |
| `calendar` | `/calendar` | OAuth Google Calendar |
| `stats` | `/stats` | Statistiques restaurant |
| `support` | `/support` | Tickets côté restaurateur |
| `admin` | `/admin` | Endpoints équipe ZanoxIA |

Conventions API : webhooks Vapi protégés par `x-vapi-secret` (pas JWT). Chaque controller : `@ApiTags()` + `@ApiBearerAuth()`. DTOs avec `class-validator` obligatoire. Toute logique Vapi / Twilio / ElevenLabs reste dans ce repo.

### zanoxia-admin — data fetching et permissions

- **Server Components** → Supabase direct (`lib/supabase-server.ts`)
- **Client Components** → TanStack Query → `NEXT_PUBLIC_API_URL`

| Page | super_admin | support | commercial |
|---|---|---|---|
| Dashboard / liste restaurants | ✓ | ✓ | ✓ |
| Détail restaurant | ✓ | ✓ | lecture seule |
| Modifier abonnement | ✓ | ✗ | ✗ |
| Tickets / call logs / FAQ | ✓ | ✓ | ✗ |
| Gestion équipe | ✓ | ✗ | ✗ |

### zanoxia-app — état et data fetching

- **Zustand** : `stores/authStore.ts` (session/user/signOut), `stores/restaurantStore.ts`
- **TanStack Query** (staleTime 60s, retry 2) : tous les appels via `hooks/` — jamais de fetch direct dans les composants; mutations invalident le cache correspondant
- **API client** : `lib/api/client.ts` — injecte le JWT Supabase en header
- **Types** : `types/database.ts` (généré depuis schéma Supabase), `types/api.ts` (réponses API)

Hooks : `useRestaurant`, `useMenu`, `useReservations`, `useOrders`, `useAgentConfig`, `useSubscription`, `useStats`, `useSupport`.

### Routing guard zanoxia-app — règle critique

`app/index.tsx` est **l'unique point de routing conditionnel** après auth. Depuis tout écran auth, toujours naviguer vers `router.replace('/')` — jamais directement vers `/(app)/dashboard`. `index.tsx` décide :
- Pas de session → `/(auth)/login`
- Session + sans restaurant → `/(auth)/onboarding/step1-info`
- Session + restaurant → `/(app)/dashboard`

Tout bypass de `index.tsx` casse le guard d'onboarding (BUG-010 corrigé).

### Services externes

| Service | Rôle | Point d'intégration |
|---|---|---|
| Supabase | DB, Auth, RLS | Les 3 repos |
| Stripe | Abonnements + appels supplémentaires | module `subscriptions` |
| Vapi.ai | Orchestration IA vocale | module `agent` + webhook |
| ElevenLabs / Deepgram / OpenAI | TTS / STT / LLM | Appelés par Vapi |
| Google Calendar | Sync réservations | OAuth module `calendar` |
| Twilio | SMS (non actif) | `zanoxia-api`, à brancher |

### Pricing

- **Starter** 79€/mois — 200 appels, réservations uniquement
- **Growth** 149€/mois — 400 appels + click & collect
- **Premium** 249€/mois — 800 appels, service complet + livraison
- Dépassement : 0,18€/appel · Essai 14j avec CB requis (Stripe gère l'expiry)

## Conventions

- TypeScript strict, zéro `any` dans les 3 projets
- Textes UI et commentaires de code en **français**
- Données utilisateur toujours scopées par `owner_id` / `req.userId` (RLS + filtrage applicatif)
- Notes internes support (`is_internal = true`) jamais exposées aux restaurateurs
- Alias `@/*` → `./*` disponible dans zanoxia-admin et zanoxia-app (tsconfig path mapping)

### Design tokens zanoxia-app (`constants/theme.ts`) — dark mode exclusif

```ts
// Backgrounds (hiérarchie élévation)
background:'#08080F'  backgroundElevated:'#0D0D18'  surface:'#121220'
surfaceElevated:'#1A1A2E'  surfaceHigh:'#22223A'

// Bordures
border:'#232340'  borderStrong:'#353560'

// Accent principal — ambre chaud premium
primary:'#E8914D'  primaryDark:'#C97030'  primaryLight:'rgba(232,145,77,0.14)'

// Sémantique
success:'#34D399'  warning:'#FBBF24'  error:'#F87171'  info:'#60A5FA'
// Versions dim (rgba 0.14) disponibles : successLight, warningLight, errorLight, infoLight

// Texte
textPrimary:'#EEEEF5'  textSecondary:'#6868A0'  textMuted:'#404060'
```

Icônes : `lucide-react-native`. Dark mode only — pas de mode clair.

### Variables d'environnement

**zanoxia-api** : `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_STARTER/GROWTH/PREMIUM`, `VAPI_API_KEY`, `ELEVENLABS_API_KEY`, `OPENAI_API_KEY`, `TWILIO_ACCOUNT_SID/AUTH_TOKEN/PHONE_NUMBER`, `GOOGLE_CLIENT_ID/SECRET/REDIRECT_URI`, `PORT=3000`

**zanoxia-admin** : `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL=http://localhost:3001`, `NEXT_PUBLIC_API_URL=http://localhost:3000`

**zanoxia-app** : `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `EXPO_PUBLIC_API_URL=http://localhost:3000`, `EXPO_PUBLIC_GOOGLE_CLIENT_ID`

## Bugs (mars 2026)

Détail complet dans `bugs.md`, `bugs2.md`, `bugs3.md`.

### ✅ Corrigés

- **BUG-001** : `supabaseAdmin` pollué par `signInWithPassword()` → deux clients distincts avec `persistSession: false`
- **BUG-008** : Inscription email existant → faux succès ; fix : `GET /auth/check-email` + check `identities.length`
- **BUG-009** (bugs2.md) : Bouton "Retour à la connexion" — confusion UX, texte clarifié
- **BUG-010** (bugs2.md) : `login.tsx` → `/(app)/dashboard` bypassait `index.tsx` ; fix : `router.replace('/')`
- **BUG-011** (bugs2.md) : Bouton "Renvoyer l'email de confirmation" manquant → ajouté

### ⚠️ À corriger

| Bug | Fichier(s) | Gravité |
|-----|-----------|---------|
| **BUG-003** : Reprise onboarding saute steps 2-4 si restaurant déjà créé | `app/index.tsx` | Moyen |
| **BUG-004** : Steps 3-4 onboarding ne persistaient pas (useState local, pas d'appel API) | `onboarding/step3-menu.tsx`, `step4-agent.tsx` | Moyen |
| **BUG-005** : DELETE /auth/me ne supprime pas toutes les données en cascade | `auth.service.ts::deleteMe()` | Faible/Moyen |
| **BUG-006** : RBAC zanoxia-admin côté UI seulement — pas de vérification server-side | `zanoxia-admin/` pages | Moyen |
| **BUG-007** : Dashboard zanoxia-admin lit `lib/mock-data.ts` au lieu de Supabase | `zanoxia-admin/lib/mock-data.ts` | Critique fonctionnel |
| **BUG-009** (bugs3) : `GET /menu` → array + clé `menu_items` ; app attend `{ categories: [{ items }] }` | `menu.service.ts`, `useMenu.ts`, `menu/index.tsx` | Critique |
| **BUG-010** (bugs3) : Trial non démarré si l'utilisateur passe step2 abonnement (`trial_started_at: null`) | `auth.service.ts`, `step2-subscription.tsx` | Critique |
| **BUG-011** (bugs3) : `POST /subscription/start-trial` retourne 200 sans body | `subscriptions.service.ts` | Faible |
| **BUG-012** (bugs3) : `POST /agent/setup` retourne un mock ID sans clé Vapi | `agent.service.ts` | Moyen |
| **BUG-013** (bugs3) : `calls_reset_date` jamais initialisé à l'inscription | `auth.service.ts`, `subscriptions.service.ts` | Moyen |
| **BUG-014** (bugs3) : Stripe customer créé sans `name` | `subscriptions.service.ts` | Faible |
| **BUG-012** (bugs2) : `checkEmail()` appelle `listUsers()` sans pagination (O(n)) | `auth.service.ts` | Haute en prod |
| **BUG-013** (bugs2) : Pas de rate limiting sur `GET /auth/check-email` | `auth.controller.ts` | Moyen |
| **BUG-015** (bugs2) : Deep link `zanoxia://auth/callback` non testé sur Android | `app.json`, `auth/callback.tsx` | Haute si Android |

## Références Supabase utiles

### Codes d'erreur fréquents

| Code | Signification | Contexte fréquent |
|------|--------------|-------------------|
| `42501` | RLS violation | Client mal configuré ou anon key sur opération admin |
| `23503` | FK violation | Suppression sans respecter l'ordre des dépendances |
| `23505` | Unique constraint | Email déjà existant, doublon de restaurant |
| `PGRST116` | `.single()` sans résultat | Utilisateur sans restaurant, token orphelin |

### Ordre de suppression (sans ON DELETE CASCADE)

```
agent_configs → menu_items → menu_categories → restaurants → auth.users
```

### Comportement `signUp()` avec email existant (protection anti-énumération Supabase)

| Cas | `error` | `user.identities` | Supabase envoie mail ? |
|-----|---------|------------------|----------------------|
| Email inconnu | null | `[{ … }]` | Oui |
| Email existant confirmé | null | `[]` | **Non** |
| Email existant non confirmé | null | `[]` | **Oui** (ré-envoi) |

Après `supabaseAdmin.auth.admin.deleteUser(userId)`, le token JWT est **immédiatement invalidé** (confirmé en test réel).

## Non encore implémenté

- Onglet Commandes zanoxia-app (plans Growth/Premium)
- Écran stocks journaliers
- Notifications push Expo (structure présente, logique à brancher)
- Cron jobs (`@nestjs/schedule` importé, aucun `@Cron` actif)
- zanoxia-kitchen (future app tablette cuisine)
