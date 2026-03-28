# FRONTEND_SPEC.md — ZanoxIA Manager App

> Spec fonctionnelle complète reverse-engineerée depuis `zanoxia-app/`.
> Objectif : permettre de recréer une frontend 100% compatible avec le backend, la BDD et l'admin existants.
> Aucun choix de style/lib/architecture n'est prescrit.

---

## 1. Pages & Routing

### Structure générale

Routage conditionnel unique via `app/index.tsx` (unique point de décision après auth) :

```
Pas de session                              → /(auth)/login
Session + pas de restaurant                 → /(auth)/onboarding/step1-info
Session + restaurant + abonnement inactif   → /(auth)/onboarding/step2-subscription
Session + restaurant + adresse/cuisine manquante → /(auth)/onboarding/step-restaurant-details
Session + restaurant complet                → /(app)/dashboard
```

> **Règle critique :** depuis tout écran d'auth, naviguer vers `/` (index), jamais directement vers `/(app)/dashboard`. L'index décide de la suite.

### Routes complètes

| Route | Path | Rôle | Auth requise |
|-------|------|------|-------------|
| Index/Router | `/` | Redirection conditionnelle | — |
| Login | `/(auth)/login` | Connexion email/password | Non |
| Register | `/(auth)/register` | Inscription restaurant | Non |
| Change Password | `/(auth)/change-password` | Changement de mot de passe | Non |
| Account Pending Deletion | `/(auth)/account-pending-deletion` | Info compte en cours de suppression | Non |
| Onboarding Step 1 | `/(auth)/onboarding/step1-info` | Infos restaurant | Oui |
| Onboarding Step 2 | `/(auth)/onboarding/step2-subscription` | Choix abonnement | Oui |
| Onboarding Step 3 | `/(auth)/onboarding/step3-menu` | Brouillon menu (local uniquement) | Oui |
| Onboarding Step 4 | `/(auth)/onboarding/step4-agent` | Config agent vocal | Oui |
| Onboarding Détails | `/(auth)/onboarding/step-restaurant-details` | Adresse, type de cuisine | Oui |
| Dashboard | `/(app)/dashboard` | Vue quotidienne + toggle agent | Oui |
| Menu | `/(app)/menu` | Liste plats avec toggle dispo | Oui |
| Nouveau plat | `/(app)/menu/new` | Formulaire création plat | Oui |
| Édition plat | `/(app)/menu/[itemId]` | Édition plat + ingrédients | Oui |
| Réservations | `/(app)/reservations` | Liste réservations + filtres | Oui |
| Détail réservation | `/(app)/reservations/[reservationId]` | Détail + changement statut | Oui |
| Statistiques | `/(app)/stats` | Analytics appels/revenus | Oui |
| Support | `/(app)/support` | Liste tickets | Oui |
| Nouveau ticket | `/(app)/support/new-ticket` | Formulaire création ticket | Oui |
| Détail ticket | `/(app)/support/[ticketId]` | Conversation + messages | Oui |
| FAQ | `/(app)/support/faq` | Catégories FAQ | Oui |
| Article FAQ | `/(app)/support/faq/[articleId]` | Article + notation | Oui |
| Paramètres | `/(app)/settings` | Hub navigation settings | Oui |
| Agent vocal | `/(app)/settings/voice-agent` | Config agent (paywall growth+) | Oui |
| Abonnement | `/(app)/settings/subscription` | Statut + upgrade + portail | Oui |
| Google Calendar | `/(app)/settings/google-calendar` | OAuth Calendar | Oui |
| Ingrédients | `/(app)/settings/ingredients` | Gestion stocks | Oui |
| Notifications | `/(app)/settings/notifications` | Préférences push | Oui |
| Démo | `/(public)/demo` | Page démo | Non |
| Pricing | `/(public)/pricing` | Page tarifs publique | Non |
| OAuth Callback | `/auth/callback` | Callback Google Calendar | Non |

**Paramètres d'URL dynamiques :**
- `[itemId]` — UUID du MenuItem
- `[reservationId]` — UUID de la Reservation
- `[ticketId]` — UUID du SupportTicket
- `[articleId]` — UUID du FaqArticle

---

## 2. Appels API

### Configuration client

