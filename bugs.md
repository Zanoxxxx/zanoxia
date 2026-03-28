# ZanoxIA — Journal de bugs

> Découverts lors des tests d'auth du 18/03/2026 (32 scénarios sur API live + Supabase).

---

## ✅ Bugs corrigés

### BUG-001 — Client Supabase service role pollué par signInWithPassword()

**Fichiers** : `zanoxia-api/src/lib/supabase.ts`, `zanoxia-api/src/auth/auth.service.ts`

**Symptôme** : Toute inscription après un premier login retournait HTTP 500 "Impossible de créer le restaurant". Erreur Supabase : `42501 — new row violates row-level security policy for table "restaurants"`.

**Cause racine** : Le client `supabaseAdmin` (service role) est un singleton. Appeler `supabaseAdmin.auth.signInWithPassword()` stocke la session utilisateur dans ce client. Les appels DB suivants utilisent alors le JWT de l'utilisateur au lieu du service role → le RLS bloque l'INSERT car `owner_id ≠ auth.uid()`.

**Fix appliqué** :
```typescript
// Avant : un seul client pour tout
export const supabaseAdmin = createClient(URL, SERVICE_ROLE_KEY)

// Après : deux clients distincts avec persistSession: false
export const supabaseAdmin = createClient(URL, SERVICE_ROLE_KEY, {
  auth: { persistSession: false, autoRefreshToken: false }
})
export const supabaseAuth = createClient(URL, ANON_KEY, {
  auth: { persistSession: false, autoRefreshToken: false }
})
```
`signInWithPassword()` et `signUp()` → `supabaseAuth` uniquement.
Toutes les opérations DB → `supabaseAdmin` uniquement.

**Gravité** : Critique — rendait l'application inutilisable en production dès le 2ème utilisateur créé.

---

### BUG-002 — Erreur Supabase sur création restaurant non loggée

**Fichier** : `zanoxia-api/src/auth/auth.service.ts` ligne ~49

**Symptôme** : Le 500 "Impossible de créer le restaurant" ne loggait pas l'erreur Supabase réelle, rendant le diagnostic impossible.

**Fix appliqué** :
```typescript
if (restaurantError || !restaurant) {
  this.logger.error('Erreur création restaurant:', restaurantError) // ← ajouté
  throw new InternalServerErrorException('Impossible de créer le restaurant')
}
```

**Gravité** : Faible (observabilité) — sans ce log, BUG-001 aurait été impossible à diagnostiquer rapidement.

---

## ⚠️ Bugs découverts — à corriger

### BUG-003 — Reprise d'onboarding : redirect vers dashboard si restaurant déjà créé

**Fichier** : `zanoxia-app/app/index.tsx`

**Symptôme** : Si l'app est tuée après l'étape 1 (restaurant créé) mais avant les étapes 2-4 (abonnement, menu, agent), au redémarrage l'index détecte `data?.restaurant` et redirige directement vers le dashboard. L'utilisateur saute les étapes 2-4.

**Code actuel** :
```typescript
if (isError || !data?.restaurant) {
  return <Redirect href="/(auth)/onboarding/step1-info" />
}
return <Redirect href="/(app)/dashboard" />  // ← saute steps 2-4 si restaurant existe
```

**Ce qui manque pour corriger** :
- Un champ `onboarding_completed_at` (ou `onboarding_step`) dans la table `restaurants` en DB
- Migration SQL à ajouter
- Mise à jour de ce champ au moment où l'utilisateur termine l'étape 4
- Mise à jour de la logique de routing dans `index.tsx`

**Gravité** : Moyen — l'utilisateur arrive dans le dashboard sans avoir configuré son abonnement ni son agent. L'agent ne sera jamais actif.

---

### BUG-004 — Étapes 3 et 4 de l'onboarding ne persistaient pas

**Fichiers** : `zanoxia-app/app/(auth)/onboarding/step3-menu.tsx`, `step4-agent.tsx`

**Symptôme** :
- Step 3 (menu) : les données ne sont stockées qu'en `useState` local — aucun appel API. Si l'app est tuée, tout est perdu.
- Step 4 (agent) : le `onSubmit` fait juste un `setTimeout` + redirect. Aucune donnée envoyée à l'API.

**Ce qui manque pour corriger** :
- Step 3 : brancher les appels `POST /menu/categories` et `POST /menu/items` existants dans l'API
- Step 4 : brancher l'appel `PATCH /agent` ou `PUT /agent/config` existant dans l'API
- Les endpoints backend existent déjà — c'est uniquement le frontend à câbler

**Gravité** : Moyen — les données saisies pendant l'onboarding sont perdues à la moindre interruption.

---

