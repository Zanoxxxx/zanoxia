# ZanoxIA — Journal de bugs #2

> Découverts et corrigés lors de la session de tests approfondis du 18/03/2026.
> Focus : flux d'inscription avec emails dupliqués, confirmation email, redirection post-login.

---

## ✅ Bugs corrigés

### BUG-008 — Inscription avec email existant confirmé → faux succès "email envoyé"

**Fichiers** : `zanoxia-app/app/(auth)/register.tsx`, `zanoxia-api/src/auth/auth.service.ts`, `zanoxia-api/src/auth/auth.controller.ts`

**Symptôme** : Saisir un email déjà enregistré et confirmé affichait "Un lien de confirmation a été envoyé à votre adresse". Supabase ne renvoie jamais cet email (l'utilisateur existe déjà). L'utilisateur ne reçoit rien et ne sait pas quoi faire.

**Cause racine** : La protection Supabase anti-énumération. `supabase.auth.signUp()` avec un email déjà confirmé retourne `{ error: null, user: { identities: [] } }` — pas d'erreur, juste un tableau `identities` vide. Sans ce check, l'app supposait que l'inscription était réussie.

Le même comportement (`identities: []`) se produisait pour un email existant **mais non confirmé** : Supabase ré-envoie silencieusement le mail dans ce cas, mais l'app ne pouvait pas distinguer les deux cas.

**Fix appliqué — 3 couches de défense** :

1. **Pré-check backend** (`GET /auth/check-email`) : avant d'appeler `signUp()`, l'app interroge l'API qui utilise l'admin API Supabase pour vérifier l'existence et l'état de l'email. Si `exists: true && confirmed: true` → erreur affichée immédiatement, `signUp()` jamais appelé.

2. **Check `identities.length`** : si le pré-check échoue (réseau coupé), on laisse passer `signUp()` et on vérifie `signUpData.user.identities.length === 0` comme filet de sécurité.

3. **Check `error.message.includes('already registered')`** : conservé comme dernier recours pour les cas où Supabase lève explicitement une erreur.

**Comportement email non confirmé** : Si l'email existe mais n'est pas confirmé (`exists: true && confirmed: false`), on laisse passer volontairement jusqu'à `signUp()`. Supabase va ré-envoyer le mail de confirmation, et l'app affiche l'écran succès normalement — c'est le comportement souhaité.

**Nouveau endpoint ajouté** :
```typescript
// GET /auth/check-email?email=xxx
// auth.service.ts
async checkEmail(email: string): Promise<{ exists: boolean; confirmed: boolean }> {
  const { data, error } = await supabaseAdmin.auth.admin.listUsers()
  if (error) return { exists: false, confirmed: false }
  const user = data.users.find((u) => u.email?.toLowerCase() === email.toLowerCase())
  if (!user) return { exists: false, confirmed: false }
  return { exists: true, confirmed: !!user.email_confirmed_at }
}
```

**Gravité** : Haute — l'utilisateur était bloqué sans message d'erreur utile, impossible de se connecter ni de réinitialiser son mot de passe depuis cet état.

---

### BUG-009 — "Retour à la connexion" depuis l'écran succès d'inscription : mauvaise redirection

**Fichier** : `zanoxia-app/app/(auth)/register.tsx`

**Symptôme** : Après l'inscription réussie, le bouton "Retour à la connexion" renvoyait vers `/(auth)/login`. Ce comportement est correct en soi, mais le nom du bouton et le texte laissaient penser qu'une fois connecté on arriverait à la prochaine étape d'onboarding. En réalité, l'email n'ayant pas encore été confirmé, la connexion échouait avec "Email not confirmed".

**Cause racine** : Le flux attendu est : inscription → confirmation email → deep link → `auth/callback.tsx` → session active → `index.tsx` → onboarding step 1. Le bouton "Retour à la connexion" n'est qu'une option de secours. C'était une confusion UX, pas un bug bloquant, mais aggravé par BUG-010.

**Fix appliqué** : Clarification dans les textes de l'écran succès. Le bouton conserve la navigation vers `/(auth)/login` via `router.replace('/(auth)/login')`.

**Gravité** : Faible (UX) — pas bloquant mais source de confusion.

---

### BUG-010 — Login.tsx : navigation directe vers dashboard, bypasse index.tsx et l'onboarding

**Fichier** : `zanoxia-app/app/(auth)/login.tsx`

**Symptôme** : Après une connexion réussie, l'app naviguait directement vers `/(app)/dashboard`. Un nouvel utilisateur dont le restaurant n'était pas encore configuré arrivait dans le dashboard sans passer par l'onboarding. Pire : si l'onboarding était partiellement complété (restaurant créé en step 1, steps 2-4 non faits), l'utilisateur sautait la configuration de son abonnement et de son agent vocal.

**Cause racine** :
```typescript
// Avant
router.replace('/(app)/dashboard')  // ← bypass total de index.tsx
```

`index.tsx` est le seul endroit qui vérifie si le restaurant existe et redirige vers l'onboarding si nécessaire. Bypasser ce guard casse tout le routing conditionnel.

**Fix appliqué** :
```typescript
// Après — passe par index.tsx qui gère la redirection correcte
router.replace('/')
```

`index.tsx` vérifie ensuite :
- Pas de session → `/(auth)/login`
- Session + pas de restaurant → `/(auth)/onboarding/step1-info`
- Session + restaurant → `/(app)/dashboard`

**Gravité** : Haute — tout utilisateur nouvellement inscrit (après confirmation email) arrivait dans un dashboard vide/cassé au lieu de l'onboarding.

---

### BUG-011 — Absence de bouton "Renvoyer l'email de confirmation" sur l'écran succès d'inscription

**Fichier** : `zanoxia-app/app/(auth)/register.tsx`

**Symptôme** : Après l'inscription, l'utilisateur voyait un message statique "Vérifiez votre email" sans aucune action possible si l'email n'arrivait pas (spam, délai Supabase, etc.). Seul recours : relancer l'inscription avec le même email, qui aboutissait à BUG-008.

**Fix appliqué** : Ajout d'un bouton "Renvoyer l'email de confirmation" qui appelle `supabase.auth.resend({ type: 'signup', email })`. L'email de l'utilisateur est conservé en state (`registeredEmail`). Feedback visuel : bannière verte en cas de succès, bannière rouge en cas d'erreur.

```typescript
const handleResend = async () => {
  if (!registeredEmail) return
  const { error } = await supabase.auth.resend({
    type: 'signup',
    email: registeredEmail,
    options: { emailRedirectTo: `${API_URL}/auth/confirm` },
  })
  if (error) setGlobalError("Impossible de renvoyer l'email. Réessayez.")
  else setResendSuccess(true)
}
```

**Gravité** : Moyen — sans ce bouton, un utilisateur dont l'email était en spam n'avait aucun recours autonome.

---

## ⚠️ Bugs découverts — à corriger

### BUG-012 — `checkEmail()` appelle `listUsers()` sans pagination : O(n) sur tous les comptes

**Fichier** : `zanoxia-api/src/auth/auth.service.ts`, méthode `checkEmail()`

**Symptôme** : Pas encore visible (faible volume d'utilisateurs), mais la méthode actuelle charge **tous les utilisateurs** en mémoire pour trouver un email :
```typescript
const { data, error } = await supabaseAdmin.auth.admin.listUsers()
// puis .find() sur data.users
```

**Ce qui manque pour corriger** :
- L'admin API Supabase expose `getUserByEmail()` via le SDK mais pas dans toutes les versions. À vérifier si `supabaseAdmin.auth.admin.getUserByEmail(email)` est disponible dans la version actuelle de `@supabase/supabase-js`.
- Sinon, utiliser la recherche paginée : `listUsers({ filter: email })` si le paramètre `filter` est supporté.
- Alternative : stocker les emails dans une table `public.user_profiles` avec index unique, et requêter via SQL (plus performant et paginable).

**Gravité** : Faible en dev, Haute en prod à 10k+ utilisateurs (timeout, mémoire, coût API).

---

### BUG-013 — Pas de rate limiting sur `GET /auth/check-email`

**Fichier** : `zanoxia-api/src/auth/auth.controller.ts`

**Symptôme** : L'endpoint `/auth/check-email` est public (pas de guard). N'importe qui peut l'appeler en boucle pour énumérer les emails enregistrés dans la base, contournant la protection anti-énumération native de Supabase.

**Ce qui manque pour corriger** :
- Ajouter `@Throttle()` de `@nestjs/throttler` (déjà dans les dépendances) sur cet endpoint
- Ou déplacer la logique directement dans `register.tsx` en supprimant cet endpoint public et en utilisant uniquement le check `identities.length` côté client (moins fiable mais pas exposé)
- Recommandé : `@Throttle({ default: { limit: 5, ttl: 60000 } })` — 5 requêtes/minute par IP

**Gravité** : Moyen — exposition potentielle de la liste d'emails enregistrés.

---

### BUG-014 — Email de confirmation renvoyé sans délai minimum (spam Supabase)

**Fichier** : `zanoxia-app/app/(auth)/register.tsx`, bouton "Renvoyer l'email"

**Symptôme** : L'utilisateur peut cliquer "Renvoyer l'email de confirmation" indéfiniment. Supabase applique son propre rate limiting (1 email/minute par adresse), mais l'erreur retournée n'est pas spécifiquement gérée. L'utilisateur voit "Impossible de renvoyer l'email. Réessayez." sans comprendre pourquoi.

**Ce qui manque pour corriger** :
- Ajouter un cooldown côté UI : désactiver le bouton 60 secondes après chaque envoi
- Détecter le message d'erreur Supabase rate limit (`error.message.includes('rate limit')`) et afficher "Veuillez patienter avant de renvoyer un email"

**Gravité** : Faible (UX) — pas bloquant, Supabase gère le rate limiting côté serveur.

---

### BUG-015 — Deep link `zanoxia://auth/callback` non testé sur Android

**Fichier** : `zanoxia-api/src/auth/auth.controller.ts` (page HTML confirm), `zanoxia-app/app/auth/callback.tsx`

**Symptôme** : Le flux de confirmation email utilise un deep link `zanoxia://auth/callback`. Sur iOS, le scheme custom fonctionne généralement bien. Sur Android, l'Intent Filter doit être déclaré dans `AndroidManifest.xml` (géré par Expo via `app.json`). Ce deep link n'a pas été testé sur Android — il pourrait silencieusement échouer et laisser l'utilisateur sur la page HTML sans redirection.

**Ce qui manque pour corriger** :
- Vérifier `app.json` : `expo.android.intentFilters` avec le scheme `zanoxia`
- Tester le flux complet sur un émulateur Android : inscription → email → clic lien → deep link → session active
- Ajouter un fallback dans la page HTML si `window.location.href = deepLink` ne déclenche pas l'app (bouton "Ouvrir ZanoxIA" manuel déjà présent, mais pas de détection du timeout)

**Gravité** : Haute si l'app est disponible sur Android — bloque la confirmation email sur cette plateforme.

---

## 🔍 Découvertes utiles pour les prochains bugs

### Comportement Supabase anti-énumération — `signUp()` avec email existant

| Cas | `error` | `user.identities` | `email_confirmed_at` | Supabase envoie un mail ? |
|-----|---------|------------------|----------------------|--------------------------|
| Email inconnu | null | `[{ ... }]` (1 item) | null | Oui |
| Email existant confirmé | null | `[]` (vide) | renseigné | **Non** |
| Email existant non confirmé | null | `[]` (vide) | null | **Oui** (ré-envoi) |

La seule façon de distinguer "existant confirmé" de "existant non confirmé" est l'admin API (`listUsers()` ou `getUserByEmail()`). Le comportement `identities: []` est identique pour les deux cas côté client.

### Ordre de priorité des checks email en inscription

Pour une expérience utilisateur correcte, l'ordre recommandé est :

1. `GET /auth/check-email` (backend admin API) → message précis avant tout appel Supabase
2. `supabase.auth.signUp()` → laisse Supabase gérer le ré-envoi si non confirmé
3. Check `identities.length === 0` → filet de sécurité si le pré-check a échoué
4. Check `error.message.includes('already registered')` → dernier recours

### `index.tsx` comme unique point de routing conditionnel

Ne jamais utiliser `router.replace('/(app)/dashboard')` directement depuis les écrans auth. Toujours passer par `router.replace('/')` pour laisser `index.tsx` gérer la logique :
- Session absente → login
- Session + sans restaurant → onboarding
- Session + restaurant → dashboard

Tout bypass de `index.tsx` casse le guard d'onboarding.

### Tester le flux auth complet

Le flux minimal à tester à chaque modification auth :
1. Inscription email neuf → écran succès → mail reçu → clic lien → session active → onboarding
2. Inscription email existant confirmé → message d'erreur (pas d'écran succès)
3. Inscription email existant non confirmé → écran succès + ré-envoi mail
4. Login après confirmation → `index.tsx` → onboarding ou dashboard selon état
5. Login avant confirmation → "Email not confirmed" + bouton renvoyer

### Erreurs Supabase Auth supplémentaires

| Message | Cause | Réponse UI recommandée |
|---------|-------|------------------------|
| `Email not confirmed` | Connexion avant validation email | Afficher le banner "non confirmé" + bouton renvoyer |
| `Invalid login credentials` | Email ou mot de passe incorrect | Message générique (ne pas préciser lequel) |
| `User already registered` | Rare, désactivé si anti-énumération actif | Même message que identities=[] |
| `over_email_send_rate_limit` | Trop de mails envoyés à cette adresse | "Patientez avant de renvoyer un email" |