- **Base URL :** `EXPO_PUBLIC_API_URL` (ex. `http://localhost:3000`)
- **Header auth :** `Authorization: Bearer <supabase_access_token>` sur tous les appels authentifiés
- **Erreurs :** réponses non-200 lèvent une erreur avec `error.status` (HTTP code) et `error.message` (body)

### Auth

| Méthode | Endpoint | Body | Réponse | Déclencheur |
|---------|----------|------|---------|------------|
| POST | `/auth/register` | `{ email, password, restaurantName, phone }` | `{ user: { id, email, first_name, last_name }, token }` | Soumission formulaire inscription |
| GET | `/auth/check-pending-deletion` | query: `?email=<email>` | `{ pending: boolean }` | Avant login, vérifier si compte en suppression |
| POST | `/auth/forgot-password` | `{ email }` | void | Clic "Mot de passe oublié" |
| POST | `/auth/resend-reactivation` | `{ email }` | void | Clic "Renvoyer email de réactivation" |
| — | Supabase `auth.signInWithPassword()` | `{ email, password }` | Session Supabase | Soumission formulaire login |
| — | Supabase `auth.resend()` | `{ type, email }` | void | Clic "Renvoyer email de confirmation" |

### Restaurant

| Méthode | Endpoint | Body / Params | Réponse | Déclencheur |
|---------|----------|---------------|---------|------------|
| GET | `/restaurants/me` | — | `{ restaurant: Restaurant, agent_config: AgentConfig }` | Auth session active, chargement index |
| POST | `/restaurants` | `{ name, phone, owner_firstname, owner_lastname, owner_phone }` | `{ restaurant }` | Soumission step1 onboarding |
| PATCH | `/restaurants/me` | champs partiels de Restaurant | `{ restaurant }` | Mise à jour infos restaurant |
| PATCH | `/restaurants/me/toggle-agent` | — | `{ restaurant }` | Toggle bouton agent actif/inactif |
| PATCH | `/restaurants/me/toggle-open` | — | `{ restaurant }` | Toggle bouton restaurant ouvert/fermé |
| POST | `/restaurants/me/request-setup` | — | `{ restaurant }` | Clic "Demander la configuration" |

### Agent Config

| Méthode | Endpoint | Body | Réponse | Déclencheur |
|---------|----------|------|---------|------------|
| GET | `/restaurants/me/agent-config` | — | `{ agent_config: AgentConfig }` | Chargement settings/voice-agent |
| PATCH | `/restaurants/me/agent-config` | champs partiels de AgentConfig | `{ agent_config }` | Soumission formulaire config agent |
| POST | `/restaurants/me/setup-agent` | `{ agent_name, welcome_message, max_items_per_order, max_order_price, average_ticket, active_hours }` | `{ agent_config }` | Finalisation onboarding step4 |

### Menu

| Méthode | Endpoint | Body / Params | Réponse | Déclencheur |
|---------|----------|---------------|---------|------------|
| GET | `/menu` | — | `[{ id, restaurant_id, name, position, is_active, menu_items: MenuItem[] }]` **⚠️ clé `menu_items`, hook normalise en `items`** | Chargement écran menu |
| POST | `/menu/categories` | `{ name, position?, is_active? }` | `{ category }` | Création catégorie |
| POST | `/menu/items` | `{ category_id?, name, description?, price, prep_time_minutes?, can_parallel?, is_available?, allergens?, position? }` | `{ item }` | Soumission formulaire nouveau plat |
| PATCH | `/menu/items/{id}` | champs partiels de MenuItem | `{ item }` | Soumission formulaire édition plat |
| DELETE | `/menu/items/{id}` | — | void | Clic "Supprimer" sur un plat |
| PATCH | `/menu/items/{id}` | `{ is_available: boolean }` | `{ item }` | Toggle disponibilité plat |

### Ingrédients (liés aux plats)

| Méthode | Endpoint | Body | Réponse | Déclencheur |
|---------|----------|------|---------|------------|
| GET | `/menu/items/{itemId}/ingredients` | — | `[{ id, menu_item_id, ingredient_id, quantity_used, ingredient: Ingredient }]` | Chargement onglet ingrédients d'un plat |
| POST | `/menu/items/{itemId}/ingredients` | `{ ingredient_id, quantity_used }` | `{ item_ingredient }` | Ajout ingrédient à un plat |
| DELETE | `/menu/items/{itemId}/ingredients/{ingredientId}` | — | void | Retrait ingrédient d'un plat |

### Réservations