### BUG-005 — DELETE /auth/me ne supprime pas les données en cascade complète

**Fichier** : `zanoxia-api/src/auth/auth.service.ts`, méthode `deleteMe()`

**Symptôme** : La suppression de compte ne supprime que `agent_configs` + `restaurants` + le compte auth. Les tables liées ne sont pas nettoyées :
- `menu_categories` / `menu_items` / `item_option_groups` / `item_option_choices`
- `reservations` / `orders` / `order_items`
- `call_logs` / `call_peaks`
- `support_tickets` / `ticket_messages`
- `daily_stocks`
- `agent_configs` (ok, supprimé)

En pratique, les FK ont `ON DELETE CASCADE` ou non selon la migration — à vérifier.

**Ce qui manque pour corriger** :
- Auditer la migration `zanoxia-api/supabase/migrations/001_initial.sql` pour vérifier quelles FK ont `ON DELETE CASCADE`
- Ajouter les `ON DELETE CASCADE` manquants sur les FK qui en ont besoin, OU
- Ajouter les suppressions en cascade explicites dans `deleteMe()`

**Gravité** : Faible en dev, potentiellement moyen en prod (données orphelines en DB).

---

### BUG-006 — RBAC zanoxia-admin uniquement côté client (sidebar)

**Fichier** : `zanoxia-admin/components/layout/Sidebar.tsx`

**Symptôme** : Les restrictions de rôle (`super_admin`, `support`, `commercial`) sont appliquées uniquement sur la navigation (items cachés). Aucune vérification côté serveur sur les pages elles-mêmes. Un `commercial` peut accéder directement à `/tickets` ou `/team` en tapant l'URL.

**Ce qui manque pour corriger** :
- Ajouter une vérification de rôle dans chaque Server Component protégé (ex: `getServerSession()` + check `session.user.role`)
- Ou créer un middleware Next.js qui lit le rôle depuis le token JWT et redirige si insuffisant
- Les rôles sont déjà dans le JWT NextAuth (`session.user.role`) — il suffit de les utiliser côté serveur

**Gravité** : Moyen en prod — les membres `commercial` pourraient accéder à des données tickets/équipe.

---

### BUG-007 — zanoxia-admin : données mock non remplacées par vraies requêtes

**Fichier** : `zanoxia-admin/lib/mock-data.ts`

**Symptôme** : Le dashboard admin utilise encore des données mockées. Les pages restaurants, tickets, FAQ lisent `mock-data.ts` au lieu de requêter Supabase via le service role.

**Ce qui manque pour corriger** :
- Remplacer les imports `mock-data` par des Server Actions ou des fetch Supabase dans chaque Server Component
- Le client Supabase server-side existe déjà dans `lib/supabase-server.ts`
- Travail de migration progressif page par page

**Gravité** : Critique fonctionnel — le dashboard admin ne reflète pas les vraies données.

---

## 🔍 Découvertes utiles pour les prochains bugs

### Architecture Supabase — règle d'or

Ne jamais appeler une méthode auth qui modifie la session (`signInWithPassword`, `signUp`, `signOut`, `setSession`) sur le client service role. Créer systématiquement deux clients avec `persistSession: false`.

### Ordre de suppression Supabase (sans ON DELETE CASCADE)

Pour supprimer un restaurant manuellement via l'API REST Supabase, l'ordre obligatoire est :
```
agent_configs → menu_items → menu_categories → restaurants → auth.users
```
Sinon erreur FK `23503`. Utile pour les scripts de nettoyage ou de migration.

### RLS + service role

Le service role contourne le RLS **uniquement** si la session du client est bien celle du service role. Si `persistSession: false` n'est pas configuré, le client peut conserver une session précédente et se comporter comme un client anonyme/utilisateur.

### Supabase error codes utiles

| Code | Signification | Contexte fréquent |
|------|--------------|-------------------|
| `42501` | RLS violation | Client mal configuré ou anon key sur opération admin |
| `23503` | FK violation | Suppression sans respecter l'ordre des dépendances |
| `23505` | Unique constraint | Email déjà existant, doublon de restaurant |
| `PGRST116` | `.single()` sans résultat | Utilisateur sans restaurant, token orphelin |

### Comportement du token Supabase après deleteUser()

Après `supabaseAdmin.auth.admin.deleteUser(userId)`, le token JWT existant de l'utilisateur est **immédiatement invalidé** côté Supabase. Tout appel API avec ce token renvoie 401. Confirmé par test en conditions réelles.

### Comportement du refresh token

Le refresh token reste valide jusqu'à ce que le compte soit supprimé ou le token révoqué explicitement. Un refresh token invalide renvoie HTTP 400 (pas 401) depuis l'endpoint Supabase `/auth/v1/token`.
