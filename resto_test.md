# Restaurants & Comptes Test — ZanoxIA

> Tous les noms préfixés "T " pour les distinguer des vrais restaurants.
> Mot de passe universel owners : `TestZanoxIA2026`
> Mot de passe admin : `ZanoxIA2026x`

---

## Admin test

| Champ | Valeur |
|---|---|
| Email | `admin@zanoxia.com` |
| Mot de passe | `ZanoxIA2026x` |
| Rôle | `super_admin` |
| URL admin-v1 | http://localhost:3002 |

---

## Restaurants test

### 1. T Le Kebab du Coin
| Champ | Valeur |
|---|---|
| **ID restaurant** | `e1489770-955e-4c03-a63b-5b8262b7832b` |
| **Owner user ID** | `ec003918-c506-4004-8ff2-455dbf1bb0f4` |
| **Email owner** | `t-kebab@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Kebab |
| Plan | Starter (79€) |
| Statut | `active` |
| Appels | 142 / 200 |
| Agent | Sophie |
| Téléphone | +33472000001 |
| Adresse | 12 rue de la Paix, Lyon 69001 |
| Réservations | 5 (3 confirmed, 1 pending, 1 completed) |
| Call logs | 10 |
| Tickets | 1 (urgent — agent muet) |

---

### 2. T Tacos Palace
| Champ | Valeur |
|---|---|
| **ID restaurant** | `90f02327-9478-4490-848a-2c39be2ce435` |
| **Owner user ID** | `3c04c554-9c54-4d18-a844-8a338200d3cc` |
| **Email owner** | `t-tacos@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Tacos |
| Plan | Growth (149€) |
| Statut | `active` |
| Appels | 287 / 400 |
| Agent | Alex |
| Téléphone | +33472000002 |
| Adresse | 45 avenue de la République, Lyon 69003 |
| Réservations | 4 (3 confirmed, 1 pending) |
| Call logs | 11 |
| Tickets | 1 (high — facturation) |

---

### 3. T Pizza Bella
| Champ | Valeur |
|---|---|
| **ID restaurant** | `68c1e0fa-4505-4fd7-8913-ab6dbd6fa033` |
| **Owner user ID** | `898d17df-6d9f-41b1-a41e-3e4bc3918e81` |
| **Email owner** | `t-pizza@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Pizzeria |
| Plan | Premium (249€) |
| Statut | `active` |
| Appels | 612 / 800 |
| Agent | Emma |
| Téléphone | +33472000003 |
| Adresse | 8 rue Mercière, Lyon 69002 |
| Réservations | 4 (3 confirmed, 1 pending) |
| Call logs | 10 |
| Tickets | 1 (medium — transcription) |

---

### 4. T Sushi Express
| Champ | Valeur |
|---|---|
| **ID restaurant** | `d3a53dc6-85f3-4dba-816b-3fe8f9bb6723` |
| **Owner user ID** | `94c8bdff-ff43-4012-86f8-61ee4855dd8d` |
| **Email owner** | `t-sushi@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Japonaise |
| Plan | Growth (149€) |
| Statut | `trial` (expire 2026-04-04) |
| Appels | 23 / 400 |
| Agent | Lucas |
| Téléphone | +33472000004 |
| Adresse | 23 rue Garibaldi, Lyon 69006 |
| Réservations | 3 (2 confirmed, 1 pending) |
| Call logs | 3 |
| Tickets | 1 (low — setup horaires) |

---

### 5. T Burger Nation
| Champ | Valeur |
|---|---|
| **ID restaurant** | `0ce9b45c-56d7-4df7-bccd-9d674be0b7e9` |
| **Owner user ID** | `224388b3-e9ee-4808-93ea-f94a14660759` |
| **Email owner** | `t-burger@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Burgers |
| Plan | Starter (79€) |
| Statut | `inactive` (trial expiré le 2026-02-17) |
| Appels | 0 / 200 |
| Agent | Nina (désactivé) |
| Téléphone | +33472000005 |
| Adresse | 67 cours Gambetta, Lyon 69007 |
| Réservations | 0 |
| Call logs | 0 |
| Tickets | 1 (medium — réactivation) |

---

### 6. T Crêperie Bretonne
| Champ | Valeur |
|---|---|
| **ID restaurant** | `4b50e0db-db2a-4ee1-bb7c-2002f32c6a8c` |
| **Owner user ID** | `358e27ed-4d1f-4952-9642-973243e398a8` |
| **Email owner** | `t-crepe@test.zanoxia.com` |
| **Mot de passe** | `TestZanoxIA2026` |
| Cuisine | Crêperie |
| Plan | Growth (149€) |
| Statut | `active` |
| Appels | 156 / 400 |
| Agent | Clara |
| Téléphone | +33472000006 |
| Adresse | 3 rue du Bœuf, Lyon 69005 |
| Réservations | 4 (3 confirmed, 1 pending) |
| Call logs | 8 |
| Tickets | 0 |

---

## Statistiques globales attendues dans l'admin

| Métrique | Valeur |
|---|---|
| Total restaurants | 6 |
| Actifs | 4 (Kebab, Tacos, Pizza, Crêperie) |
| Trial | 1 (Sushi) |
| Inactifs | 1 (Burger) |
| MRR estimé | 79 + 149 + 249 + 149 + 156 = **626€** (hors Burger inactif) |
| Total appels ce mois | 142+287+612+23+0+156 = **1220** |
| Tickets ouverts | 6 (dont 1 urgent, 2 high) |

---

## Données par plateforme

| Plateforme | URL | Credentials |
|---|---|---|
| zanoxia-api | http://localhost:3000 | — |
| zanoxia-admin-v1 | http://localhost:3002 | admin@zanoxia.com / ZanoxIA2026x |
| zanoxia-app-v1 | http://localhost:8082 | t-kebab@test.zanoxia.com / TestZanoxIA2026 |