| Méthode | Endpoint | Params | Réponse | Déclencheur |
|---------|----------|--------|---------|------------|
| GET | `/reservations` | query: `?date=<YYYY-MM-DD>&status=<status>` | `{ reservations: Reservation[], total: number }` | Chargement liste, changement filtre date/statut |
| PATCH | `/reservations/{id}` | `{ status: ReservationStatus }` | `{ reservation }` | Changement statut réservation |

### Commandes

| Méthode | Endpoint | Params | Réponse | Déclencheur |
|---------|----------|--------|---------|------------|
| GET | `/orders` | query: `?status=<status>&date=<YYYY-MM-DD>` | `{ orders: Order[], total: number }` | Chargement liste commandes, refetch automatique (30s) |
| PATCH | `/orders/{id}` | `{ status: OrderStatus }` | `{ order }` | Changement statut commande |

### Statistiques

| Méthode | Endpoint | Params | Réponse | Déclencheur |
|---------|----------|--------|---------|------------|
| GET | `/stats` | query: `?period=7d\|30d\|3m\|all` | `{ period, calls: { total, delta, by_outcome, simultaneous_record }, reservations: { total, revenue }, orders: { total, revenue }, time_saved_hours, roi_multiplier, conversion_rate, heatmap }` | Chargement écran stats, changement période |

### Abonnement

| Méthode | Endpoint | Body | Réponse | Déclencheur |
|---------|----------|------|---------|------------|
| GET | `/subscription` | — | `{ subscription: { tier, status, trial_ends_at, trial_started_at, current_period_end, calls_used, calls_included } }` | Chargement settings/subscription |
| GET | `/subscription/usage` | — | `{ calls_used, calls_included, reset_date }` | Chargement dashboard/subscription |
| POST | `/subscription/checkout` | `{ tier: 'starter'\|'growth'\|'premium' }` | `{ url: string }` | Sélection plan → ouverture Stripe Checkout |
| POST | `/subscription/portal` | — | `{ url: string }` | Clic "Gérer l'abonnement" → Stripe Customer Portal |

### Support

| Méthode | Endpoint | Body / Params | Réponse | Déclencheur |
|---------|----------|---------------|---------|------------|
| GET | `/support/tickets` | — | `{ tickets: SupportTicket[] }` | Chargement liste tickets |
| GET | `/support/tickets/{id}` | — | `{ ticket: SupportTicket }` | Chargement détail ticket |
| GET | `/support/tickets/{id}/messages` | — | `{ messages: TicketMessage[] }` | Chargement conversation ticket |
| POST | `/support/tickets` | `{ subject, category, message }` | `{ ticket }` | Soumission formulaire nouveau ticket |
| POST | `/support/tickets/{id}/messages` | `{ content }` | `{ message }` | Envoi message dans ticket |
| PATCH | `/support/tickets/{id}/reopen` | — | `{ ticket }` | Clic "Rouvrir le ticket" |

### FAQ

| Méthode | Endpoint | Params | Réponse | Déclencheur |
|---------|----------|--------|---------|------------|
| GET | `/faq/categories` | — | `{ categories: FaqCategory[] }` | Chargement FAQ |
| GET | `/faq/articles` | query: `?category_id=<id>` (optionnel) | `{ articles: FaqArticle[] }` | Sélection catégorie FAQ |
| GET | `/faq/articles/{id}` | — | `{ article: FaqArticle }` | Chargement article |
| POST | `/faq/articles/{id}/rate` | `{ helpful: boolean }` | void | Clic "Utile / Pas utile" |

### Stocks / Ingrédients

| Méthode | Endpoint | Body | Réponse | Déclencheur |
|---------|----------|------|---------|------------|
| GET | `/stocks/ingredients` | — | `Ingredient[]` | Chargement écran ingrédients |
| POST | `/stocks/ingredients` | `{ name, unit, quantity_in_stock?, alert_threshold? }` | `{ ingredient }` | Ajout ingrédient |
| PATCH | `/stocks/ingredients/{id}` | `{ name?, unit?, quantity_in_stock?, alert_threshold? }` | `{ ingredient }` | Modification ingrédient |
| DELETE | `/stocks/ingredients/{id}` | — | void | Suppression ingrédient |
| POST | `/stocks/ingredients/{id}/restock` | `{ quantity: number }` | `{ ingredient }` | Réapprovisionnement |

---

## 3. Authentification & Sessions

