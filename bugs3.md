# ZanoxIA — Journal de bugs #3

> Session de tests du 18/03/2026.
> Méthode : inscription réelle avec `zanoxia.dev@gmail.com` via l'API live (localhost:3000 + Supabase prod + Stripe test).
> Création du restaurant fictif **La Crêperie Bretonne** (Rennes) avec menu complet (13 items, 3 catégories, options garnitures).
> Monitoring simultané : API, Supabase REST, Stripe MCP, Gmail MCP.

---

## Compte de test créé

| Champ | Valeur |
|-------|--------|
| Email | zanoxia.dev@gmail.com |
| Supabase userId | 58924b21-a5a2-4431-b8e7-e72b35c8d774 |
| Restaurant | La Crêperie Bretonne — 12 Rue de la Paix, 35000 Rennes |
| restaurantId | eae5340e-3328-4347-b296-3331054ab166 |
| Stripe customerId | cus_UAnf4LELKwVsc2 |

---

## Bugs critiques

### BUG-009 — CRITIQUE — Menu jamais affiché dans l'app (double désynchronisation API ↔ app)

**Fichiers** :
- `zanoxia-api/src/menu/menu.service.ts` (réponse brute)
- `zanoxia-app/hooks/useMenu.ts:5-16`
- `zanoxia-app/app/(app)/menu/index.tsx:32`

**Symptôme observé** : `GET /menu` retourne des données réelles en base (13 items vérifiés dans Supabase), mais l'écran Menu de l'app affiche **toujours les mockMenuCategories et mockMenuItems**.

**Cause racine — double incohérence** :

1. **Structure de réponse** : l'API retourne un **array** de catégories directement `[{ id, name, menu_items: [...] }]`. Mais `useMenu.ts:16` type le résultat comme `MenuResponse = { categories: MenuCategory[] }`. Résultat : `data.categories` est `undefined` (on accède à `.categories` sur un array).

2. **Clé des items** : l'API inclut les items sous la clé `menu_items` (nom de la relation Supabase) par catégorie. L'app utilise `c.items` dans `menu/index.tsx:32` :
   ```ts
   const allItems = data?.categories?.flatMap((c) => c.items ?? []) ?? mockMenuItems
   //                                                   ^^^^^^^^ undefined, jamais 'menu_items'
   ```
   Double fallback vers les mocks : d'abord `data?.categories` est undefined, ensuite `c.items` serait undefined.

**Fix nécessaire — 2 correctifs** :

*Côté API* — wrapper la réponse dans un objet `{ categories }` et renommer `menu_items` → `items` dans la query Supabase :
```ts
// menu.service.ts
const { data } = await supabaseAdmin
  .from('menu_categories')
  .select('*, items:menu_items(*, item_option_groups(*, item_option_choices(*)))')
  // alias Supabase : menu_items → items
return { categories: data }
```

*Côté app* — si on ne corrige pas l'API, adapter `useMenu.ts` pour typer la réponse en array :
```ts
// useMenu.ts
queryFn: () => api.get<MenuCategory[]>('/menu'),
// et dans menu/index.tsx
const categories = data ?? mockMenuCategories
const allItems = data?.flatMap((c) => c.menu_items ?? []) ?? mockMenuItems
```

---

### BUG-010 — CRITIQUE — Trial non démarré si l'utilisateur passe l'étape abonnement

**Fichiers** :
- `zanoxia-api/src/auth/auth.service.ts:43-44`
- `zanoxia-app/app/(auth)/onboarding/step2-subscription.tsx:199`
- `zanoxia-api/src/subscriptions/subscriptions.service.ts:138-152`

**Symptôme observé** : après inscription via `POST /auth/register` + passage de step2 sans Stripe, Supabase confirme `trial_started_at: null`, `trial_ends_at: null`. Le bandeau "X jours restants" dans le dashboard ne peut pas s'afficher correctement.

**Cause racine** :

`auth.service.ts:43-44` insert le restaurant avec `subscription_status: 'trial'` mais **sans** `trial_started_at` ni `trial_ends_at` :
```ts
// auth.service.ts ligne 43-44
subscription_tier: 'starter',
subscription_status: 'trial',
// trial_started_at et trial_ends_at → null en base
```

Le trial ne se matérialise (dates renseignées) que via `POST /subscription/start-trial`. Or dans step2-subscription.tsx, le bouton "Passer cette étape" fait simplement :
```ts
// step2-subscription.tsx ligne 199
onPress={() => router.push('/(auth)/onboarding/step3-menu')}
// Aucun appel à /subscription/start-trial → trial jamais démarré
```

Le trial est correctement démarré uniquement via le flux Stripe Checkout (TEST 4 confirmé : appeler manuellement `start-trial` après le checkout fonctionne). Mais le cas "skip" est oublié.

**Fix** : appeler `POST /subscription/start-trial` dans le `onPress` du bouton "Passer cette étape" de step2, ou mieux : appeler `startTrial()` directement depuis `auth.service.ts` lors de `register()`.

---

## Bugs secondaires

### BUG-011 — `POST /subscription/start-trial` retourne HTTP 200 sans body

**Fichier** : `zanoxia-api/src/subscriptions/subscriptions.service.ts:138`

**Symptôme** : `startTrial()` retourne `Promise<void>` → NestJS envoie un `200 OK` avec body vide. `python3 -m json.tool` lève une erreur de parsing.

**Impact** : l'app peut crasher si elle tente de parser le body JSON de cette réponse. À vérifier dans `useSubscription.ts`.

**Fix** : retourner un body explicite depuis le controller :
```ts
return { success: true, trial_ends_at: trialEndsAt.toISOString() }
```

