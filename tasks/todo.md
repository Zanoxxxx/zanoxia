# Plan — 7 Points métier ZanoxIA

> Session démarrée le 19/03/2026. Respecter CLAUDE.md global : plan first, minimal impact, prove it works.

## Ordre d'exécution

Vague 1 (parallèle — indépendants) :
- [x] Point 7 — Stripe portal URL ✅
- [x] Point 3 — Terminologie stats CA ✅
- [x] Point 1 — Suppression de compte ✅
- [x] Point 5 — Inscription simplifiée + paywall agent vocal ✅
- [x] Point 4 — Ingrédients en stock ✅

Vague 2 (après vague 1) :
- [x] Point 2 — Refonte design ✅
- [x] Point 6 — Temps de préparation ✅

---

## Point 7 — Correction lien Stripe [ ]

**Bug** : `subscriptions.service.ts` retourne `{ portalUrl }` mais l'app attend `{ url }` (PortalResponse).
`result.url === undefined` → catch → `https://billing.stripe.com` hardcodé.

### Checklist
- [ ] Modifier `zanoxia-api/src/subscriptions/subscriptions.service.ts` : `return { url: session.url }`
- [ ] Vérifier `CheckoutResponse` et `PortalResponse` dans `types/api.ts` — déjà `{ url: string }` ✓
- [ ] Tester : POST /subscription/portal → réponse `{ url: "https://billing.stripe.com/p/..." }`
- [ ] Tester : bouton "Gérer mon abonnement" ouvre portail Stripe réel

---

## Point 3 — Terminologie stats CA [ ]

**Problème** : "REVENUS GÉNÉRÉS" → doit être "CA GÉNÉRÉ". Card "Actions" agrège rés+commandes sans sens.

### Checklist
- [ ] `zanoxia-app/app/(app)/stats/index.tsx` ligne 170 : "REVENUS GÉNÉRÉS" → "CA GÉNÉRÉ"
- [ ] Séparer card "Actions" en 2 cards : "Réservations" (count) + "Commandes" (count)
- [ ] Vérifier cohérence avec le partage (déjà "CA via réservations" ✓)
- [ ] Tester visuellement les 3 corrections

---

## Point 1 — Suppression de compte [ ]

**Contexte** : `DELETE /auth/me` existe. L'app n'a que "Se déconnecter". BUG-005 (cascade incomplète) doit être corrigé en premier.

### Checklist
- [ ] Auditer `zanoxia-api/supabase/migrations/001_initial.sql` — FK ON DELETE CASCADE
- [ ] Si manquants : créer `zanoxia-api/supabase/migrations/002_cascade_fix.sql`
- [ ] Vérifier/compléter `zanoxia-api/src/auth/auth.service.ts::deleteMe()` — cascade complète
- [ ] `zanoxia-app/app/(app)/settings/index.tsx` — ajouter bouton "Supprimer mon compte" (zone danger)
- [ ] Double confirmation (Alert niveau 1 + saisie "SUPPRIMER")
- [ ] Câbler `useRestaurant()` à la place de `mockRestaurant` dans settings/index.tsx
- [ ] Tester : suppression → 401 sur tous les endpoints → zéro données en Supabase

---

## Point 5 — Inscription simplifiée + paywall agent vocal [ ]

**Objectif** : 1 écran (email + mdp + nom restaurant + tel) → POST /auth/register → email confirmation → dashboard.
Agent vocal verrouillé jusqu'à `trial_started_at !== null || status === 'active'`.