### Mécanisme

- **Provider :** Supabase Auth (email/password)
- **Stockage token :** AsyncStorage (mobile) — session persistée entre les lancements
- **Auto-refresh :** activé (`autoRefreshToken: true`)
- **Token header :** `Authorization: Bearer <session.access_token>` injecté automatiquement sur chaque appel API

### Flow Login

1. `supabase.auth.signInWithPassword({ email, password })`
2. Si succès → session stockée en AsyncStorage → listener `onAuthStateChange` met à jour le store → navigation vers `/`
3. Si email non confirmé → afficher option "Renvoyer l'email de confirmation" via `supabase.auth.resend()`
4. Avant login → `GET /auth/check-pending-deletion?email=...` pour détecter compte en cours de suppression

### Flow Inscription

1. `POST /auth/register { email, password, restaurantName, phone }`
2. Backend crée l'utilisateur Supabase + record restaurant initial
3. Email de confirmation envoyé automatiquement
4. Frontend affiche écran "Vérifiez votre email"
5. Erreur 409 + message `ACCOUNT_PENDING_DELETION` → rediriger vers `/account-pending-deletion`
6. Erreur 409 (email existant) → afficher message erreur

### Flow Logout

- `supabase.auth.signOut()` → session supprimée → store Zustand réinitialisé → navigation vers login

### Flow Mot de passe oublié

1. `POST /auth/forgot-password { email }` → email de réinitialisation
2. Lien deep link `zanoxia://auth/callback` (ou web URL) → `/(auth)/change-password`

### OAuth Google Calendar

- Deep link scheme : `zanoxia`
- Callback path : `zanoxia://auth/callback` → `app/auth/callback.tsx`

---

## 4. Formulaires

### Inscription (`/(auth)/register`)

| Champ | Nom exact (API) | Type | Validation |
|-------|----------------|------|-----------|
| Nom du restaurant | `restaurantName` | string | min 2 caractères |
| Téléphone | `phone` | string | min 10 chars, regex `/^[+\d\s()-]{10,}$/` |
| Email | `email` | string | format email valide |
| Mot de passe | `password` | string | min 8 caractères |

**Endpoint cible :** `POST /auth/register`

### Connexion (`/(auth)/login`)

| Champ | Nom exact (Supabase) | Type | Validation |
|-------|---------------------|------|-----------|
| Email | `email` | string | format email |
| Mot de passe | `password` | string | requis |

**Endpoint cible :** `supabase.auth.signInWithPassword()`

### Onboarding Step 1 — Infos restaurant

| Champ | Nom exact (API) | Type | Validation |
|-------|----------------|------|-----------|
| Nom du restaurant | `name` | string | requis |
| Prénom propriétaire | `owner_firstname` | string | optionnel |
| Nom propriétaire | `owner_lastname` | string | optionnel |
| Téléphone | `phone` | string | requis |

**Champ supplémentaire envoyé :** `owner_phone` (même valeur que `phone` ou distincte)
**Endpoint cible :** `POST /restaurants`

### Onboarding Step 2 — Abonnement

| Sélection | Valeur envoyée | Prix affiché | Appels inclus |
|-----------|---------------|-------------|--------------|
| Starter | `starter` | 79€/mois | 200 |
| Growth | `growth` | 149€/mois | 400 |
| Premium | `premium` | 249€/mois | 800 |

**Endpoint cible :** `POST /subscription/checkout { tier }`
**Résultat :** `{ url }` → ouverture via `Linking.openURL(url)` (Stripe Checkout)
**Option "passer" :** possible, accès limité sans abonnement

### Onboarding Step 3 — Menu (local uniquement)

État local non persisté côté API à cette étape. Catégories et plats saisis localement.
⚠️ **Aucun appel API dans cet écran** — les données ne sont pas envoyées au backend.

### Onboarding Step 4 — Agent vocal

| Champ | Nom exact (API) | Type | Notes |
|-------|----------------|------|-------|
| Nom de l'agent | `agent_name` | string | |
| Message d'accueil | `welcome_message` | string | |
| Nb max articles/commande | `max_items_per_order` | number | |
| Prix max commande | `max_order_price` | number | |
| Ticket moyen | `average_ticket` | number | |
| Horaires actifs | `active_hours` | object | par jour : `{ open, close, closed: boolean }` |

**Endpoint cible :** `POST /restaurants/me/setup-agent`

