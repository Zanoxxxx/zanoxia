# ZanoxIA — Production Checklist

> Toutes les fonctionnalités à vérifier avant mise en production.
> Cocher ✅ = testé et validé dans la preview (app + admin + API).

---

## Auth & Onboarding

- [ ] Inscription email (nouveau compte)
- [ ] Vérification email (lien de confirmation)
- [ ] Connexion / déconnexion
- [ ] Mot de passe oublié
- [ ] Onboarding step 1 — infos restaurant (nom, téléphone, couverts)
- [ ] Onboarding step 2 — config agent (nom, message d'accueil, horaires)
- [ ] Guard routing `index.tsx` : restaurant déjà configuré → dashboard direct
- [ ] Guard routing : trial expiré → paywall
- [ ] Suppression de compte (`DELETE /auth/me`)

---

## Agent vocal

- [ ] Activation / désactivation de l'agent
- [ ] Mise à jour du nom et message d'accueil
- [ ] Mise à jour des horaires d'ouverture
- [ ] Capacité salle injectée dans le prompt (refus groupes > max)
- [ ] Appel entrant traité par l'agent Vapi
- [ ] Transfer call vers le vrai numéro du restaurant
- [ ] Webhook Vapi → création réservation automatique
- [ ] Logs d'appels visibles dans l'app
- [ ] Logs d'appels visibles dans l'admin

---

## Réservations

- [ ] Liste des réservations (app)
- [ ] Détail d'une réservation (app)
- [ ] Ajout manuel depuis l'app (`POST /reservations/manual`)
- [ ] Confirmation / annulation d'une réservation
- [ ] Réservation créée par l'agent (badge ⚡ IA)
- [ ] Tri par heure dans la journée
- [ ] Filtres : toutes / à confirmer / confirmées

---

## Support tickets ✅

- [x] Restaurant crée un ticket depuis l'app
- [x] Admin voit le ticket dans le dashboard
- [x] Admin répond (réponse client) → visible dans l'app
- [x] Admin envoie une note interne → **invisible** dans l'app
- [x] Isolation multi-restaurant (Kebab ne voit pas les tickets Tacos)
- [x] Test boule de neige bidirectionnel (app → admin → app)
- [ ] Statut ticket mis à jour (admin) → reflété dans l'app
- [ ] Assignation à un membre d'équipe

---

## FAQ

- [ ] Admin crée un article FAQ
- [ ] Admin publie / dépublie un article
- [ ] Restaurant voit les articles publiés dans l'app
- [ ] Recherche dans la FAQ
- [ ] Marquer un article "utile"

---

## Abonnements & Stripe

- [ ] Trial 7j auto-démarré à l'inscription
- [ ] Bannière trial avec countdown (couleur progressive)
- [ ] Stripe Checkout → paiement CB
- [ ] Webhook Stripe → activation abonnement
- [ ] Changement de plan (upgrade / downgrade)
- [ ] Portal Stripe (gestion facturation)
- [ ] Dépassement quota appels → facturation à l'appel (0,18€)
- [ ] Trial expiré → paywall affiché dans l'app
- [ ] Paiement échoué (`past_due`) → paywall

---

## Stats & Dashboard

- [ ] Stats du jour (appels, réservations)
- [ ] Quota appels du mois (jauge)
- [ ] Graphique appels sur la période
- [ ] Dashboard admin : MRR, restaurants actifs, tickets urgents
- [ ] Call logs avec transcriptions

---

## Settings

- [ ] Modifier infos restaurant (nom, adresse, téléphone)
- [ ] Modifier config agent (voix, message, horaires)
- [ ] Page abonnement avec countdown trial
- [ ] Notifications (à brancher)
- [ ] Google Calendar sync

---

## Admin (zanoxia-admin-v1)

- [ ] Auth équipe ZanoxIA (super_admin / support / commercial)
- [ ] Dashboard global (MRR, funnel conversion, alertes)
- [ ] Liste restaurants avec filtres
- [ ] Détail restaurant (infos, abonnement, appels, tickets)
- [ ] Modifier abonnement restaurant (super_admin)
- [ ] Gestion équipe (inviter, désactiver)
- [x] Tickets support (liste + détail + conversation)
- [ ] FAQ (création, édition, publication)
- [ ] RBAC server-side (pas seulement UI)

---

## Sécurité & Data

- [ ] RLS Supabase : chaque restaurant isolé
- [ ] Notes internes jamais exposées aux restaurateurs
- [ ] Service role Supabase jamais exposé côté client
- [ ] Rate limiting sur les endpoints sensibles
- [ ] JWT invalidé à la suppression de compte