### Checklist
- [ ] `zanoxia-app/app/(auth)/register.tsx` — refonte : 4 champs, appel POST /auth/register NestJS
- [ ] `zanoxia-api/src/auth/dto/register.dto.ts` — rendre `address` et `cuisine_type` optionnels
- [ ] `zanoxia-app/app/(auth)/onboarding/step1-info.tsx` — supprimer (restaurant créé via register)
- [ ] `zanoxia-app/app/(auth)/onboarding/step2-agent.tsx` — supprimer
- [ ] `zanoxia-app/app/(auth)/onboarding/_layout.tsx` — supprimer si vide
- [ ] `zanoxia-app/app/(app)/settings/voice-agent.tsx` — ajouter paywall guard
- [ ] `zanoxia-app/app/index.tsx` — vérifier routing guard inchangé
- [ ] `zanoxia-app/types/api.ts` — adapter `RegisterPayload`
- [ ] Tester : inscription 4 champs → confirmation → dashboard (sans onboarding)
- [ ] Tester : voice-agent sans trial → paywall affiché
- [ ] Tester : voice-agent après start-trial → accessible

---

## Point 4 — Ingrédients en stock + association aux plats [ ]

**Objectif** : Table `ingredients` + `item_ingredients` + API CRUD + UI app.

### Checklist
- [ ] Créer migration `zanoxia-api/supabase/migrations/002_ingredients.sql`
- [ ] `zanoxia-api/src/stocks/stocks.service.ts` — CRUD ingrédients
- [ ] `zanoxia-api/src/stocks/stocks.controller.ts` — endpoints GET/POST/PATCH/DELETE ingredients
- [ ] `zanoxia-api/src/menu/menu.service.ts` — getItemIngredients, setItemIngredients
- [ ] `zanoxia-api/src/menu/menu.controller.ts` — endpoints /items/:id/ingredients
- [ ] DTOs : CreateIngredientDto, AddIngredientToItemDto
- [ ] `zanoxia-app/app/(app)/settings/ingredients.tsx` — nouvel écran (liste + stock)
- [ ] `zanoxia-app/app/(app)/menu/new.tsx` — section ingrédients de la recette
- [ ] `zanoxia-app/app/(app)/menu/[itemId].tsx` — section ingrédients de la recette
- [ ] `zanoxia-app/types/database.ts` — types Ingredient, ItemIngredient
- [ ] `zanoxia-app/types/api.ts` — interfaces réponses
- [ ] Tester : POST /stocks/ingredients → créer ingrédient
- [ ] Tester : POST /menu/items/:id/ingredients → associer ingrédient + quantité
- [ ] Tester : GET /menu → items incluent leurs ingrédients

---

## Point 2 — Refonte design [ ] ← après Point 5

**Objectif** : Zéro couleur hardcodée hors theme.ts. Cohérence dark mode. Données réelles partout.

### Checklist
- [ ] Audit de tous les fichiers .tsx : grep couleurs hexadécimales hardcodées
- [ ] `app/(auth)/register.tsx` — remplacer couleurs (après refonte Point 5)
- [ ] `app/(app)/settings/subscription.tsx` — remplacer couleurs light (#F0FFF4, #FFFFF0, etc.)
- [ ] Audit et correction de chaque écran restant
- [ ] Vérifier zéro `#FFFFFF`, `#F0FFF`, etc. hors theme.ts
- [ ] Test visuel sur simulateur iOS

---

## Point 6 — Temps parallèle + préparation par plat [ ] ← après Point 4

**Objectif** : Exposer prep_time_minutes/can_parallel dans l'UI. Endpoint calcul temps d'attente. Inject dans Vapi.

### Checklist
- [ ] `zanoxia-app/app/(app)/menu/new.tsx` — champs prep_time_minutes (stepper), can_parallel (switch)
- [ ] `zanoxia-app/app/(app)/menu/[itemId].tsx` — idem
- [ ] `zanoxia-api/src/orders/orders.service.ts` — méthode estimateWaitTime(items[])
- [ ] `zanoxia-api/src/orders/orders.controller.ts` — POST /orders/estimate-wait
- [ ] `zanoxia-api/src/agent/agent.service.ts` — injecter wait_time dans getMenuForAgent()
- [ ] Tester : formule séquentiel + parallèle correcte
- [ ] Tester : GET /menu/for-agent inclut le temps d'attente

---

## Résumé final
- Total fichiers touchés : ~35
- Nouvelles migrations : 1-2
- Nouveaux écrans : 1 (ingredients)
- Endpoints nouveaux : ~8