### Détails restaurant (`/(auth)/onboarding/step-restaurant-details`)

| Champ | Nom exact (API) | Type |
|-------|----------------|------|
| Adresse | `address` | string |
| Type de cuisine | `cuisine_type` | string |

**Endpoint cible :** `PATCH /restaurants/me`

### Nouveau plat (`/(app)/menu/new`)

| Champ | Nom exact (API) | Type | Notes |
|-------|----------------|------|-------|
| Catégorie | `category_id` | UUID | optionnel |
| Nom | `name` | string | requis |
| Description | `description` | string | optionnel |
| Prix | `price` | number | requis |
| Temps préparation | `prep_time_minutes` | number | optionnel |
| Parallélisable | `can_parallel` | boolean | optionnel |
| Disponible | `is_available` | boolean | optionnel |
| Allergènes | `allergens` | string[] | optionnel |
| Position | `position` | number | optionnel |

**Endpoint cible :** `POST /menu/items`

### Édition plat (`/(app)/menu/[itemId]`)

Mêmes champs que création, envoyés en PATCH partiel.
**Endpoint cible :** `PATCH /menu/items/{id}`

### Ajouter ingrédient à un plat

| Champ | Nom exact (API) | Type |
|-------|----------------|------|
| Ingrédient | `ingredient_id` | UUID |
| Quantité utilisée | `quantity_used` | number |

**Endpoint cible :** `POST /menu/items/{itemId}/ingredients`

### Nouveau ticket support

| Champ | Nom exact (API) | Type | Valeurs possibles |
|-------|----------------|------|-----------------|
| Sujet | `subject` | string | |
| Catégorie | `category` | string | `technical\|billing\|setup\|menu\|feature\|other` |
| Message initial | `message` | string | |

**Endpoint cible :** `POST /support/tickets`

### Réponse ticket support

| Champ | Nom exact (API) | Type |
|-------|----------------|------|
| Contenu | `content` | string |

**Endpoint cible :** `POST /support/tickets/{id}/messages`

### Ingrédients (stocks)

| Champ | Nom exact (API) | Type | Valeurs possibles |
|-------|----------------|------|-----------------|
| Nom | `name` | string | |
| Unité | `unit` | string | `g\|kg\|L\|cl\|ml\|pièce\|portion` |
| Quantité en stock | `quantity_in_stock` | number | optionnel |
| Seuil d'alerte | `alert_threshold` | number | optionnel |

**Endpoint création :** `POST /stocks/ingredients`
**Endpoint modification :** `PATCH /stocks/ingredients/{id}`

### Réapprovisionnement

| Champ | Nom exact (API) | Type |
|-------|----------------|------|
| Quantité | `quantity` | number |

**Endpoint cible :** `POST /stocks/ingredients/{id}/restock`

### Config agent vocal (`/(app)/settings/voice-agent`)

Mêmes champs que step4 onboarding.
**Endpoint cible :** `PATCH /restaurants/me/agent-config`

---

## 5. État global

### Store Auth (Zustand)

```ts
interface AuthState {
  user: User | null          // objet user Supabase
  session: Session | null    // session Supabase complète (contient access_token)
  loading: boolean           // état de chargement initial
  setSession(session): void  // appelé par onAuthStateChange
  signOut(): Promise<void>   // supabase.auth.signOut() + reset store
}
```

**Synchronisation :** écouteur `supabase.auth.onAuthStateChange` dans `app/_layout.tsx` appelle `setSession()` à chaque changement d'état.

### Store Restaurant (Zustand)

```ts
interface RestaurantState {
  restaurant: Restaurant | null
  agentConfig: AgentConfig | null
  setRestaurant(restaurant): void
  setAgentConfig(agentConfig): void
  updateRestaurant(partial): void  // merge partiel
}
```

**Synchronisation :** alimenté après `GET /restaurants/me` réussi. Non persisté (rechargé à chaque session).

### Cache TanStack Query

| Query Key | staleTime | refetchInterval |
|-----------|-----------|----------------|
| `['restaurant']` | 60s | — |
| `['menu']` | 60s | — |
| `['reservations', date, status]` | 60s | — |
| `['orders', status, date]` | 60s | 30s (live) |
| `['stats', period]` | 5min | — |
| `['subscription']` | 60s | — |
| `['support-tickets']` | 60s | — |
| `['ticket', id]` | 60s | — |
| `['ticket-messages', id]` | 60s | — |
| `['faq-categories']` | 10min | — |
| `['faq-articles', categoryId]` | 10min | — |
| `['faq-article', id]` | 10min | — |
| `['ingredients']` | 60s | — |