---

### BUG-012 — `POST /agent/setup` retourne un mock ID sans clé Vapi

**Fichier** : `zanoxia-api/src/agent/agent.service.ts` (à vérifier)

**Symptôme observé** : sans `VAPI_API_KEY` configurée, `POST /agent/setup` retourne `{"vapiAssistantId": "mock-assistant-id"}` avec HTTP 200 au lieu d'une erreur. Ce mock ID est probablement persisté dans `restaurants.vapi_assistant_id`.

**Impact** : en production si la clé n'est pas correctement injectée (Railway env var manquante), une fausse valeur est stockée en base. Les appels Vapi échoueront silencieusement.

**Fix** : lever une exception explicite si `VAPI_API_KEY` est absente :
```ts
if (!this.vapiApiKey) throw new BadRequestException('Vapi non configuré')
```

---

### BUG-013 — `calls_reset_date` jamais initialisé à l'inscription

**Fichier** : `zanoxia-api/src/auth/auth.service.ts` et `subscriptions.service.ts:138`

**Symptôme observé** : après inscription + start-trial, `calls_reset_date: null` en base (Supabase vérifié).

**Impact** : le reset automatique mensuel du compteur d'appels ne se déclenchera pas. Actuellement aucun `@Cron` actif (CLAUDE.md le confirme). Si un cron est ajouté ultérieurement, la date de référence sera manquante.

**Fix** : initialiser `calls_reset_date` lors du `startTrial()` :
```ts
calls_reset_date: new Date(now.getFullYear(), now.getMonth() + 1, 1).toISOString().split('T')[0]
```

---

### BUG-014 — Stripe customer créé sans `name`

**Fichier** : `zanoxia-api/src/subscriptions/subscriptions.service.ts:102-108`

**Symptôme observé** : `cus_UAnf4LELKwVsc2` créé dans Stripe sans `name` (confirmé via Stripe MCP fetch). Le `description` est aussi null.

```ts
// subscriptions.service.ts ligne 102-108
const customer = await this.stripe.customers.create({
  email: userRecord.user?.email,
  metadata: { restaurant_id, restaurant_name },
  // name: restaurant.name  ← ABSENT
})
```

**Impact** : le dashboard Stripe liste les customers uniquement par email, sans nom du restaurant. Difficile à identifier dans le Dashboard Stripe. Les métadonnées contiennent `restaurant_name` mais le champ `name` Stripe n'est pas renseigné.

**Fix** :
```ts
const customer = await this.stripe.customers.create({
  email: userRecord.user?.email,
  name: restaurant.name as string,
  metadata: { restaurant_id, restaurant_name },
})
```

---

## Incohérences de documentation

### INC-001 — Préfixe de route `/subscription` vs `/subscriptions`

**Fichiers** : `CONTEXT.md`, `zanoxia-api/CLAUDE.md`

- `CONTEXT.md` documente les routes avec `/subscription/checkout`, `/subscription/webhook`
- `zanoxia-api/CLAUDE.md` déclare le module avec préfixe `/subscriptions`
- **Tests réels confirment** : les routes répondent sous `/subscription` (sans 's')

Le CLAUDE.md de l'API est incorrect. À corriger pour éviter la confusion lors du développement.

---

## Bilan des tests (20 scénarios)

| # | Test | Résultat |
|---|------|----------|
| 1 | `GET /auth/check-email` (email inexistant) | ✅ `{exists: false}` |
| 2 | `POST /auth/register` | ✅ userId + restaurantId retournés |
| 3 | `POST /auth/login` | ✅ JWT + restaurant retournés |
| 4 | Supabase — user confirmé | ✅ `email_confirmed_at` set |
| 5 | Gmail — email de confirmation envoyé | ⚠️ Aucun email ZanoxIA reçu (attendu : le register bypass la confirmation) |
| 6 | `PATCH /restaurants/me` (address, cuisine_type) | ✅ OK |
| 7 | `POST /menu/categories` (×3) | ✅ OK |
| 8 | `POST /menu/items` (×13) | ✅ OK |
| 9 | `POST /menu/items/:id/option-groups` | ✅ OK |
| 10 | `POST /menu/option-groups/:id/choices` (×4) | ✅ OK |
| 11 | `GET /menu` — structure retournée | ❌ **BUG-009** : array + `menu_items` |
| 12 | `GET /subscription` | ❌ **BUG-010** : `trial_ends_at: null` |
| 13 | `POST /subscription/start-trial` | ⚠️ **BUG-011** : 200 sans body |
| 14 | `GET /subscription` après start-trial | ✅ dates correctes |
| 15 | `POST /subscription/checkout` | ✅ URL Stripe retournée |
| 16 | Stripe — customer créé | ⚠️ **BUG-014** : sans `name` |
| 17 | `POST /agent/setup` (sans Vapi) | ⚠️ **BUG-012** : mock-assistant-id |
| 18 | `GET /agent/config` | ✅ config par défaut |
| 19 | `GET /stats/` | ✅ données vides (normal) |
| 20 | `POST /restaurants` doublon | ✅ 409 Conflict correct |

---

## Données créées en base (vérifiées Supabase)

```
restaurants     → 1 (La Crêperie Bretonne)
menu_categories → 3 (Crêpes Salées, Crêpes Sucrées, Boissons)
menu_items      → 13 (4 salées, 5 sucrées, 4 boissons)
item_option_groups  → 1 (Garniture supplémentaire sur Complète)
item_option_choices → 4 (+Œuf, +Fromage, +Jambon, +Champignons)
agent_configs   → 1 (Sophie, is_active: false)
support_tickets → 1 (ticket de test)
```