**Config globale :** retry 2, staleTime 60s par défaut.

**Invalidations après mutation :**
- Mise à jour restaurant → invalide `['restaurant']`
- Mutation menu → invalide `['menu']`
- Mutation réservation → invalide `['reservations']`
- Mutation commande → invalide `['orders']`
- Mutation ticket/message → invalide `['support-tickets']`, `['ticket', id]`, `['ticket-messages', id]`
- Mutation ingrédient → invalide `['ingredients']`

---

## 6. Événements temps-réel

### Polling

- **Commandes (`/orders`) :** refetch automatique toutes les **30 secondes** (via `refetchInterval: 30_000`)

### Pas de WebSocket ni SSE

Aucun WebSocket ou Server-Sent Events implémenté. Le temps-réel est simulé par polling.

---

## 7. Permissions & Rôles

### Rôles

| Rôle | Description | Vérification |
|------|-------------|-------------|
| Restaurateur | Propriétaire du restaurant | JWT Supabase valide + `owner_id` match |
| Équipe (admin) | Géré dans `zanoxia-admin` | Non applicable dans cette app |

### Restrictions par fonctionnalité

| Fonctionnalité | Condition |
|---------------|-----------|
| Accès à l'app | Session Supabase valide |
| Agent vocal (config avancée) | `subscription.tier` = `growth` ou `premium` — sinon paywall affiché |
| Commandes (onglet) | `subscription.tier` = `growth` ou `premium` |
| Livraison | `subscription.tier` = `premium` |
| Accès données | Toujours scopé par `owner_id` / `req.userId` côté backend |

### Vérification paywall côté frontend

Composant `SubscriptionGate` : reçoit le tier requis, affiche un écran de blocage avec lien vers `/(app)/settings/subscription` si le tier actuel est insuffisant.

### Gestion compte en suppression

- Avant login → `GET /auth/check-pending-deletion?email=...`
- Si `pending: true` → redirection vers `/(auth)/account-pending-deletion`
- Option "Annuler la suppression" → `POST /auth/resend-reactivation { email }`

---

## 8. Fonctionnalités métier

### 8.1 Inscription et onboarding

1. L'utilisateur crée un compte avec son email, mot de passe, nom du restaurant et téléphone.
2. Un email de confirmation est envoyé. Il doit cliquer le lien avant de continuer.
3. Après confirmation, il est redirigé vers l'app et passe l'onboarding en 4 étapes :
   - **Step 1 :** Renseigner nom restaurant, nom/prénom propriétaire, téléphone.
   - **Step 2 :** Choisir un plan (Starter/Growth/Premium) → Stripe Checkout. Possible de passer cette étape (accès limité).
   - **Step 3 :** Saisir un brouillon de menu (catégories + plats) — état local, non envoyé au backend.
   - **Step 4 :** Configurer l'agent vocal (nom, message d'accueil, horaires, prix max commande).
4. Si le restaurant existe mais manque adresse/type de cuisine → step intermédiaire `step-restaurant-details`.

### 8.2 Dashboard

- Vue des statistiques du jour : appels, réservations, commandes, chiffre d'affaires.
- Bannière d'essai si statut `trial`, avec nombre de jours restants calculé depuis `trial_ends_at`.
- Liste des dernières réservations et commandes.
- Toggle pour activer/désactiver l'agent vocal (`PATCH /restaurants/me/toggle-agent`).
- Toggle pour marquer le restaurant ouvert/fermé (`PATCH /restaurants/me/toggle-open`).
- Bouton "Demander la configuration" pour solliciter l'équipe ZanoxIA.

### 8.3 Gestion du menu

- Liste des catégories et plats avec indication de disponibilité.
- Toggle rapide disponibilité d'un plat depuis la liste.
- Création d'un plat avec catégorie, nom, description, prix, allergènes, temps de préparation.
- Édition complète d'un plat existant.
- Suppression d'un plat.
- **Onglet ingrédients d'un plat :** associer des ingrédients du stock à un plat avec quantité utilisée par portion.

### 8.4 Réservations

- Liste filtrée par date (date picker) et/ou statut (`pending`, `confirmed`, `cancelled`, `completed`).
- Changement de statut d'une réservation directement depuis la liste ou le détail.
- Détail : nom client, téléphone, nombre de couverts, date/heure, notes, statut sync Google Calendar.

### 8.5 Commandes (Growth/Premium)

- Liste filtrée par statut et/ou date, rafraîchie toutes les 30 secondes.
- Statuts possibles : `pending` → `confirmed` → `preparing` → `ready` → `delivered` ou `cancelled`.
- Type de commande : `pickup` ou `delivery`.
- Détail : client, téléphone, articles commandés, adresse livraison, notes, heure estimée.

### 8.6 Statistiques

- Sélection de période : 7j, 30j, 3 mois, tout.
- Appels : total, delta vs période précédente, répartition par outcome (`reservation_created`, `order_created`, `info_provided`, `transferred`, `no_answer`, `out_of_scope`), record simultané.
- Réservations et commandes : total + chiffre d'affaires.
- Métriques calculées : temps gagné (heures), multiplicateur ROI, taux de conversion.
- Heatmap d'activité (jours/heures).

### 8.7 Support

- Création de tickets avec sujet, catégorie et message initial.
- Conversation textuelle avec l'équipe ZanoxIA (messages avec `sender_type: 'restaurant' | 'team'`).
- Statuts ticket : `open`, `in_progress`, `waiting_customer`, `resolved`, `closed`.
- Priorités : `low`, `medium`, `high`, `urgent`.
- Possibilité de rouvrir un ticket fermé/résolu.
- **Notes internes (`is_internal: true`) :** jamais affichées aux restaurateurs.

### 8.8 FAQ

- Navigation par catégories puis articles.
- Notation article : "Utile" / "Pas utile" (`POST /faq/articles/{id}/rate { helpful: boolean }`).

### 8.9 Agent vocal (settings)

- **Paywall :** fonctionnalité réservée aux plans Growth et Premium.
- Configuration : nom de l'agent, voix (`voice_id`), message d'accueil, langue, horaires d'activité par jour.
- Horaires : pour chaque jour de la semaine, définir heure d'ouverture/fermeture ou marquer fermé.

### 8.10 Abonnement

- Affichage tier actuel (Starter/Growth/Premium) et statut (actif, essai, inactif, impayé).
- Usage appels : consommés vs inclus dans le plan, date de réinitialisation.
- Essai : affichage des jours restants si statut `trial`.
- Upgrade plan → `POST /subscription/checkout { tier }` → Stripe Checkout (ouverture navigateur).
- Gestion abonnement existant → `POST /subscription/portal` → Stripe Customer Portal.

### 8.11 Google Calendar

- Liaison via OAuth (deep link `zanoxia://auth/callback`).
- Synchronisation des réservations vers Google Calendar.
- Déliaison possible.

### 8.12 Stocks / Ingrédients

- Liste des ingrédients du restaurant avec quantité en stock et seuil d'alerte.
- Ajout, modification, suppression d'ingrédients.
- Réapprovisionnement rapide (ajout de quantité au stock actuel).
- Association des ingrédients aux plats du menu (avec quantité utilisée par portion).

---

## 9. Types de données (référence exacte)

### Enums

```ts
SubscriptionTier    = 'starter' | 'growth' | 'premium'
SubscriptionStatus  = 'active' | 'inactive' | 'trial' | 'past_due'
OrderStatus         = 'pending' | 'confirmed' | 'preparing' | 'ready' | 'delivered' | 'cancelled'
OrderType           = 'pickup' | 'delivery'
ReservationStatus   = 'pending' | 'confirmed' | 'cancelled' | 'completed'
TicketStatus        = 'open' | 'in_progress' | 'waiting_customer' | 'resolved' | 'closed'
TicketPriority      = 'low' | 'medium' | 'high' | 'urgent'
TicketCategory      = 'technical' | 'billing' | 'setup' | 'menu' | 'feature' | 'other'
CallOutcome         = 'reservation_created' | 'order_created' | 'info_provided' | 'transferred' | 'no_answer' | 'out_of_scope'
IngredientUnit      = 'g' | 'kg' | 'L' | 'cl' | 'ml' | 'pièce' | 'portion'
SenderType          = 'restaurant' | 'team'
```

### Modèle Restaurant

```ts
Restaurant {
  id: UUID
  owner_id: UUID
  name: string
  phone: string
  owner_firstname?: string
  owner_lastname?: string
  owner_phone?: string
  address?: string
  cuisine_type?: string
  description?: string
  seats?: number
  subscription_tier: SubscriptionTier
  subscription_status: SubscriptionStatus
  stripe_customer_id?: string
  vapi_assistant_id?: string
  agent_phone_number?: string
  is_open: boolean
  monthly_calls_included: number
  monthly_calls_used: number
  calls_reset_date?: string
  trial_started_at?: string
  trial_ends_at?: string
  setup_completed_at?: string
  setup_requested_at?: string
  created_at: string
}
```

### Modèle AgentConfig

```ts
AgentConfig {
  id: UUID
  restaurant_id: UUID
  voice_id: string
  agent_name: string
  welcome_message?: string
  max_items_per_order: number
  max_order_price: number
  language: string
  active_hours?: object  // { monday: { open, close, closed }, ... }
  average_ticket: number
  is_active: boolean
}
```

### Modèle MenuItem

```ts
MenuItem {
  id: UUID
  restaurant_id: UUID
  category_id?: UUID
  name: string
  description?: string
  price: number
  prep_time_minutes: number
  can_parallel: boolean
  is_available: boolean
  image_url?: string
  allergens?: string[]
  position: number
  option_groups?: ItemOptionGroup[]
}
```

### Modèle Reservation

```ts
Reservation {
  id: UUID
  restaurant_id: UUID
  customer_name: string
  customer_phone: string
  party_size: number
  reservation_date: string   // YYYY-MM-DD
  reservation_time: string   // HH:MM
  status: ReservationStatus
  notes?: string
  google_event_id?: string
  created_at: string
}
```

### Modèle Order

```ts
Order {
  id: UUID
  restaurant_id: UUID
  customer_name: string
  customer_phone: string
  order_type: OrderType
  status: OrderStatus
  total_price: number
  estimated_ready_at?: string
  delivery_address?: string
  notes?: string
  items?: OrderItem[]
  created_at: string
}
```

### Modèle SupportTicket

```ts
SupportTicket {
  id: UUID
  restaurant_id: UUID
  assigned_to?: UUID
  subject: string
  status: TicketStatus
  priority: TicketPriority
  category: TicketCategory
  created_at: string
  updated_at: string
  resolved_at?: string
  messages?: TicketMessage[]
}
```

### Modèle TicketMessage

```ts
TicketMessage {
  id: UUID
  ticket_id: UUID
  sender_type: SenderType    // 'restaurant' (restaurateur) | 'team' (ZanoxIA)
  sender_id: UUID
  sender_name: string
  content: string
  is_internal: boolean       // si true, NE PAS afficher au restaurateur
  created_at: string
}
```

---

## 10. Points ambigus / informations manquantes

| Point | Statut |
|-------|--------|
| Step 3 onboarding (menu) : les données locales ne sont pas envoyées au backend — comportement attendu non spécifié | ⚠️ Ambigu |
| `active_hours` format exact (objet par jour) : structure non entièrement visible dans le code | ⚠️ À préciser avec le backend |
| `voice_id` : liste des valeurs acceptées (ElevenLabs voices) non documentée dans le frontend | ⚠️ Manquant |
| Step 4 onboarding : l'endpoint exact utilisé (`/restaurants/me/setup-agent` vs `/restaurants/me/agent-config`) est à confirmer | ⚠️ À vérifier |
| Dashboard : les stats quotidiennes viennent de `GET /stats?period=7d` ou d'un endpoint dédié — non confirmé (mock data utilisé dans le code actuel, BUG-007) | ⚠️ Bug connu |
| `calls_reset_date` et `trial_started_at` : peuvent être `null` à l'inscription (BUG-013) | ⚠️ Bug connu |
| Notifications push : structure présente mais logique non implémentée | ⚠️ Non implémenté |
| Google Calendar : flux OAuth complet non entièrement visible dans le code | ⚠️ Partiellement documenté |
| Commandes (Orders) : onglet existant dans l'app mais fonctionnalité listée comme "non encore implémentée" dans CLAUDE.md | ⚠️ Incohérence |
| `image_url` sur MenuItem : champ présent, mais upload d'image via expo-image-picker importé sans endpoint d'upload visible côté backend | ⚠️ Manquant |

---

*Généré le 2026-03-22 depuis le code source de `zanoxia-app/`.*
