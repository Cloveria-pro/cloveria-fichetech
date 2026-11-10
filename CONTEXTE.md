# CloverIA FicheTech — Contexte projet

> Dernière mise à jour : 2026-11-10 (Sprint 1 — prompts IA alignés sur les 7 unités officielles, commit b556585 ; Sprint 2 — normalisation des unités dans conversions.js, commit c7d7c95 ; Sprint 3 — signal des lignes incomplètes, commit e16f136 ; correctif matching prix IA (apostrophes/ligatures/espaces), commit 66fde6a ; Sprint 4 — signal d'incohérence de famille d'unité (pièce vs masse/volume), commit bbdf126 ; Sprint 5 — message d'information sur le prix d'un ingrédient du catalogue en mode édition, commit aa40d5a ; Sprint 6 — reconnaissance d'une ligne issue d'une sous-recette et avertissements adaptés, commit 32e3804 ; Sprint 7 — fin des ingrédients catalogue fantômes créés pour un nom de sous-recette, commit 3b670d0 ; Sprint 8 — identifiant de sous-recette stocké dans la ligne, commit 255cb1b ; Sprint 9 — préparation serveur du calcul de prix d'une sous-recette, commit ee73ccd ; Sprint 10 — effacement de l'identifiant de sous-recette sur association catalogue/prix modifié à la main, commit fe90bbc ; Sprint 11 — catalogue chargé une seule fois par appel au lieu d'une fois par recette, commit e138634 ; Sprint 12 — prix d'une ligne suivie recalculé depuis sa sous-recette, commit f8ffb88 ; Sprint 13 — libellé du coût unitaire des sous-recettes corrigé (EUR/kg, EUR/L, EUR/pièce), commit c8240ec ; Sprint 14 — affichage d'une ligne suivie comme un ingrédient (prix verrouillé, étiquette cohérente), commit ab36acd ; Sprint 15 — suppression de l'avertissement trompeur des anciennes lignes de sous-recette, commit 193780e ; 2026-10-08 — audit de pré-lancement : S1 écritures multi-tenant, commit e3eb40e ; S2a webhook Stripe, commit b9bd046 ; S3 suppression de la bibliothèque xlsx, commit 7fd5c94 ; S4 fin du repli sur les ingrédients demo, commit 61fc55e ; 2026-10-09 — S5 alias par utilisateur (d640173) ; S2b Stripe identifiant utilisateur et handlers (84e4833) ; S2c portail client (2e85441) ; S6 réponses de profil sans jetons (b3faf40) ; S7 quota IA (d1ba0fe) ; S2d délai de grâce 7 jours (594c521) ; S8 erreurs IA et finitions (056b95e) ; 2026-10-12 — test réel d'un paiement de bout en bout réussi (voir « Audit de pré-lancement »), plan Render payant 7 $/mois ; audit de cohérence CONTEXTE.md ↔ code : corrections de documentation ; S9 suppression de compte et Stripe (0c47cf9) ; S10 effacement réel à la suppression de compte (6823d8e) ; C1 déconnexion propre sur session invalide (6b65a09) ; C2 confirmation d'e-mail accessible dans tous les cas (9a1868d) ; S11 date de fin d'abonnement et prévenance (144014d) ; S12 effacement automatique en simulation (5db4b29) ; S12b échec d'envoi de la prévenance (ad6b723) ; S12c texte final de la prévenance (372643c) ; 2026-10-15 — SEC1 JWT_SECRET obligatoire en production (1176ed5) ; textes légaux alignés : P1 (5123e67), P1b (4e12663), CGU (b17186d) ; E1 relance post2 (a091c2a) ; A1 effacement réel depuis l'admin (6d90a05), A2 comptes test stricts (62199a5), A3 écran admin aligné (882fc5e) ; CGU-2 acceptation des CGU vérifiée côté serveur (265e70d), CGU-3 libellé de la case (8647a77) ; ordre d'activation corrigé, points ouverts ajoutés ; corrections route /api/auth/account, point (r), titre État d'activation ; 2026-10-16 — documentation de NOTIF-1 (6e81825), UNIQ-1 (55eb82e), ORPHELINS-1 (733ad85), ADMIN-4 (97049ee), mesure de la base, décisions Atlas et SIRET, ordre d'activation mis à jour ; 2026-10-20 — documentation de RESEND-1 (9c167ea), LOGS-1 (5bce957), PROXY-1/2/3 (b62bcec, 2e38ad1, 8ba585d), CLIENT-DIRECT-1 (f6bfc8f), REGISTER-1 (ac8a38d), points ouverts ajoutés ; test réel Stripe de bout en bout du 2026-10-20, Console Anthropic, points ouverts tt à xx ; 2026-10-22 — documentation de ABO-TEXTE-1 (f6c9ff2), corrections (premier paiement possible dès l'inscription, Console Anthropic), points ouverts yy à ccc ; 2026-10-23 — documentation de DOUBLE-ABO-2 (b88cf0d) et DOUBLE-ABO-3 (2d24b6c), points ouverts ddd à iii ; 2026-10-23 — S13 sans objet, bêta couverts, points ouverts jjj à lll ; 2026-10-23 — précision bêta-testeurs (3, dont 1 sans compte) ; 2026-10-24 — test réel du 2026-10-23, frais de test de 1,11 €, e-mail de confirmation reçu sur Gmail, DMARC constaté dans la zone DNS ; 2026-10-24 — documentation de SEC-DEPS-1 (40d090b) et FACTURE-1 (c1a1af6), points ouverts mmm à rrr ; 2026-10-24 — documentation de PDF-1 (313a05f), test de l'export PDF après SEC-DEPS-1 (dompurify), points ouverts sss à uuu ; 2026-10-26 — documentation de FOODCOST-1 (1656c34), PARAM-TVA-1 (7eb5812), FOODCOST-2 (b1cda8f), CARTE-SEUILS-1 (b1e2e20), STATUT-LABELS-1 (a0c42be), ING-EDIT-1 et 2 (188452d, f6088d6), DECIMAL-1 et 2 (5a526a8, e9d996a), QTE-FORMAT-1 (96b6950), TEXTES-1 (4717652), CARTE-PRIX-1 (d57fbe8), CARTE-REFRESH-1 (93686bf), points ouverts vvv à eeee ; 2026-10-27 — documentation de FICHE-ANNULER-1 (285a515, validé en production le 2026-10-27), points ouverts ffff à iiii ; 2026-10-27 — documentation de BACKUP-1 (fb6b7b5) ; 2026-10-27 — documentation de BACKUP-2b (9064484) et des limites de la sauvegarde, points ouverts kkkk à pppp ; 2026-10-27 — documentation de MENU-ENG-1b (0de8755) et de l'état d'activation de l'effacement automatique ; 2026-10-28 — documentation de MENU-ENG-2b (eac1685, validé en production le 2026-10-28), point 29 et (tttt) résolus ; 2026-10-28 — documentation de MENU-ENG-3b (242613c), point (qqqq) résolu ; 2026-10-30 — documentation des sprints allergènes : ALLERG-1b liste unique des 14 allergènes (a105740) ; ALLERG-2 détection depuis les ingrédients et les étapes, bouton Recalculer (849b224) ; ALLERG-2b recalcul sans confirmation, détection à l'enregistrement (35e25fe) ; ALLERG-4b ingrédients des sous-recettes (8710c34) ; ALLERG-5 mots-clés et exclusions complétés (56a8747) ; ALLERG-3b mentions « indicatif, à vérifier », article 9 des CGU, Aide (7edd51a) ; bugs 1 à 3 corrigés, points ouverts uuuu à ddddd ; 2026-10-30 — documentation des photos de plat : PHOTO-1b (8ed029c), PHOTO-2b (5a13a2b), PHOTO-3 (437eb6d), points ouverts eeeee à lllll, corrections (arborescence, export Allergènes, QR Code, (ffff), (hhhh)) ; 2026-10-30 — documentation de SEARCH-1b (c904e50), SEARCH-2 (569990d), ING-LISTE-A (b93d2e6), ING-TRI-1 (0502004), points ouverts mmmmm à vvvvv, corrections ((cccc), Export PDF, version html2pdf.js, tests photo) ; 2026-11-02 — documentation de la refonte visuelle du tableau Ingrédients : ING-VISU-1 (e89a0a6), ING-VISU-2 (b651f1e), ING-VISU-3 (0fb1294), ING-VISU-4 (929d503), ING-VISU-5 (b6314b8), ING-CAT-1 (4463503), ING-CAT-2 (8bcea64), (ttttt) et (vvvvv) traités, points ouverts wwwww à zzzzz ; 2026-11-03 — documentation des sprints du 2026-11-02 au 2026-11-03 : ING-STICKY-2 à 5 en-tête du tableau Ingrédients collé (b641927, 97b878f, 8b68f06, 317f9a8) ; ING-HIST-2 fenêtre d'historique des prix (1bf8c89, relance 6cec361) ; ING-LEAVE-2 avertissement avant de quitter (e439847) ; DASH-2 refonte du dashboard (22e9f0c) ; DASH-3 carte « Prix qui bougent » (747a77e) ; ING-FICHE-1b ingrédients créés depuis une fiche avec leur prix (23ee306) ; ING-FICHE-2 (08666d7), ING-FICHE-2c (ded2df9), ING-FICHE-2b (68096ad) unité du prix et message de famille en modification ; ING-FICHE-3 (19a80e2) et ING-FICHE-3b (fe5fe7f) nouvelle fiche ; ING-FICHE-5 prix géré par le catalogue (6ef9149) ; ING-FACT-1b prompt de facture (b7d4548) ; ING-FACT-2 conversion des prix de facture (737e7e7) ; ING-FACT-3b rapport d'impact (a8cfe80) ; bugs 18 et 20, (zzz) et (aaaa) mis à jour, points ouverts du 2026-11-03 ; notes de mise à jour sur (yyy), (iiii), (eeee) et les bugs 13, 18 et 27 ; 2026-11-03 — documentation de FICHE-TITRE-1 (ab10381), FICHE-TEXTE-1 (a1e2a5d) et FICHE-TEXTE-2 (9a06e1e) accents de la page de création de fiche ; ALLERG-LAIT-1 (67bed20) beurres d'amande, de noisette et de cajou ; HIST-DATE-1 (e01a861), HIST-DATE-2 (5610150) et HIST-DATE-3 (5f1da56) date de l'historique des prix ; (ddddd) corrigé, (aaaaa) sans effet visible, (zzzz) mis à jour, points ouverts aaaaaa à ffffff ; 2026-11-04 — documentation des sprints du 2026-11-03 au 2026-11-04 : ORGA-DATE-1 (7c77212), FICHE-TEXTE-3 (d734e77), ORGA-LIBELLE-1 (fcfc5f8), ORGA-DATE-2 (871e9b7), DASH-AGENDA-1 (4c8a7d3), DASH-AGENDA-2 (afa8c1d), AGENDA-HEURE-1 (760fc8e), ORGA-COULEURS-1 (11566bb), ORGA-POINTS-1 (6d55bcb), ORGA-STATUT-1 (40893e4), ALLERG-FAUXPOS-1 (e12194f) ; PHOTO-CADRE-1 (d05c4af) et PHOTO-TOAST-1 (08ed478), poussés mais non vérifiés en production, audit PHOTO-AUDIT-1 ; décisions de Seb ; (eeeee), (ggggg), (hhhhh), (ffffff), (dddddd) corrigés, (aaaaaa) corrigé en partie, (fffff), (iiiii), (xxxx), (zzzz), (yyyyy) mis à jour, points ouverts gggggg à nnnnnn ; 2026-11-05 — documentation des sprints du 2026-11-04 : SOUS-DUPLIQUER-1 (ad8d38f), BARRE-FICHE-1 (cf15969), BARRE-FICHE-2 (6d154d4), BARRE-FICHE-3 (b58e061), ING-STICKY-1 (024c052), ING-STICKY-3 (b266d01), ING-SUPPR-1 (1c5a727), lectures BOUTONS-AUDIT-1 et ING-STICKY-2, SCROLL-1 abandonné ; décisions de Seb (HEIC, DASH-AGENDA-3, « pincée », confirmation d'« Annuler ») ; recommandation de Claude non contestée sur Cartes ; correction du marqueur `_source` du pack exemple ; (fffff), (llllll), (mmmmmm), (dddd), (www), (gggggg) mis à jour, confirmation après « Sauvegarder » faite, points ouverts oooooo à tttttt ; 2026-11-06 — documentation de la visite guidée : ONBOARD-1 (lecture), ONBOARD-2 (886c9df), ONBOARD-3 (43b8f48), validés en production sur ordinateur ; décisions de Seb (« IA » deux fois au plus, pas de « — », logo = favicon) ; recommandations de Claude (mascotte chef, « — » du reste de l'application) ; notes techniques driver.js ; (mmmmmm) mis à jour, points ouverts uuuuuu à yyyyyy ; 2026-11-06 — onboarding décrit en 5 écrans ; documentation de ONBOARD-4 (lecture), ONBOARD-5 (51f54de), ONBOARD-6 (1309760), ONBOARD-7 (30cd7ff), HOOKS-1 (lecture) ; décisions de Seb (« Supprimer les exemples » et ING-AUTO-1b abandonnés, 7 étapes conservées, mascotte validée, infobulles au toucher avec le responsive) ; règle technique pages publiques et hooks d'App.jsx ; (mmmmmm), (oooooo) mis à jour, points ouverts zzzzzz à ggggggg ; pack exemple : écran 4 et valeur 'blank' corrigés ; schéma users : examplePackChoice corrigé ; 2026-11-08 — documentation de FC-COHERENCE-1 (8606375), ONBOARD-8 (dff68d3), ONBOARD-9 (8a75612), PARAM-PROFIL-1 (497d3b8), ONBOARD-10 (4c49b6e), TOUR-TEXTE-1 (ca1972f), PRIX-HT-TTC-2 (01d6ea8), PRIX-APPLIQUER-1 (ac91a6e) ; onboarding décrit en 6 écrans ; décisions de Seb du 2026-11-06 au 2026-11-08 ; HOOKS-1 : six hooks ; prix suggérés HT et TTC ; (sss), (vvv), (wwwww), (tttttt), (zzzzzz), (bbbbbbb), (ccccccc), (eeeeeee) mis à jour ; statuts de rentabilité : getIndicator au lieu de fcLabel ; points ouverts hhhhhhh à rrrrrrr ; validations en production des sprints du 2026-11-06 au 2026-11-08, police réelle (Inter forcée) et ONBOARD-5 précisés ; 2026-11-10 — documentation du chantier responsive : sprints RESP (voir « Responsive téléphone et tablette »), LEGAL-1 (d327775, Politique de confidentialité et journaux), points (kkkk) à (pppp) annotés, (kkkk) : décision de Seb sur la purge, (tttttt) mis à jour)

---

## Vision produit

CloverIA FicheTech est un **assistant chef hybride** pour restaurateurs indépendants. L'application couvre :
- **Fiches techniques** : création par IA (description libre → fiche structurée), calcul food cost temps réel, export PDF
- **Food cost** : suivi coût matière par portion, food cost cible paramétrable, prix de vente suggéré
- **Organisation quotidienne** : agenda intégré, rappels/événements/notes, widget J0→J+2 sur le dashboard, anecdote du jour
- **CRM interne** : page admin protégée, vue complète des inscrits, pilotage commercial

---

## Clients cibles

- Restaurateurs indépendants
- Chefs de cuisine
- Traiteurs
- Cuisines professionnelles souhaitant maîtriser leurs coûts

---

## Business model

- Abonnement **39 €/mois** sans engagement
- Essai gratuit **14 jours** sans carte bancaire
- Stripe en mode **live** configuré
- **Accès à vie** possible manuellement via CRM admin (`subscriptionStatus: 'lifetime'`)
- Cible : restaurateurs indépendants, chefs, traiteurs
- Stripe : abonnement 39 €/mois, parcours nominal testé le 2026-10-09 (paiement, activation, portail, résiliation, remboursement) ; test de bout en bout le 2026-10-20 (paiement, activation, suppression du compte avec annulation immédiate de l'abonnement, remboursement) ; chemin du paiement échoué non testé (voir « Audit de pré-lancement »)

---

## État actuel du projet

- V1 en **production** sur `app.cloveria-pro.fr`
- 1 bêta-testeur actif ; 2 comptes bêta (betaAccess) créés mais inutilisés (précision de Seb, 2026-10-23 : 3 bêta-testeurs, dont 1 actif, 1 avec un compte mais sans usage, 1 sans compte créé ; les deux comptes existants ont le statut lifetime dans le CRM)
- Google Search Console en attente de validation DNS

---

## URLs de déploiement

| Environnement | URL |
|---|---|
| **Backend (Render)** | `https://cloveria-fichetech.onrender.com` — plan payant 7 $/mois depuis le 2026-10-12 |
| **API base** | `https://cloveria-fichetech.onrender.com/api` |
| **Frontend app (Vercel)** | `https://app.cloveria-pro.fr` — configuré via `client/vercel.json` |
| **Landing page (Vercel)** | `https://cloveria-pro.fr` — repo séparé `cloveria-landing` |
| **Health check** | `GET /api/health` → `{ "status": "ok" }` |

**Compte démo** : `demo@cloveria.fr`  
Créé automatiquement au démarrage du serveur si absent (`user_id: "demo"`). Champs `emailVerified: true` et `onboardingComplete: true` forcés à chaque démarrage via `db.js`.

**Render — Root Directory = `server`** : le service Render est configuré (tableau de bord Render, pas dans le dépôt) avec Root Directory `server` — le Build Command s'exécute depuis `server/`. **`render.yaml` du dépôt ne reflète pas ce réglage** : c'est le tableau de bord Render qui fait foi. Conséquence directe : **le serveur ne doit importer aucun fichier situé hors de `server/`** (voir Sprint 9, `server/lib/conversions.js`).

**Un commit qui ne touche que `client/` ne redéploie pas le serveur** (Render) — seul Vercel se redéploie dans ce cas.

**`CORS_ORIGIN` sur Render** : les requêtes venant de l'adresse technique Vercel `cloveria-fichetech.vercel.app` sont refusées par le serveur (non incluse dans `CORS_ORIGIN`) — l'application y affiche des listes vides, **sans aucun message d'erreur visible**. Toujours utiliser `app.cloveria-pro.fr`.

**Chemin réseau et `trust proxy`** (PROXY-1/2/3 : `b62bcec`, `2e38ad1`, `8ba585d` ; CLIENT-DIRECT-1 : `f6bfc8f`) : `Login.jsx` et `Register.jsx` appellent directement Render via `API_URL`, comme `api.js` (un seul chemin réseau vers l'API). `server/index.js` règle `app.set('trust proxy', 2)` : Render (proxy interne) + Cloudflare, vérifié en production le 2026-10-19 par une mesure sans IP (2 entrées `X-Forwarded-For`, adresse vue = visiteur). Pourquoi pas une autre valeur : via Vercel il y aurait 3 entrées, donc aucune valeur ne conviendrait aux deux chemins. À revérifier si l'hébergement ou le chemin réseau change : les limiteurs de tentatives en dépendent. `client/vercel.json` garde sa réécriture `/api/*` vers Render.

**Cache du bundle client** : après un déploiement du frontend, un rechargement forcé (Ctrl+Maj+R) peut être nécessaire pour obtenir le nouveau bundle JS (cache navigateur).

---

## Stack technique

### Backend (`server/`)
- Node.js 20+, ES modules (`"type": "module"`)
- Express 4.18
- **MongoDB Atlas M0**, driver natif `mongodb` v6 (pas Mongoose), base : `cloveria`
- Auth : `jsonwebtoken` (JWT 7j) + `bcryptjs`, `req.userId` injecté par middleware
- IA : `@anthropic-ai/sdk`, modèles `claude-sonnet-4-6` (analyser-ventes, analyser-fiche, structurer) et `claude-haiku-4-5-20251001` (analyser-facture, description-commerciale)
- Upload : `multer` (mémoire, 10 Mo max, JPEG/PNG/WebP/PDF)
- IDs : `uuid` v4 pour toutes les entités
- Emails : **Resend uniquement** (`resend` package) — nodemailer non utilisé
- Cron : `node-cron` (quotidien 9h00 — relances essai + lifecycle)
- Dev : `node --watch index.js`

### Frontend (`client/`)
- React 18, Vite 5
- React Router v6
- Recharts 3 (graphiques sparkline historique prix, Menu Engineering)
- `@dnd-kit/core` + `@dnd-kit/sortable` + `@dnd-kit/utilities` (drag & drop)
- `html2pdf.js` 0.14.0, avec html2canvas 1.4.1 (export PDF fiches techniques et exports des cartes)
- `driver.js` (product tour onboarding)
- Build : `vite build` avec code splitting manuel (vendor-react, vendor-charts, vendor-dnd, vendor-pdf, vendor-tour) | Dev : `vite`

### Lancer en local
```bash
npm run install:all   # installe server + client
npm run dev           # lance les deux en parallèle (concurrently)
```

---

## Variables d'environnement (serveur)

| Variable | Obligatoire | Description |
|---|---|---|
| `MONGODB_URI` | Oui | URI MongoDB Atlas |
| `ANTHROPIC_API_KEY` | Oui | Clé API Anthropic |
| `JWT_SECRET` | Oui (prod) | Obligatoire en production (`RENDER` défini ou `NODE_ENV=production`) : sans elle, le serveur refuse de démarrer (SEC1, `1176ed5`). Hors production, repli local `cloveria-fichetech-secret-2026` conservé. |
| `PORT` | Non | Défaut : `3001` |
| `CORS_ORIGIN` | Non | Origines autorisées, séparées par virgule (défaut : `*`) |
| `RESEND_API_KEY` | Oui (prod) | Clé API Resend — emails transactionnels et relances |
| `RESEND_FROM_EMAIL` | Non | Expéditeur des e-mails Resend (`notifications.js`, `verification.js`) — défaut : `CloverIA <contact@cloveria.fr>` |
| `APP_URL` | Non | URL de l'app (défaut : `https://app.cloveria-pro.fr`) — utilisée dans les liens des emails, et aussi comme `return_url` du portail client Stripe (`stripe.js`) |
| `ADMIN_SECRET` | Oui (prod) | Clé secrète pour l'accès à la route `/api/admin` (header `X-Admin-Key`) |
| `INTERNAL_NOTIFICATION_EMAIL` | Non | Email interne pour notifications nouveau client / suppression compte (défaut : `contact@cloveria.fr`) |
| `STRIPE_SECRET_KEY` | Oui (prod) | Clé secrète Stripe (`sk_live_...` ou `sk_test_...`) |
| `STRIPE_PUBLISHABLE_KEY` | Oui (prod) | Clé publique Stripe — non lue par le serveur (usage côté client non vérifié) |
| `STRIPE_PRICE_ID` | Oui (prod) | ID du prix Stripe pour l'abonnement 39 €/mois |
| `STRIPE_WEBHOOK_SECRET` | Oui (prod) | Secret de signature des webhooks Stripe (`whsec_...`) |
| ~~`EMAIL_USER`~~ | — | Obsolète — remplacé par Resend |
| ~~`EMAIL_PASS`~~ | — | Obsolète — remplacé par Resend |

---

## Structure des fichiers

```
cloveria-fichetech/
├── package.json                    # scripts dev + install:all (concurrently)
├── CONTEXTE.md                     # ce fichier
├── server/
│   ├── index.js                    # point d'entrée Express, montage routes, crons quotidiens
│   ├── db.js                       # singleton getDb() + seed automatique + fix compte démo
│   ├── env.js                      # chargement dotenv
│   ├── middleware/
│   │   ├── auth.js                 # vérifie JWT → req.userId + updateLastSeen (throttle 5min)
│   │   ├── checkAccess.js          # vérifie trial/active/lifetime → 403 trial_expired si expiré
│   │   └── rateLimit.js            # limiteur de tentatives en mémoire, clé = req.ip (REGISTER-1)
│   ├── routes/
│   │   ├── admin.js                # CRM admin (X-Admin-Key) — users, disable, suppression avec effacement réel (A1), lifetime
│   │   ├── auth.js                 # register, login, verify-email, forgot/reset-password, profil
│   │   ├── recettes.js             # CRUD + PUT /:id/prix (sync cascade)
│   │   ├── ingredients.js          # CRUD
│   │   ├── cartes.js               # CRUD
│   │   ├── parametres.js           # GET/PUT (1 doc par user)
│   │   ├── ia.js                   # /structurer, /description-commerciale, /analyser-fiche, /analyser-facture, /analyser-ventes
│   │   ├── aliases.js              # GET/POST (upsert) — mapping noms ingrédients
│   │   ├── historique_prix.js      # GET/POST/DELETE — horodatage ISO 8601 complet
│   │   ├── sous_recettes.js        # CRUD sous-recettes (préparations de base réutilisables)
│   │   ├── ventes.js               # CRUD + GET /dates + GET /by-date — rapports Menu Engineering
│   │   ├── stripe.js               # /checkout, /portal, /webhook
│   │   ├── documents.js            # GET/POST/DELETE — archive factures fournisseurs
│   │   ├── agenda.js               # CRUD rappels/événements/notes
│   │   └── onboarding.js           # inject-example / skip-example (pack démarrage)
│   ├── lib/
│   │   ├── conversions.js          # copie de client/src/conversions.js (voir Sprint 9)
│   │   └── prixSousRecette.js      # calculerPrixUnitaireSousRecette, memeFamilleUnite (Sprint 9)
│   ├── emails/
│   │   ├── verification.js         # envoyerConfirmationEmail, envoyerResetEmail (Resend)
│   │   ├── relances.js             # envoyerRelance (essai), envoyerLifecycle (onboarding)
│   │   └── notifications.js        # notifierNouveauClient, notifierSuppressionCompte (interne)
│   ├── scripts/
│   │   ├── change-demo-password.js # utilitaire ponctuel reset mdp démo
│   │   ├── exporter-base.js        # export manuel de la base en EJSON, hors dépôt, lecture seule (BACKUP-1)
│   │   ├── purger-orphelins.js     # nettoyage des données orphelines (ORPHELINS-1) — simulation par défaut, --reel pour effacer
│   │   ├── restaurer-base.js       # vérification hors ligne d'un export et restauration vers cloveria_restoretest (BACKUP-1)
│   │   └── verifier-conversions.js # test de cohérence server/lib/conversions.js vs client/src/conversions.js (Sprint 9)
│   └── data/                       # JSON de seed (insérés si collection vide au démarrage)
│       ├── users.json, ingredients.json, recettes.json
│       ├── cartes.json, parametres.json, historique_prix.json
│       └── example_pack.json       # pack démarrage : ingrédients + fiches + sous-recettes + carte
└── client/
    ├── vercel.json
    └── src/
        ├── main.jsx                # ReactDOM + BrowserRouter + intercepteur fetch global (401)
        ├── App.jsx                 # Layout sidebar + routes protégées + gates (email, onboarding, trial)
        ├── api.js                  # Toutes les fonctions fetch centralisées
        ├── utils.js                # coutIng, coutPortionHT/TTC, prixVenteHT, foodCostHT, foodCostRecetteHT, prixSuggereTTC, parseDecimal, formatQuantite, normaliserTexte (minuscules, œ→oe, æ→ae, accents retirés, espaces réduits et rognés ; accepte null/undefined)
        ├── conversions.js          # Table unités → base (kg, L, pièce)
        ├── allergenes.js           # ALLERGENES_14, libelleAllergene, detecterAllergenes (ALLERG-1b, 2, 4b, 5)
        ├── pages/
        │   ├── Admin.jsx               # CRM admin (accès direct /admin, sans sidebar)
        │   ├── Dashboard.jsx           # KPIs globaux + food cost moyen + widget agenda + anecdote
        │   ├── Recettes.jsx            # Liste fiches techniques (+ duplication)
        │   ├── NouvelleRecette.jsx     # Création par IA (description libre)
        │   ├── FicheTechnique.jsx      # Détail + édition + calculs + export PDF
        │   ├── Ingredients.jsx         # CRUD + historique prix + comparaison fournisseurs + scan caméra mobile
        │   ├── Cartes.jsx              # Éditeur cartes (EditeurCarte) + vue consultant (VueCarte)
        │   ├── SousRecettes.jsx        # CRUD sous-recettes (préparations de base)
        │   ├── MenuEngineering.jsx     # Analyse ventes + matrice BCG (Stars/Plowhorses/Puzzles/Dogs)
        │   ├── Organisation.jsx        # Agenda, rappels, événements, notes
        │   ├── Documents.jsx           # Archive factures fournisseurs
        │   ├── Parametres.jsx          # Food cost cible, TVA, nom établissement
        │   ├── Abonnement.jsx          # Page paywall fin d'essai → Stripe Checkout (39 €/mois)
        │   ├── AbonnementConfirme.jsx  # Page succès post-paiement Stripe
        │   ├── Onboarding.jsx          # Onboarding inscription 6 écrans (déclencheur post-register)
        │   ├── Aide.jsx                # FAQ + liens vers sections + documents légaux
        │   ├── Login.jsx / Register.jsx
        │   ├── ForgotPassword.jsx      # Demande de réinitialisation mot de passe
        │   ├── ResetPassword.jsx       # Saisie nouveau mot de passe (depuis lien email)
        │   ├── VerifyEmail.jsx         # Confirmation email (depuis lien email)
        │   ├── CGU.jsx                 # Conditions Générales d'Utilisation (13 articles, public)
        │   ├── PolitiqueConfidentialite.jsx # Politique RGPD (11 sections, public)
        │   └── MentionsLegales.jsx     # Mentions légales (public)
        ├── hooks/
        │   └── useWindowWidth.js       # Hook responsive → isMobile (< 768px)
        ├── utils/
        │   ├── onboardingTour.js       # Product tour driver.js (7 étapes)
        │   └── tour.css
        ├── data/
        │   └── anecdotes.js            # Anecdotes culinaires pour widget dashboard
        └── components/
            ├── DecimalInput.jsx        # Champ décimal (virgule et point), DECIMAL-1
            ├── EtapesEditor.jsx        # Éditeur étapes avec DnD + insert gap
            ├── ImportFicheModal.jsx    # Import fiche depuis image/PDF (IA)
            └── IngredientAutocomplete.jsx
```

---

## Modèle de données MongoDB

### `users`
```json
{
  "id": "uuid",
  "email": "string",
  "password_hash": "string",
  "etablissement": "string",
  "prenom": "string",
  "plan": "free",
  "subscriptionStatus": "trial|active|lifetime",
  "trialStartDate": "ISO8601",
  "trialEndDate": "ISO8601",
  "emailVerified": true,
  "emailVerifiedAt": "ISO8601",
  "emailVerificationToken": "string",
  "emailVerificationExpiry": "ISO8601",
  "onboardingComplete": true,
  "examplePackChoice": "example|blank|null",
  "typeEtablissement": "string",
  "role": "string",
  "objectifs": ["string"],
  "nbPlats": "string",
  "foodCostCible": 30,
  "sourceDecouverte": "string",
  "gestionFiches": "string (ONBOARD-10 — une des quatre réponses à « Comment gérez-vous vos fiches techniques aujourd'hui ? »)",
  "gestionFichesAutre": "string (ONBOARD-10 — nom du logiciel si « Avec un autre logiciel », 100 caractères au plus)",
  "betaAccess": false,
  "disabled": false,
  "deleted": false,
  "deletedAt": "ISO8601|null",
  "lastLoginAt": "ISO8601",
  "lastSeenAt": "ISO8601",
  "emailsEnvoyes": ["j9", "j12", "j14"],
  "lifecycleEmailsSent": ["lifecycle_j4"],
  "stripeCustomerId": "string|null",
  "stripeSubscriptionId": "string|null",
  "stripeLastEventAt": "nombre (horodatage Unix du dernier événement Stripe appliqué, Sprint S2b)",
  "pastDueSince": "ISO8601|null (Sprint S2d — premier échec de paiement de l'épisode en cours)",
  "iaCallsCount": "nombre (Sprint S7 — compteur de points IA consommés dans la fenêtre courante)",
  "iaCallsWindow": "AAAA-MM (Sprint S7 — fenêtre mensuelle UTC du compteur iaCallsCount)",
  "cguAccepteesLe": "ISO8601 (CGU-2 — date d'acceptation des CGU à l'inscription, posée par le serveur ; absent des comptes créés avant CGU-2)",
  "cguVersion": "string (CGU-2 — 'octobre 2026', constante CGU_VERSION de server/routes/auth.js ; absent des comptes créés avant CGU-2)",
  "created_at": "ISO8601",
  "updated_at": "ISO8601"
}
```

> **Champ clé** : `subscriptionStatus` — valeurs possibles : `trial` (essai en cours), `active` (abonné Stripe), `lifetime` (accès à vie accordé manuellement via CRM admin).  
> **Champ clé** : `trialEndDate` (pas `trialEndsAt`) — c'est le champ réel en base, référence dans tous les middlewares et routes.

### `recettes`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "nom": "string",
  "categorie": "Amuse-bouche|Entrée|Plat viande|Plat poisson|Plat végétarien|Dessert|Autre",
  "portions": 4,
  "tempsPreparation": 20,
  "tempsCuisson": 15,
  "description": "string",
  "description_commerciale": "string",
  "allergenes": ["gluten", "lait"],
  "ingredients": [{ "nom", "quantite", "unite", "prixUnitaire", "tva", "sousRecetteId" }],
  "etapes": ["string"],
  "prixVentePratiqueTTC": 18.50,
  "photo": "data URL JPEG en base64 | null",
  "photoFormat": "paysage|carre|portrait",
  "_source": "example|undefined",
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601"
}
```

> `sousRecetteId` (string|null) (Sprint 8) : identifiant de la sous-recette quand la ligne est choisie depuis la liste « Prépa. » ; effacé (null) si la ligne est ensuite saisie à la main, associée à un ingrédient du catalogue ou si son prix est modifié à la main ; le serveur recalcule alors le prix depuis la sous-recette (Sprint 12). Les lignes antérieures au Sprint 8 n'ont pas ce champ.

> `photo` : photo du plat, data URL JPEG en base64 stockée dans le document de la fiche (réduite côté client depuis PHOTO-1b) ; `photoFormat` : cadrage choisi en édition (`paysage` par défaut). Les photos n'apparaissent que sur la fiche et dans son PDF (ni dans la liste des fiches, ni dans les cartes, ni dans le Dashboard, ni dans les exports de la carte). Voir « Fiches techniques ».

> `_source: 'example'` identifie les fiches injectées par le pack démarrage — exclues des compteurs CRM (`{ _source: { $ne: 'example' } }`).

### `cartes`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "nom": "string",
  "saison": "string",
  "sections": [
    { "titre": "Entrées", "plats": [{ "recetteId": "uuid", "nom": "string", "prixVente": 12.00 }] }
  ],
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601"
}
```

### `ingredients`
```json
{
  "id": "uuid",
  "user_id": "uuid|demo",
  "nom": "string",
  "prixUnitaire": 8.50,
  "unite": "kg",
  "fournisseur": "string",
  "updatedAt": "ISO8601"
}
```

> `prixUnitaire` n'a pas d'unité attachée en base. Le coût d'une ligne est toujours `convertirEnUniteBase(quantité, unité de la ligne) × prixUnitaire` — `baseUnit()` ne sert qu'à l'étiquette affichée (`EUR HT / kg`, etc.), jamais au calcul. La signification réelle du prix dépend donc entièrement de l'unité utilisée au moment où il a été saisi ou copié.

### `historique_prix`
```json
{
  "user_id": "uuid",
  "nom": "string",
  "prix": 8.50,
  "unite": "kg",
  "fournisseur": "string",
  "date": "ISO8601 complet (secondes incluses)"
}
```

### `parametres`
```json
{ "user_id": "uuid", "foodCostCible": 30, "tva": 10, "etablissement": "string" }
```
> `tva` (TVA de vente) est choisie à l'onboarding depuis ONBOARD-8 (`dff68d3`) : `PUT /api/auth/profil` n'accepte que 5.5, 10 ou 20 et l'enregistre seulement ici, jamais dans `users`. `foodCostCible` y est aussi copié par `PUT /api/auth/profil`.

### `aliases`
```json
{ "from": "crevettes roses", "to": "crevette", "user_id": "uuid (Sprint S5)" }
```

### `sous_recettes`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "ingredients": [{ "nom": "string", "prixUnitaire": "nombre" }],
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601"
}
```

> `server/routes/sous_recettes.js`. Les autres champs envoyés par le client (`req.body`) sont stockés tels quels (CRUD classique). `GET /` et `GET /:id` enrichissent `ingredients[].prixUnitaire` à la lecture depuis le catalogue (`ingredients`) de l'utilisateur, par correspondance de nom normalisé.

### `agenda`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "titre": "string",
  "date": "ISO8601",
  "type": "rappel|evenement|note",
  "note": "string"
}
```

### `ventes_imports`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "periode": "string|null",
  "lignes": [...],
  "dateDebut": "YYYY-MM-DD|null",
  "dateFin": "YYYY-MM-DD|null",
  "cartesIds": ["uuid"],
  "matchings": [...],
  "hasLineDates": false,
  "nomFichier": "string|null",
  "statut": "validé",
  "reportDate": "YYYY-MM-DD",
  "_reportDateSource": "dateDebut|dateFin|backfill",
  "sourceFileName": "string|null",
  "sourceFileMimeType": "string|null",
  "sourceDocumentId": "uuid|null",
  "extractedData": {}|null,
  "validatedData": [...],
  "status": "validated",
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601"
}
```

> `reportDate` est la date métier du rapport (YYYY-MM-DD). `_reportDateSource` trace l'origine : `'dateDebut'` | `'dateFin'` | `'backfill'` (dérivée de `createdAt`). `validatedData` = lignes confirmées par l'utilisateur (avec quadrants BCG). `extractedData` = sortie brute IA avant validation. `sourceDocumentId` = référence vers `documents_ventes` pour accéder au fichier source.

### `documents_ventes`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "nomFichier": "string",
  "fileBase64": "string",
  "fileMimeType": "string",
  "dateImport": "ISO8601",
  "statut": "validé",
  "lignesCount": 12
}
```

> Stocké automatiquement à chaque appel `POST /api/ia/analyser-ventes`. Accessible via `GET /api/documents/ventes/:id/file` → `{ base64, mimeType, nomFichier }`. Jamais exposé en liste sans le `fileBase64` (projection exclut le contenu binaire du listing).

### `documents_fiches`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "nomFichier": "string",
  "fileBase64": "string",
  "fileMimeType": "string",
  "dateImport": "ISO8601",
  "statut": "validé",
  "version": 1,
  "nomPlat": "string|null",
  "categoriePlat": "string|null",
  "recetteLiee": "uuid|null"
}
```

> Stocké automatiquement à chaque appel `POST /api/ia/analyser-fiche` — le fichier complet (image/PDF) est écrit en base à chaque analyse, indépendamment de toute sauvegarde de fiche ultérieure par l'utilisateur. Absente du reste de cette documentation jusqu'ici.

### `documents_factures`
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "nomFichier": "string",
  "fileBase64": "string",
  "fileMimeType": "string",
  "dateImport": "ISO8601",
  "statut": "validé",
  "fournisseur": "string|null",
  "dateFacture": "string|null",
  "moisFacture": "string|null",
  "anneeFacture": "string|null",
  "categorieAchat": "string|null",
  "ingredientsLies": ["string"]
}
```

> Stocké automatiquement à chaque appel `POST /api/ia/analyser-facture` (`server/routes/ia.js`). `ingredientsLies` est la liste des noms de produits extraits par l'IA (`result.produits[].nom`). Accessible via `GET /api/documents/factures` et `GET /api/documents/factures/:id/file` (`server/routes/documents.js`).

> **Les trois collections `documents_*`** (`documents_ventes`, `documents_fiches`, `documents_factures`) stockent le fichier original complet (image, PDF ou CSV) en base64 dans MongoDB (`fileBase64`). L'utilisateur peut les supprimer depuis l'écran Documents (`DELETE /api/documents/:type/:id`) ; ils sont effacés avec le compte (`effacerDonneesUtilisateur`).

---

## Routes API

Toutes les routes requièrent `Authorization: Bearer <token>`, sauf `/api/health`, `/api/admin/*` (header `X-Admin-Key`), `/api/stripe/webhook` (signature Stripe) et, sous `/api/auth`, `register`, `login`, `forgot-password`, `reset-password`, `verify-email` (publiques) ; `resend-verification`, `GET`/`PUT /profil` et `DELETE /account` exigent bien un Bearer.

| Méthode | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Inscription → exige `cguAcceptees === true` (sinon `400`, `code: 'cgu_non_acceptees'`, CGU-2) ; format d'e-mail vérifié (`400` « Adresse e-mail invalide », REGISTER-1) ; 10 tentatives / 15 min / IP (`429`) → JWT + envoi email confirmation |
| POST | `/api/auth/login` | Connexion → JWT + mise à jour `lastLoginAt` ; 10 échecs / 15 min / IP (`429`, REGISTER-1) |
| GET | `/api/auth/verify-email?token=` | Confirmation email (lien depuis email) |
| POST | `/api/auth/resend-verification` | Renvoie l'email de confirmation (throttle 60s) |
| POST | `/api/auth/forgot-password` | Envoie lien de réinitialisation (rate limit 3/15min) |
| POST | `/api/auth/reset-password` | Réinitialise le mot de passe depuis token |
| GET | `/api/auth/profil` | Lecture profil utilisateur |
| PUT | `/api/auth/profil` | Mise à jour profil (onboarding inclus) |
| DELETE | `/api/auth/account` | Suppression compte (mot de passe requis) : annule l'abonnement Stripe (S9) puis efface réellement le compte et ses données via `effacerDonneesUtilisateur` (S10) ; `503` sans rien supprimer si l'une des deux étapes échoue ; notification interne ensuite |
| GET | `/api/health` | Health check public |
| GET | `/api/admin/users` | Liste enrichie tous les users (CRM) |
| POST | `/api/admin/reset-user-password` | Reset mot de passe user par email |
| PATCH | `/api/admin/users/:id/disable` | Toggle activation/désactivation compte |
| PATCH | `/api/admin/users/:id/lifetime` | Accorde accès à vie (`subscriptionStatus: 'lifetime'`) |
| PATCH | `/api/admin/users/:id/remove-lifetime` | Révoque accès à vie → repasse en `trial` (trialEndDate = createdAt + 14j) |
| PATCH | `/api/admin/users/:id/restore` | Restaure un compte archivé (comptes archivés avant A1) |
| DELETE | `/api/admin/users/:id` | Annule l'abonnement Stripe puis efface réellement le compte et ses données (A1) + notification interne |
| DELETE | `/api/admin/test-accounts/:id` | Efface un compte test (`sebastienmifsud+test<chiffres>@gmail.com`, A2) ; refuse un compte payant (`403`, A1) |
| DELETE | `/api/admin/test-accounts` | Efface tous les comptes test ; comptes payants ignorés (`skipped`), échecs comptés (`failed`) (A1) |
| GET | `/api/recettes` | Liste + enrichissement prixUnitaire |
| GET | `/api/recettes/:id` | Détail + enrichissement |
| POST | `/api/recettes` | Création |
| PUT | `/api/recettes/:id` | Mise à jour complète |
| **PUT** | **`/api/recettes/:id/prix`** | **Met à jour `prixVentePratiqueTTC` ET synchronise dans TOUTES les cartes** |
| DELETE | `/api/recettes/:id` | Suppression |
| GET/POST/PUT/DELETE | `/api/ingredients/:id?` | CRUD ingrédients |
| GET/POST/PUT/DELETE | `/api/cartes/:id?` | CRUD cartes |
| GET/PUT | `/api/parametres` | Paramètres utilisateur |
| POST | `/api/ia/structurer` | Description libre → fiche complète (JSON) |
| POST | `/api/ia/description-commerciale` | Génère `description_commerciale` pour fiche existante |
| POST | `/api/ia/analyser-fiche` | Image/PDF fiche → JSON structuré (multipart) |
| POST | `/api/ia/analyser-facture` | Scan de facture fournisseur (image/PDF) → données structurées (multipart) |
| POST | `/api/ia/analyser-ventes` | Fichier ventes → données menu engineering (multipart) |
| GET/POST/DELETE | `/api/historique-prix` | Historique prix ingrédients |
| GET/POST | `/api/aliases` | Mapping noms ingrédients (upsert) |
| GET/POST/PUT/DELETE | `/api/sous-recettes/:id?` | CRUD sous-recettes |
| GET/POST/PUT/DELETE | `/api/ventes` | Rapports de ventes Menu Engineering |
| GET | `/api/ventes/dates?month=` | Dates distinctes avec imports pour un mois (YYYY-MM) |
| GET | `/api/ventes/by-date?date=` | Rapports d'une date donnée (YYYY-MM-DD) |
| GET | `/api/documents/:type` | Liste des documents archivés (`type` = `factures`\|`fiches`\|`ventes`) |
| GET | `/api/documents/:type/:id/file` | Fichier brut base64 d'un document (`{ base64, mimeType, nomFichier }`) |
| DELETE | `/api/documents/:type/:id` | Supprime un document archivé |
| GET/POST/PUT/DELETE | `/api/agenda/:id?` | CRUD rappels/événements/notes |
| POST | `/api/onboarding/inject-example` | Injecte le pack démarrage exemple |
| POST | `/api/onboarding/skip-example` | Passe le pack exemple |
| POST | `/api/stripe/create-checkout-session` | Crée session Stripe Checkout |
| POST | `/api/stripe/create-portal-session` | Crée une session du portail client Stripe (gestion abonnement, Sprint S2c) |
| POST | `/api/stripe/webhook` | Webhook Stripe (activation/désactivation) |

> `DELETE /api/auth/delete-test-account` a existé puis a été supprimée (Sprint S1, `e3eb40e`) — elle n'apparaît plus ci-dessus. Depuis le Sprint S2c (`2e85441`), le portail client Stripe existe (`create-portal-session` ci-dessus) — la page `Abonnement.jsx` et la section « Mon abonnement » de `Parametres.jsx` y renvoient.
>
> Depuis le Sprint S7, les routes `/api/ia/*` répondent `429 { code: 'quota_ia_atteint' }` au-delà du quota mensuel, et `503`/`500` avec `code: 'ia_indisponible'`/`'ia_erreur'` en cas d'erreur Anthropic (Sprint S8) — jamais le message brut d'Anthropic.
>
> `server/routes/documents.js` n'a pas de route `POST` : les documents (`documents_factures`, `documents_fiches`, `documents_ventes`) sont créés directement par les routes `/api/ia/analyser-*` (`server/routes/ia.js`), jamais via `/api/documents/*`.

---

## Fonctionnalités implémentées

### Authentification
- Inscription / connexion email + mot de passe (bcrypt round 10, JWT 7j)
- **Confirmation email obligatoire** : lien envoyé à l'inscription via Resend, valable 24h. L'app bloque sur `/verify-email` tant que l'email n'est pas confirmé.
- **Mot de passe oublié** : lien de réinitialisation envoyé par email (token SHA-256, valable 1h, rate limit 3 demandes/15min par IP) — limiteur existant de `auth.js`, devenu réellement par visiteur grâce à `trust proxy` (PROXY-2)
- **Format d'e-mail et limite de tentatives** (REGISTER-1, `ac8a38d`) : `POST /register` vérifie le format de l'e-mail (`400` « Adresse e-mail invalide » si ce n'est pas une chaîne, plus de 254 caractères ou regex simple non respectée ; `/login` n'est pas concerné). Limiteur en mémoire `server/middleware/rateLimit.js` : 10 échecs / 15 min / IP sur `/login`, 10 tentatives / 15 min / IP sur `/register`, compteurs séparés, réservation de la tentative à l'entrée et remboursement des succès, réponse `429` « Trop de tentatives, réessayez dans quelques minutes » + en-tête `Retry-After`. Limites connues : fenêtre fixe ; compteurs remis à zéro à chaque redéploiement de Render ; une requête sans réponse n'est pas rendue (elle reste comptée) ; plus de 10 connexions simultanées réussies depuis une même IP peuvent recevoir `429`.
- **Soft delete / archivage** : un compte archivé porte `deleted: true + disabled: true` sur le document user et ne peut plus se connecter ; restauration possible depuis le CRM admin. Depuis A1 (`6d90a05`), la suppression depuis le CRM n'archive plus : elle efface réellement (voir « CRM Admin ») ; seuls les comptes archivés avant A1 restaient dans cet état, et les 3 qui restaient (anciens tests de Seb) ont été supprimés le 2026-10-15 (ADMIN-4) : plus aucun compte archivé en base.
- **Acceptation des CGU à l'inscription** (CGU-2, `265e70d`) : `POST /register` exige `cguAcceptees === true` (comparaison stricte), sinon `400 { code: 'cgu_non_acceptees' }`, contrôle fait avant toute lecture en base ; le serveur enregistre `cguAccepteesLe` et `cguVersion` (`'octobre 2026'`, constante `CGU_VERSION` de `server/routes/auth.js`, à tenir synchronisée avec l'en-tête de `CGU.jsx`), jamais lus dans la requête. Les comptes créés avant CGU-2 n'ont pas ces champs. Libellé de la case (CGU-3, `8647a77`) : « J'accepte les CGU et la Politique de confidentialité » (Mentions légales retirées du libellé, lien conservé en bas de la carte).
- **Accès à vie** : `subscriptionStatus: 'lifetime'` — accordé manuellement depuis le CRM admin. Ces utilisateurs ne sont jamais bloqués par `checkAccess`, ne voient jamais la page `/abonnement`.
- Token en `localStorage`, headers `Authorization: Bearer` sur tous les appels
- Intercepteur `fetch` global dans `main.jsx` : 401 → déconnexion automatique + redirect `/login`
- `lastLoginAt` mis à jour à chaque connexion réussie (non-bloquant)
- `lastSeenAt` mis à jour via middleware auth sur chaque requête (throttle 5 min, 1 seule op MongoDB)
- Isolation stricte par `user_id` — le compte `demo` n'est plus un repli de lecture pour les autres utilisateurs (Sprint S4, commit `61fc55e`)

### CRM Admin

Page `/admin` — accès direct sans sidebar, protégée par header `X-Admin-Key` (variable `ADMIN_SECRET`).

**Tableau CRM :**
- Colonnes : Email, Établissement, Inscription, Email vérifié, Onboarding, Fiches/Cartes*, Abonnement, Statut commercial, Essai, Dernière connexion, 1ère fiche, Dernière activité
- Toutes les colonnes sont triables (clic, toggle asc/desc, nulls last)
- Filtres : statut compte (non archivés/archivés/tous), statut commercial, email vérifié, abonnement, recherche texte
- Emoji 🎁 devant l'email des utilisateurs avec accès à vie
- Compteurs de fiches/ingrédients/cartes excluent le contenu du pack exemple (`_source: 'example'`)

**Statut commercial** calculé côté serveur :
- `client engagé` → `subscriptionStatus === 'active'` ou `'lifetime'`
- `activé` → email vérifié + au moins 1 fiche réelle, ou compte démo
- `à relancer` → email vérifié + 0 fiches
- `lead` → email non vérifié

**Fiche client (drawer latéral) :**
- Ouvre au clic sur une ligne, panneau 400px fixe à droite
- Sections : Compte (email, prénom, inscription, email vérifié, onboarding, statut, abonnement), Profil onboarding (depuis ONBOARD-10 `4c49b6e` : 11 lignes, prénom, établissement, type établissement, rôle, food cost cible, TVA de vente, objectifs, nb plats, source découverte, gestion des fiches avec la précision « Lequel ? », pack exemple affiché « Avec l'exemple » ou « Sans exemple » ; « Non renseigné » pour une valeur absente, dans ce bloc seulement ; `foodCostCible` et `tva` lus dans `parametres` par une seule requête pour tous les comptes dans `GET /api/admin/users`), Activité (fiches, ingrédients, cartes, 1ère fiche, dernière connexion, dernière activité)
- Bouton **🎁 Offrir accès à vie** (jaune) → appelle `PATCH /admin/users/:id/lifetime` avec confirmation
- Bouton **🎁 Révoquer accès à vie** (rouge) si déjà lifetime → appelle `PATCH /admin/users/:id/remove-lifetime`

**Actions par ligne :**
- Désactiver / Réactiver compte (`PATCH /disable`)
- Supprimer le compte (`DELETE /users/:id`) avec confirmation email saisi : annule l'abonnement Stripe puis efface réellement les données (`effacerDonneesUtilisateur`, plus d'archivage — A1, `6d90a05`) ; si l'annulation Stripe ou l'effacement échoue, rien n'est supprimé et un message d'erreur est renvoyé (`503`)
- Restaurer compte archivé (`PATCH /restore`) — ne concerne plus que les comptes archivés avant A1 ; aucun aujourd'hui (les 3 derniers ont été supprimés le 2026-10-15)
- Sur une ligne de compte archivé, le bouton de suppression (🗑, `DELETE /users/:id`, même confirmation par saisie de l'e-mail) est aussi affiché, à côté de « Restaurer » (ADMIN-4, `97049ee`) ; infobulle « Supprimer définitivement ce compte » sur les deux types de lignes
- Supprimer définitivement (comptes test uniquement) : un compte test = uniquement `sebastienmifsud+test<chiffres>@gmail.com` (correspondance exacte `/^sebastienmifsud\+test\d*@gmail\.com$/` ; une adresse en `@outlook.com` n'est pas un compte test ; anciens motifs « test », « beuce », « chez » supprimés — A2, `62199a5`) ; un compte payant est refusé
- Suppression en masse des comptes test : les comptes payants (statut `active`/`lifetime`/`past_due` ou `stripeCustomerId` présent) ne sont jamais supprimés (A1)
- Écran aligné sur le serveur (A3, `882fc5e`) : même règle de compte test, message « Compte supprimé, données effacées », ligne retirée immédiatement, comptes ignorés et échecs affichés après une suppression groupée
- Test réel en production le 2026-10-15 : inscription puis suppression d'un compte test, OK

### Emails (Resend)

Tous les emails sont envoyés via **Resend** (`from: CloverIA <contact@cloveria.fr>`). Nodemailer n'est plus utilisé.

Resend ne lève pas d'exception en cas d'erreur : il renvoie `{ data, error }`. Depuis RESEND-1 (`9c167ea`), les envois vérifient `resultat.error`, journalisent seulement le nom de l'erreur et lèvent un code (`notification_envoi_echoue`, `relance_envoi_echoue`, `lifecycle_envoi_echoue`, `pastdue_envoi_echoue`, `reset_envoi_echoue`, `confirmation_envoi_echoue` ; `prevenance_envoi_echoue` depuis S12b). Les crons journalisent l'échec sans e-mail, et une relance ou un e-mail de cycle de vie en échec n'est pas marqué comme envoyé.

**Emails transactionnels :**
| Email | Déclencheur |
|---|---|
| Confirmation inscription | À l'inscription (`/auth/register`) |
| Réinitialisation mot de passe | Sur demande (`/auth/forgot-password`) |
| Notification interne nouveau client | Quand un user vérifie son email |
| Notification interne suppression | Quand un compte est supprimé (admin ou user) |

**Relances essai (cron quotidien 9h00) :**
| Clé | Timing | Condition |
|---|---|---|
| `j9` | J+9 depuis début essai | subscriptionStatus ≠ active |
| `j12` | J+12 | idem |
| `j14` | J+14 (fin d'essai) | idem |
| `post2` | J+2 après expiration | idem |
| `post7` | J+7 après expiration | idem |
| `post15` | J+15 après expiration | idem |
| `post40` | J+40 après expiration | idem |

Anti-doublon : chaque clé envoyée est pushée dans `user.emailsEnvoyes`.

Texte de `post2` corrigé (E1, `a091c2a`) : « Vous pouvez reprendre exactement là où vous en étiez, dès que vous vous abonnez » (au lieu de « à tout moment »).

**Emails lifecycle (cron quotidien 9h00) :**
| Clé | Timing | Condition |
|---|---|---|
| `lifecycle_j4` | J+4 depuis inscription | onboardingComplete=true ET 0 fiche réelle |
| `lifecycle_j8` | J+8 depuis inscription | 0 fiche réelle |
| `lifecycle_onboarding_j4` | J+4 depuis vérification email | onboardingComplete=false |

Anti-doublon : chaque clé envoyée est pushée dans `user.lifecycleEmailsSent`.

### Fiches techniques
- **Création IA** : description libre en langage naturel → fiche complète (ingrédients avec quantités, étapes, temps de préparation/cuisson calculés analytiquement, catégorie, allergènes, description commerciale)
- **Calcul food cost temps réel** : coût HT et TTC par portion, taux de coût matière (%), coefficient multiplicateur, marge brute par couvert
- **Prix de vente suggéré** depuis food cost cible des paramètres
- **Échelle dynamique** : ajuster le nombre de couverts recalcule quantités et coûts
- **Export PDF** : PDF généré par html2pdf (`downloadPDF`) et ouvert dans un nouvel onglet (lien blob) (donut SVG coûts, tableau ingrédients, analyse financière, allergènes, étapes)
- Ajout / retrait d'une fiche dans une carte directement depuis la fiche
- **Prix de vente pratiqué et « Associer »** (FICHE-ANNULER-1, `285a515`) : le PV pratiqué n'appelle plus que `api.recettes.updatePrix` (fiche + cartes) ; il est enregistré immédiatement, en lecture comme en édition, et n'est pas rétabli par « Annuler ». En édition, « Associer » ne modifie que la ligne dans le formulaire (l'alias est enregistré tout de suite) et le toast « Sauvegardé » n'apparaît pas ; hors édition, comportement inchangé (fiche enregistrée, toast).
- **Description commerciale** : bouton "Générer" → IA, ou saisie manuelle. Affichée dans VueCarte et dans l'export Argumentation.
- **Photo du plat** (validé en production le 2026-10-30 : PDF, affichage à l'écran et sur téléphone testés par Seb, confirmés le 2026-10-30) :
  - Diagnostic PHOTO-1a : les photos ne s'enregistraient pas, car `app.use(express.json())` n'avait pas de limite (100 Ko par défaut) ; le serveur répondait `413 { error: 'Requête invalide.' }` ; hors édition l'erreur était ignorée (`.catch(() => {})`), en édition `sauvegarder()` n'avait pas de `.catch`.
  - PHOTO-1b (`8ed029c`) : `reduirePhoto` (`FicheTechnique.jsx`) réduit la photo avant l'envoi : côté le plus long à 1000 px maximum (jamais agrandi), JPEG qualité 0,8, fond blanc ; l'orientation EXIF est appliquée par le navigateur au décodage (non testé sur les anciens navigateurs). Contrôles d'entrée inchangés (10 Mo, JPEG/PNG/WebP). Les deux modes (hors édition, enregistrement immédiat ; en édition, avec « Sauvegarder ») envoient la photo réduite. `server/index.js` : `express.json({ limit: '1mb' })` monté uniquement sur `/api/recettes`, avant le parseur global (qui reste à 100 Ko) ; un corps déjà analysé n'est pas relu ; au-delà de 1 Mo, le 413 existant. Les autres enregistrements d'une fiche avec sa photo (Cartes, prix suggéré d'Ingrédients, duplication) passent par `/api/recettes`. Messages (toast de 4 s) : « Enregistrement impossible. Vos modifications sont toujours à l'écran : réessayez. » (`sauvegarder()`, le mode édition reste ouvert) ; « Photo non enregistrée. Réessayez avec une autre photo. » (photo ajoutée hors édition, ancienne photo rétablie).
  - PHOTO-2b (`5a13a2b`) : le PDF est produit par html2pdf.js 0.14.0 et html2canvas 1.4.1, qui ignore `object-fit` (la photo était étirée) ; la photo du PDF est maintenant une image de fond du cadre (`background-size: cover`, centrée) ; le style utilise `&quot;` autour de l'URL, car l'attribut `style` est déjà entre guillemets doubles.
  - PHOTO-3 (`437eb6d`) : cadre paysage au ratio 3:2, centré, marge du bas conservée. Dimensions actuelles : à l'écran, paysage 600 px de large au maximum en 3:2 (`aspect-ratio`), carré 400×400, portrait 300×400 ; dans le PDF, paysage 450×300, carré 300×300, portrait 200×300.
  - PHOTO-AUDIT-1 (2026-11-04, lecture seule, sans commit) : quatre défauts examinés, toast vert pour les échecs, HEIC refusé, cadres carré et portrait à largeur fixe, marge du bas perdue (voir (eeeee) à (hhhhh)).
  - PHOTO-CADRE-1 (`d05c4af`, 2026-11-04) : à l'écran (lecture et édition), carré `width: '100%'`, `maxWidth: '400px'`, `aspectRatio: '1 / 1'` et portrait `width: '100%'`, `maxWidth: '300px'`, `aspectRatio: '3 / 4'`, centrés par `marginLeft`/`marginRight: 'auto'` : sur ordinateur, toujours 400×400 et 300×400 ; sur un écran plus étroit, le cadre se réduit. Marge du bas rétablie en lecture et dans le PDF (`margin-left:auto;margin-right:auto` au lieu de `margin:0 auto`). Dimensions du PDF inchangées ; les dimensions écran de PHOTO-3 ci-dessus sont désormais des maximums. **Non vérifié en production** (décision de Seb de ne pas le tester).
  - PHOTO-TOAST-1 (`08ed478`, 2026-11-04) : nouvel état `saveToastErreur` ; le toast de la fiche est rouge (`T.red`, `#DC2626`) pour « Enregistrement impossible… », « Photo non enregistrée… » et « Détection indisponible… », vert pour les autres messages. Textes et durées inchangés. **Non vérifié en production** (décision de Seb de ne pas le tester).
- **FICHE-TEXTE-3** (`d734e77`, 2026-11-03, validé en production par Seb) : libellé « Temps prép. » dans les statistiques de la fiche (au lieu de « Temps prep ») ; le champ `tempsPreparation` ne change pas.
- **Sprints du 2026-11-04** (validés en production par Seb) :
  - BOUTONS-AUDIT-1 (lecture seule, sans commit) : audit des boutons principaux. Bouton principal seulement en haut d'une page longue : fiche technique en modification (traité par BARRE-FICHE-1), création de fiche (traité par BARRE-FICHE-3) et édition d'une carte (voir (dddd)) ; Organisation passe par une fenêtre ; Documents et Paramètres sans problème.
  - BARRE-FICHE-1 (`cf15969`) : en modification, barre d'actions collée en bas de la fenêtre (`position: sticky`, `bottom: 0`, z-index 50) avec « Annuler » et « Sauvegarder » ; l'en-tête ne garde que « ↓ PDF » pendant la modification. « Annuler » demande une confirmation (« Abandonner vos modifications ? Elles ne seront pas enregistrées. ») si la fiche a été modifiée (`ficheModifiee`) ; sinon il sort directement. Le toast remonte à 5 rem du bas quand la barre est affichée.
  - BARRE-FICHE-2 (`6d154d4`) : « Annuler » de la barre en beige (`#F3EFE8`, bordure `#D1C4B0`) ; toast vert « Sauvegardé » (2 s) après un enregistrement réussi de la fiche, sauf si des ingrédients ont été créés (leur toast s'affiche alors).
  - BARRE-FICHE-3 (`b58e061`, `NouvelleRecette.jsx`) : la barre collée en bas, avec « Créer la fiche », remplace le bouton du haut de la création de fiche. Tests 1 à 4 validés par Seb en production ; téléphone non vérifié (décision de Seb : le responsive sera repris plus tard).
- **Décisions de Seb (consignées le 2026-11-05)** : confirmation sur « Annuler » quand la fiche est modifiée (appliquée par BARRE-FICHE-1) ; photos HEIC : non (voir (fffff)).

### Allergènes
- 14 allergènes réglementaires (Règlement UE n°1169/2011). **Liste unique** `ALLERGENES_14` (code, clé, libellé) dans `client/src/allergenes.js`, utilisée partout : fiche, création, liste des fiches (filtre), exports de la carte et PDF de fiche (ALLERG-1b, `a105740`).
- **Détection indicative** `detecterAllergenes({ ingredients, etapes, sousRecettes })` dans `allergenes.js` (ALLERG-2 `849b224`, ALLERG-2b `35e25fe`, ALLERG-4b `8710c34`, ALLERG-5 `56a8747`) : mots-clés sans accents, mot entier, pluriel en s/x accepté, tiret et espace interchangeables ; exclusions : noix de coco/muscade/veau, lait de coco, noix de beurre, beurre de cacahuète/d'arachide, beurre d'amande/de noisette/de (noix de) cajou (ALLERG-LAIT-1), laits, pâtes et beurres végétaux (ALLERG-FAUXPOS-1), crème de marrons/cassis, pâté (sauf « pâté en croûte »). Texte analysé = noms des ingrédients + étapes + noms des ingrédients des sous-recettes utilisées (un seul niveau, sous-recette retrouvée par `sousRecetteId` puis par nom normalisé). Renvoie `null` si le navigateur ne sait pas compiler les expressions : les appelants ne changent alors rien et affichent un message (« Détection indisponible sur ce navigateur. »).
- **ALLERG-LAIT-1** (`67bed20`, `allergenes.js`, validé en production le 2026-11-03) : deux exclusions sur le modèle du beurre de cacahuète/d'arachide. « beurre d'amande(s) » (apostrophe droite ou typographique) et « beurre de noisette(s) », « beurre de cajou(s) », « beurre de noix de cajou » (tiret ou espace) sont remplacés par le seul nom du fruit à coque avant l'analyse : plus de Lait, toujours Fruits à coque. « Beurre noisette » (sans « de ») donne toujours Lait, et aussi Fruits à coque. Fiches existantes non recalculées : un Lait déjà enregistré ne disparaît qu'avec « Recalculer depuis la fiche » (l'enregistrement d'une fiche existante n'enlève jamais un allergène).
- **ALLERG-FAUXPOS-1** (`e12194f`, 2026-11-04, testé avec node sur 61 cas et validé en production par Seb) : trois exclusions placées en tête de la liste (avant « noix de coco », qui laisserait sinon « lait de » ou « beurre de » seul), chacune sur une liste fermée de mots ; le mot parasite est retiré, le mot utile est gardé. Laits : « lait d'/de » + (noix de) cajou, amande, noisette, noix (de coco), pistache, soja, coco, avoine, riz (« lait d'amande » → Fruits à coque, « lait de soja » → Soja, « lait d'avoine » → Gluten, « lait de riz » → aucun). Pâtes : « pâte d'/de » + (noix de) cajou, noisette, amande, pistache, sésame, cacahuète, arachide, noix (plus de Gluten). Beurres : « beurre d'/de » + pistache, macadamia, (noix de) pécan, noix (de coco), sésame, cacahuète, arachide, karité, cacao, coco (plus de Lait ; karité, cacao, coco → aucun allergène). « Beurre », « beurre doux », « beurre clarifié », « lait entier », « lait de vache », « pâte brisée » inchangés. Fiches existantes non recalculées : seul « Recalculer depuis la fiche » remplace la sélection.
- **Décisions de Seb (consignées le 2026-11-04)** : dans les exports, une ligne vide est conservée quand rien n'est coché (le chef coche au stylo) et le PDF sans section Allergènes est accepté (voir (xxxx)) ; règle de prudence de la détection : un allergène manquant est plus grave qu'un allergène en trop, donc les exclusions sont des listes de mots fermées, jamais des motifs génériques.
- **Règles** : à la création d'une fiche, les allergènes détectés s'ajoutent (union) à ceux cochés ; au « Sauvegarder » d'une fiche existante, seuls les allergènes nouvellement détectés du fait des modifications s'ajoutent (comparaison version enregistrée / formulaire), un allergène décoché à la main n'est jamais recoché, et retirer un ingrédient ne décoche rien (décision de Seb du 2026-10-29) ; le bouton « Recalculer depuis la fiche » remplace la sélection par la détection, sans confirmation. Plus aucune détection en continu pendant la frappe des étapes.
- **Mentions** : « Détection indicative, à vérifier. » à côté du bouton (fiche et création). ALLERG-3b (`7edd51a`) : phrase « Information indicative établie à partir des fiches techniques de l'établissement, à vérifier avant service. Une case vide ne garantit pas l'absence d'allergène. » sous la légende de l'export serveurs ; « Indicatif, à vérifier » sous le titre Allergènes du PDF de fiche ; phrase sur les allergènes dans l'article 9 des CGU ; texte de l'Aide corrigé (bouton « Allergènes »).
- Les exports de la carte lisent les allergènes des fiches au moment de l'export.
- **Badges cliquables** en bas de la fiche : hors édition, enregistrement immédiat de la seule liste d'allergènes (`api.recettes.update(id, { allergenes })`, liste rétablie en cas d'échec) ; en édition, modification du formulaire seulement, enregistrée avec « Sauvegarder » (FICHE-ANNULER-1, `285a515`).
- Actif = badge ambre `#FEF9EC / #92400e` | Inactif = badge gris

### Ingrédients
- CRUD avec prix unitaire par unité de base (€/kg, €/L, €/pièce)
- **Historique des prix** : graphique sparkline recharts, horodatage ISO 8601 complet
- **Comparaison fournisseurs** par ingrédient
- **Enrichissement automatique** : `prixUnitaire` des ingrédients de recette est résolu depuis le catalog (matching normalisé accents)
- **Système d'aliases** : association mémorisée entre noms différents d'un même ingrédient
- **Scan de facture fournisseur par IA** : `POST /api/ia/analyser-facture`
  - FACTURE-1 (`c1a1af6`, `client/src/pages/Ingredients.jsx`, composant `ImportFacture`) : unité affichée telle que lue par l'IA (ajoutée au menu si absente de `UNITES_IA`, la liste n'est pas modifiée) ; fournisseur issu d'une lecture IA vidé à « Annuler », au ✕ du fichier et au choix d'un nouveau fichier (un nom saisi à la main est conservé) ; plus de présélection d'ingrédient en « Associer » sans correspondance, « Valider » désactivé avec un message tant qu'une ligne cochée en « Associer » n'a pas d'ingrédient. Vérifié à la main en ligne le 2026-10-24.
- **Édition d'une ligne** : plus de sauvegarde automatique, seul « Sauver » écrit (ING-EDIT-1, `188452d`) ; pendant l'édition, le reste de l'écran est `inert` et estompé, seuls « Annuler » et « Sauver » de la ligne restent actifs (ING-EDIT-2, `f6088d6`). Le bouton « ↩ Annuler » de l'en-tête ne restaure que l'écran : voir (www).
- **Recherche insensible aux accents et à la casse** (SEARCH-1b, `c904e50`) : requête et champ cherché passent par `normaliserTexte` (`client/src/utils.js`) puis `includes`. Écrans : Ingrédients (recherche sur le nom **et** le fournisseur, et suggestions du formulaire d'ajout), liste des fiches (`Recettes.jsx`, nom et catégorie), Cartes (liste des cartes et recherche de fiches dans l'éditeur), `IngredientAutocomplete` (suggestions du catalogue et des sous-recettes, mêmes limites 4 et 3). D'autres copies de normalisation subsistent pour le rapprochement de noms (`norm` d'`Ingredients.jsx`, `ImportFicheModal`, `MenuEngineering`, `allergenes.js`, variantes serveur) : voir bug n°21.
- **Filtre fournisseur** (SEARCH-2, `569990d`) : liste déroulante « Tous les fournisseurs », après « Toutes les catégories » ; fournisseurs regroupés sans accents ni casse (clé `normaliserTexte`, libellé = première graphie rencontrée), triés en français ; bordure verte quand un fournisseur est choisi ; repasse à « Tous les fournisseurs » si le fournisseur choisi n'existe plus ; liste affichée seulement s'il existe au moins un fournisseur ; inerte pendant l'édition d'une ligne, comme les autres filtres. Placeholder de la recherche : « Rechercher un ingrédient... ».
- **Liste longue** (ING-LISTE-A, `b93d2e6`) : 30 lignes affichées (constante `PAS_LISTE`), bouton « Afficher plus » dont le texte et la position ont été remplacés par ING-VISU-2 (voir « Refonte visuelle du tableau » ci-dessous), +30 par clic. Recherche, filtres et tri s'appliquent à toute la liste avant la coupure ; remise à 30 à chaque changement de recherche, de filtre ou de tri ; une ligne ne disparaît jamais à cause de la limite (édition, enregistrement, ajout et mise à jour du doublon : `garderVisible`, limite = max(limite, position + 1)). Pas de « Afficher moins » ni de pagination : décision de Seb de laisser ainsi.
- **Tri** (ING-TRI-1, `0502004`) : les champs texte (nom, catégorie, unité, fournisseur) sont comparés via `normaliserTexte` (accents et casse ignorés, « Œufs » = « Oeufs ») ; le prix reste trié numériquement.
- **Refonte visuelle du tableau (maquette B1)** :
  - ING-VISU-1 (`e89a0a6`) : styles du tableau. En-tête `#1C2B1E`, texte `#F3EEDC` ; lignes de 56 px zébrées (`#FFFFFF` / `#FBFAF6`) ; survol `#F3EFE3` via la classe `.ing-ligne` et la variable CSS `--fond` dans une balise `<style>` locale ; lignes à prix 0 ou vide en ambre (`#FFF6E5`, prix `#B45309`) ; flèche de tri dorée `#C9A84C`. Catégorie = point coloré de 9 px + texte (`PointCategorie`, couleur par `couleurCategorie`, qui utilise `normaliserTexte`). `Badge` et `BADGE_COLORS` supprimés.
  - ING-VISU-2 (`b651f1e`) : « Afficher plus » devient un pied de carte **dans** la carte, hors table et hors zone qui défile : bouton vert `#2D6A4F` « Afficher N ingrédients de plus » (N = min(`PAS_LISTE`, restants), « 1 ingrédient » au singulier), dessous « X affichés · Y restants » (`affiches.length`) ; classe `.ing-plus` pour le survol ; désactivé en édition (opacité 0,7).
  - ING-VISU-3 (`0fb1294`) : colonne « Évolution prix » en 2e position, juste après Nom : bouton vert clair avec icône SVG (classe `.ing-prix`) qui ouvre l'historique (`setHistItem`, fenêtre « Historique — {nom} ») ; infobulle « Historique des prix » conservée. 9 colonnes (`colSpan` 9), `minWidth` du tableau 960 px ; la dernière colonne ne contient plus que le ✕ ; les en-têtes de la colonne Évolution prix et de la dernière colonne sont vides.
  - ING-VISU-4 (`929d503`) : en édition et en ajout, le champ Nom occupe 2 colonnes (`colSpan` 2). En-tête « Rend. (%) » avec un « ? » rond et une infobulle native (`title`) qui explique le rendement matière (non affichée au toucher). `App.jsx` : `minWidth: 0` dans `mainStyle` (un contenu large ne gonfle plus toute la page ; le cadre du tableau défile seul).
  - ING-VISU-5 (`b6314b8`) : tableau plus compact : marges de cellule 0.7rem ; champs à largeur réelle (Prix 80, Fournisseur 90, TVA 64, Rendement 64 px, `boxSizing: 'border-box'`) ; listes Catégorie et Unité avec `minWidth` 136 / 84 px ; boutons Annuler / Sauver / Ajouter compacts ; bouton Évolution prix plus serré.
  - ING-CAT-1 (`4463503`) : catégorie « boisson » (avant « autre ») ; option « non classé » (valeur `''`) en tête des menus d'édition et d'ajout (l'ajout reste par défaut sur « épicerie ») ; filtre « Non classé » (valeur `'__aucune__'` : catégorie absente, `null`, vide ou faite d'espaces) ; `startEdit` met `categorie ?? ''` ; en édition, une valeur hors liste (ex. « herbe ») est ajoutée comme option pour être affichée telle quelle. Serveur inchangé (aucune validation des catégories d'ingrédients). Une catégorie absente, ouverte puis sauvée, est enregistrée avec `''` (sans effet visible).
  - ING-CAT-2 (`8bcea64`) : point « boisson » en `#8E1B3A` (bordeaux), pour le distinguer de « poisson ».
  - Palette des points : viande `#C0392B`, poisson `#2B7BB9`, légume `#3E9B4F`, produit laitier `#E3B505`, condiment `#E67E22`, épicerie `#8B5E3C`, épice `#7D3C98`, épicerie fine `#D6428A`, fruit `#1BA39C`, boisson `#8E1B3A`, autre `#64748B` ; vide ou hors liste `#B9B4A8`.
- **Sprints du 2026-11-02 au 2026-11-03** :
  - ING-STICKY-2 (`b641927`, `Ingredients.jsx`) : en-tête du tableau en `position: sticky` (`top: 0`, `zIndex: 1`) ; en édition, en-tête opaque avec texte `#8F978E` au lieu d'une opacité 0,8 (le « ? » du rendement suit en `currentColor`). Le cadre à hauteur limitée ajouté par ce sprint (`maxHeight: calc(100vh - 160px)`, deuxième barre de défilement) a été retiré par ING-STICKY-3.
  - ING-STICKY-3 (`97b878f`) : une seule barre de défilement (celle de la page). Classes `ing-carte`, `ing-cadre`, `ing-collant` ; au-dessus de `LARGEUR_COLLANT_PX` (media query `min-width`), la carte passe en `overflow: clip` et le cadre en `overflow: visible` : l'en-tête se colle au haut de la fenêtre. En dessous, comportement d'avant (cadre à défilement horizontal, en-tête non collé). Navigateur sans `overflow: clip` : en-tête non collé, sans casse (non vérifié dans un navigateur).
  - ING-STICKY-4 (`8b68f06`) : `LARGEUR_COLLANT_PX` passe de 1600 à 1500 px CSS (écran Full HD à 125 % ≈ 1 536 px ; tableau en lecture ≈ 1 213 px constaté par Seb).
  - ING-STICKY-5 (`317f9a8`) : en-tête collé aussi en modification et en ajout. `ing-collant` dépend de l'état `debordement` : `useLayoutEffect` + `ResizeObserver` sur la carte et le tableau, `table.offsetWidth > carte.clientWidth + 1` (si le tableau déborde, cadre à défilement et en-tête non collé).
  - ING-HIST-2 (`1bf8c89`, fenêtre « Historique — {nom} ») : variations calculées depuis le prix en vigueur à la date limite (dernière entrée ≤ date) ; cartes « Dernier changement », « Sur 1 mois », « Sur 3 mois », « Sur 6 mois » ; variation nulle en gris sans flèche ; unité `EUR/{baseUnit(unite)}` dans le tableau et l'infobulle (au lieu de « EUR/g ») ; dates de l'axe en jour/mois avec `minTickGap={16}` ; surcoût « −x EUR/couvert » masqué sous 0,0005. Commit vide `6cec361` pour relancer le déploiement Vercel.
  - ING-LEAVE-2 (`e439847`, hook `client/src/hooks/useAvertirAvantDepart.js`) : tant qu'une saisie n'est pas enregistrée, `beforeunload` (fenêtre du navigateur) et, sur un clic de lien interne (écouteur en capture sur le document : bouton gauche sans touche, même origine, `target` absent ou `_self`, sans `download`, chemin différent), `window.confirm('Des modifications ne sont pas enregistrées. Quitter quand même ?')`. Ingrédients : ligne en édition réellement modifiée (`ingredientModifie`, champs de `startEdit`, nombres comparés comme nombres) ou formulaire d'ajout ouvert et différent de `EMPTY`. Fiche : mode Modifier et `ficheModifiee(form, recette)` (clé par clé, `prixVentePratiqueTTC` ignoré). Nouvelle fiche : formulaire différent de `defaultForm` ou description IA saisie, levé pendant l'enregistrement (`saving`). Non couverts : bouton retour du navigateur, navigations faites par le code, déconnexion, import de facture.
  - DASH-2 (`22e9f0c`, `Dashboard.jsx`) : cartes « Votre marge » (food cost moyen et badge, « N fiches sur M dépassent votre cible », « Food cost moyen : X point(s) sous / au-dessus de votre cible de Y% » ou « pile sur votre cible », pastilles de carte), « À faire » (fiches au-dessus de la cible triées par surcoût : « Food cost X% pour une cible de Y% · Z € HT de trop par couvert », puis « N fiches sans prix de vente » ; 3 lignes au plus ; ignore le filtre de carte) et « Repères » (nombre de fiches, prix de vente moyen, fiche la plus rentable) ; anecdote plus compacte ; une seule colonne sous 1 024 px. Compte sans fiche : « Créez votre première fiche technique pour voir ici votre food cost et vos marges. » et « + Nouvelle fiche » ; échec du chargement des fiches : « Impossible de charger vos données. Rechargez la page. ». Retirés : tuiles « Fiches au-dessus de la cible », « Plus rentable », « Coûts / 7 j », cartes « Coût matière moyen » et « Fiches actives », lignes « hausse d'ingrédient », `varCoutsOverDays`.
  - DASH-3 (`747a77e`, `Dashboard.jsx`, `utils.js`, `Ingredients.jsx`) : carte « Prix qui bougent » (étiquette « 30 jours ») en tête de la colonne de droite. Historique regroupé par nom normalisé (`normaliserTexte`), prix ≤ 0 ignorés ; référence = prix en vigueur à J-30, sinon première entrée de la fenêtre ; « Nouveau » si pas de référence, unité de base différente ou référence ≤ 0 ; ligne masquée si aucune fiche n'utilise l'ingrédient ; 5 lignes au plus, les plus récentes d'abord. Ligne : « 6.20 → 7.10 € / kg · 4 fiches », pastille « ▲ x% » (rouge), « ▼ x% » (vert) ou « Nouveau » (infobulle « Premier prix enregistré : pas encore d'ancien prix à comparer ») ; vide : « Aucun prix n'a changé ces 30 derniers jours. ». Clic : fenêtre d'historique (`HistoriqueModal`, exportée d'`Ingredients.jsx`, chargée à la demande par `lazy`). `baseUnit` copiée dans `utils.js`. DASH-4 (« petit chef ») : abandonné par Seb, aucun commit.
  - ING-FICHE-1b (`23ee306`, `server/routes/recettes.js`, `FicheTechnique.jsx`, `NouvelleRecette.jsx`) : voir le point 20 du tableau des bugs. `syncIngredientsToBase` est attendue (en cas d'erreur : `err.name` journalisé, liste vide, la fiche est enregistrée quand même) et renvoie les ingrédients créés ; POST et PUT `/api/recettes` ajoutent `ingredientsCrees` à la réponse et le retirent du corps reçu (jamais enregistré). Fiche : toast « 1 ingrédient ajouté au catalogue : {nom} » ou « {N} ingrédients ajoutés au catalogue : {nom1}, {nom2}, {nom3} » (au-delà : « et k autre(s) »), suivi de « — prix à compléter dans Ingrédients. » si un prix vaut 0 ; 6 s ; catalogue rechargé. Nouvelle fiche : liste transmise par l'état de navigation, affichée puis effacée. Redéploiement Render nécessaire (serveur modifié).
  - ING-FICHE-2 (`08666d7`, `FicheTechnique.jsx`) : en modification, « EUR HT / {unité} » à droite du champ prix (même règle qu'en lecture : ligne suivie → `baseUnit` de la ligne ; sinon unité du catalogue ; sinon `baseUnit` de la ligne).
  - ING-FICHE-2c (`ded2df9`) : menu d'unité en modification avec `minWidth: 84px` et `flexShrink: 0` (il était comprimé depuis ING-FICHE-2).
  - ING-FICHE-2b (`68096ad`) : infobulle du ⚠️ de famille (`messageFamilleDifferente`) : « Cette ligne est en {unité de la ligne}, mais le prix de l'ingrédient au catalogue est {au kg | au litre | à la pièce} : le coût peut être faux. Mettez la ligne dans la même unité que le catalogue ({unité du catalogue}) ou vérifiez le prix dans Ingrédients. », en modification et en lecture ; règle inchangée (`famillesIncompatibles` : pièce contre masse ou volume).
  - ING-FICHE-3 (`19a80e2`, `NouvelleRecette.jsx`) : « EUR HT / {unité} » à côté du champ prix (unité du catalogue si l'ingrédient y est, sinon `baseUnit` de la ligne, importée de `utils.js`) ; menu d'unité avec `minWidth: 84px`.
  - ING-FICHE-3b (`fe5fe7f`) : colonne Ingrédient d'au moins 200 px (`div` autour d'`IngredientAutocomplete`) ; formulaire élargi de 820 à 940 px ; pas de cadre à défilement (il coupait la liste de suggestions).
  - ING-FICHE-5 (`6ef9149`, `FicheTechnique.jsx`) : en modification, sous le champ prix : « Prix géré dans Ingrédients : modifiez-le là-bas, cette valeur sera ignorée. » si l'ingrédient est au catalogue (nom comparé sans la casse) avec un prix > 0, que la ligne n'est ni une sous-recette ni une ligne suivie, et que la valeur saisie s'écarte de plus de 0,005 du prix du catalogue. Décision de Seb : modifier le prix d'une ligne ne modifie jamais le catalogue.
  - ING-FACT-1b (`b7d4548`, `server/routes/ia.js`, prompt de `/analyser-facture`) : `unite` « string ou null » (null si absente ou illisible) ; `prix_unitaire` = prix d'une unité de la colonne `unite` de la même ligne ; `prix_total` = montant total de la ligne sur la facture ; montants hors taxes (« utilise la colonne HT de la facture, et ne convertis jamais un montant TTC en HT toi-même »). Redéploiement Render nécessaire.
  - ING-FACT-2 (`737e7e7`, composant `ImportFacture`) : à l'analyse, prix converti en prix par unité de base pour la masse et le volume (g et ml ×1000, cl ×100, mg ×1 000 000, arrondi à 4 décimales) ; inchangé pour kg, L, pièce, botte et unités inconnues ; « EUR HT / {unité} » à côté du champ prix ; menu d'unité sur « — » quand l'unité est absente (plus de « kg » par défaut). ⚠️ « Unité illisible ou inconnue sur la facture : choisissez l'unité et vérifiez le prix. » pour une unité absente, une cuillère ou une unité hors menu (les autres unités du menu, dont botte, sont acceptées), levé dès qu'une unité est choisie. ⚠️ « Le prix ne correspond pas au total de la ligne (X EUR HT / unité attendu) : vérifiez. » si le prix s'écarte de plus de 15 % de `prix_total` / quantité en unité de base (non bloquant). Association à un ingrédient de famille incompatible (pièce contre poids ou volume) : message sur la ligne. Bandeaux au-dessus du tableau : « Choisissez l'unité de chaque ligne cochée marquée ⚠️ (unité illisible ou inconnue sur la facture), puis vérifiez son prix. » et « Une ligne cochée est associée à un ingrédient dont l'unité n'est pas de la même famille (pièce contre poids ou volume) : choisissez un autre ingrédient ou « Créer comme nouveau ». » ; « Valider » bloqué tant qu'une ligne cochée est dans l'un de ces cas (en création comme en association). Tous les champs restent modifiables avant « Valider » ; changer l'unité ne recalcule pas le prix.
  - ING-FACT-3b (`a8cfe80`) : rapport « Impact sur vos fiches » de l'import de facture calculé avec `coutIng` (conversion d'unités et rendement), au lieu de quantité × prix.
  - HIST-DATE-1 (`e01a861`, `Ingredients.jsx`) : colonne Date du tableau de la fenêtre d'historique (`HistoriqueModal`, aussi ouverte depuis la carte « Prix qui bougent » du Dashboard) formatée par la fonction `dateHistorique` : « jj/mm/aaaa » au lieu de « aaaa-mm-jj ». Une date absente (`null`, `undefined`) donne une cellule vide au lieu de faire planter la fenêtre.
  - HIST-DATE-2 (`5610150`) : une chaîne ISO avec heure et fuseau (« Z » ou ±hh:mm) est convertie en heure de Paris (`Intl.DateTimeFormat`, `timeZone: 'Europe/Paris'`, `hourCycle: 'h23'`), quel que soit le fuseau du navigateur ; avant, l'heure affichée était l'heure UTC. Sans fuseau : date réordonnée, heure recopiée ; date seule : « jj/mm/aaaa » ; autre valeur : affichage d'avant.
  - HIST-DATE-3 (`5f1da56`) : heure au format « 11h18 » (« 29/10/2026 11h18 »), secondes ignorées sans arrondi. Seul l'affichage change : la suppression d'une entrée envoie toujours `d.date` brute ; graphique, `varSince` et Dashboard inchangés. HIST-DATE-1 à 3 validés en production le 2026-11-03.
  - FICHE-TITRE-1 (`ab10381`, `NouvelleRecette.jsx`) : titre de la section du tableau « Ingrédients » (au lieu de « Ingredients »). Voir (ddddd).
  - FICHE-TEXTE-1 (`a1e2a5d`, `NouvelleRecette.jsx`) : aide du champ de description libre « Décrivez votre recette librement : nom du plat, ingrédients, technique de cuisson, nombre de couverts... ».
  - FICHE-TEXTE-2 (`9a06e1e`, `NouvelleRecette.jsx`) : 14 textes affichés accentués : « Créer la fiche », « Décrire votre recette », « — ou créer manuellement — », « Informations générales », « Catégorie », « Prép. (min) », « Décrivez brièvement la recette... », en-têtes du tableau « Ingrédient », « Qté », « Unité », « Prix/unité (EUR) », « Coût », « Total matières », « Coût / portion ». Valeurs de données (`CATEGORIES`, `UNITES`), clés et identifiants inchangés. FICHE-TITRE-1, FICHE-TEXTE-1 et 2 validés en production le 2026-11-03.
- **Sprints du 2026-11-04** (validés en production par Seb ; noms ING-STICKY de cette série distincts de ING-STICKY-2 à 5 du 2026-11-02 ci-dessus) :
  - ING-STICKY-1 (`024c052`) : bouton « + Ajouter » flottant (fixe, en bas à droite, z-index 40) ; masqué quand le formulaire d'ajout est ouvert, pendant l'édition d'une ligne et, depuis ING-SUPPR-1, pendant une sélection. Les trois boutons d'ajout existants restent.
  - ING-STICKY-2 (lecture seule, sans commit) : sur téléphone (Chrome Android), toute la page glissait de gauche à droite et le bouton flottant n'apparaissait qu'en dézoomant.
  - ING-STICKY-3 (`b266d01`) : `maxWidth: '100%'` sur les menus « Tous les fournisseurs » et « Toutes les fiches » des filtres. Cause corrigée : un nom long élargissait toute la page sur téléphone et repoussait le bouton flottant hors de l'écran.
  - SCROLL-1 : abandonné, non nécessaire (le champ « Nom * » du formulaire d'ajout a déjà un `autoFocus` ; le vrai problème était l'accès au bouton).
  - ING-SUPPR-1 (`1c5a727`) : suppression multiple, côté client seul (aucun changement dans `server/`). Colonne de cases à gauche du tableau ; la case de l'en-tête ne coche que les lignes affichées ; la sélection est vidée quand la recherche, un filtre ou le tri changent. Barre collée en bas « N ingrédient(s) sélectionné(s) » avec « Tout désélectionner » et « Supprimer la sélection » (rouge). Confirmation avec le nombre, « Cette action est définitive », et un avertissement si des ingrédients sont utilisés dans des fiches. Suppressions à la suite avec la route `DELETE` existante ; en cas d'échec partiel, les ingrédients non supprimés restent cochés, avec « N supprimé(s), M en échec : réessayez. » ; réussite : « N ingrédient(s) supprimé(s) » pendant 3,5 s. Bouton flottant masqué pendant une sélection ; tableau à `minWidth: 1000px`. Aucune annulation pour la suppression en lot (« ↩ Annuler » ne recréerait pas l'ingrédient côté serveur, voir (www)). Validé par Seb en production sur ordinateur (tests 1 à 6) ; téléphone non vérifié. Limites connues, non corrigées : un ingrédient déjà supprimé ailleurs est compté « en échec » (`api.js` ne transmet pas le statut HTTP) ; un ingrédient supprimé mais encore utilisé dans une fiche revient au catalogue au prochain enregistrement de cette fiche (`syncIngredientsToBase`, ING-FICHE-1b) ; le message de la sélection et celui de l'import de facture sont deux messages distincts qui peuvent se superposer ; l'identifiant d'une ligne cochée puis supprimée avec « ✕ » reste en mémoire sans effet visible.
- **Demande de Seb (2026-11-04)** : pouvoir supprimer plusieurs ingrédients en une fois (cas : un client qui prend le pack exemple doit tout supprimer un par un). Fait par ING-SUPPR-1 pour les ingrédients seulement. Recommandation de Claude, non décidée par Seb : une action « Supprimer les exemples » qui retire tout ce que le pack a injecté, à traiter dans le chantier de l'onboarding (voir (oooooo)). [Mis à jour le 2026-11-06 : décision de Seb : action « Supprimer les exemples » abandonnée.]
- **Décision de Seb (consignée le 2026-11-05)** : unité « pincée » : on laisse (le chef écrit « 1 gramme »).

### Cartes
- CRUD cartes avec sections par catégorie
- **Recommandation de Claude (consignée le 2026-11-05), non contestée par Seb** : pas de barre d'actions collée pour l'instant, car pour une carte existante tout s'enregistre déjà automatiquement sauf le nom ; à reprendre lors de l'audit de fin de série (voir (dddd)).
- **Éditeur** (EditeurCarte) : drag & drop sections (@dnd-kit), ajout/suppression plats, recherche fiches
- **Vue consultant** (VueCarte) deux panneaux :
  - Gauche : menu visuel, accordion par section, prix TTC éditables inline (label "Prix TTC"), badges food cost
  - Droite : KPIs globaux, food cost par section, 10 recommandations automatiques
- **Sync prix bidirectionnelle** : modification dans VueCarte ou dans FicheTechnique propage dans les deux sens via `PUT /api/recettes/:id/prix`
- **Prix de vente d'un plat** (CARTE-PRIX-1 `d57fbe8`, CARTE-REFRESH-1 `93686bf`) : dans la vue et dans l'éditeur, enregistré une seule fois, à la sortie du champ ou sur Entrée, via `api.recettes.updatePrix` (serveur : fiche + toutes les cartes qui contiennent la recette) ; champ vide : l'ancien prix revient, rien n'est envoyé ; « 0 » tapé : enregistré ; prix inchangé : rien n'est envoyé. Le champ de l'éditeur met aussi à jour la fiche. Côté client, `appliquerPrixPlat` met à jour tout de suite `cartes`, `carteActive` et `recettes` ; `rechargerDonnees` relit cartes et recettes en cas d'échec. Rappel serveur : à chaque lecture, le prix de la fiche (`prixVentePratiqueTTC`, s'il n'est pas nul) remplace le prix stocké dans la carte (`applyFichePrix`, `cartes.js`).
- **Enregistrements automatiques** : dans l'éditeur, l'ajout et le retrait d'un plat, l'ajout et la suppression d'une section et la réorganisation des sections passent par `setFormAndSave` et enregistrent la carte **immédiatement** (`api.cartes.update`, carte déjà créée seulement) ; le nom de la carte n'est enregistré qu'avec « Sauvegarder ». La vue (VueCarte) n'enregistre plus la carte (ni immédiatement ni par délai). Prix des plats : voir « Prix de vente d'un plat ».
- **Export Allergènes** (bouton « Allergènes ») : génère en PDF le Format A (tableau paysage serveurs, 14 colonnes) par `downloadPDF` (html2pdf) et l'ouvre dans un nouvel onglet
- **Export Argumentation** : document A4 par catégorie, nom en gras + `description_commerciale`
- Aucun `window.print()` automatique — le chef choisit d'imprimer ou non

### Sous-recettes
- CRUD de préparations de base (fond de veau, pâte sablée, sauce…) avec coût calculé
- Réutilisables comme ingrédient dans n'importe quelle fiche technique
- Même modèle de calcul que les recettes (`coutPortionHT`)
- **SOUS-DUPLIQUER-1** (`ad8d38f`, 2026-11-04, validé en production par Seb) : bouton « Dupliquer » à côté de « Modifier » dans la liste ; la copie s'appelle « <nom> (copie) », avec le message « Sous-recette dupliquée ✓ » pendant 3 s. Limites connues, non corrigées : aucun message si la duplication échoue ; des copies répétées portent le même nom.

### Prix des sous-recettes dans les fiches (Sprints 6 à 15)
- **Sprint 6** (`32e3804`) : une ligne de fiche issue d'une sous-recette sans identifiant (ajoutée avant le Sprint 8) reçoit des avertissements adaptés dans `FicheTechnique.jsx` (`estSousRecette`), quand aucune entrée catalogue du même nom n'existe.
- **Sprint 7** (`3b670d0`) : `syncIngredientsToBase()` ne crée plus d'entrée catalogue fantôme pour un nom de sous-recette (lecture des sous-recettes de l'utilisateur, try/catch local).
- **Sprint 8** (`255cb1b`) : `selectSR` (`IngredientAutocomplete.jsx`) stocke `sousRecetteId` dans la ligne ; la saisie libre et la sélection d'un ingrédient catalogue le remettent à `null`.
- **Sprint 9** (`ee73ccd`) : `server/lib/conversions.js` (COPIE de `client/src/conversions.js`), `server/lib/prixSousRecette.js` (`calculerPrixUnitaireSousRecette`, `memeFamilleUnite`) et `server/scripts/verifier-conversions.js`. **Règle** : toute modification de `client/src/conversions.js` doit être reportée dans `server/lib/conversions.js`, puis lancer `node server/scripts/verifier-conversions.js` — le test n'est pas automatique.
- **Sprint 10** (`fe90bbc`) : `sousRecetteId` effacé quand la ligne est associée à un ingrédient du catalogue ou que son prix est modifié à la main (pas lors d'un changement d'unité).
- **Sprint 11** (`e138634`) : `GET /recettes` et `GET /recettes/:id` chargent le catalogue une seule fois par appel (`enrichirLignesAvecCatalogue`, fonction pure exportée) ; résultat identique, N+1 requêtes ramenées à 2.
- **Sprint 12** (`f8ffb88`) : une ligne qui porte un `sousRecetteId` voit son prix recalculé côté serveur depuis la sous-recette (recherche par identifiant, filtre strict `user_id` sans repli `demo`), seulement si la famille d'unité de la ligne et celle de la sous-recette sont identiques ; sinon comportement antérieur (catalogue puis prix de la ligne). Les ingrédients internes de la sous-recette sont enrichis avec la règle de `sous_recettes.js` (le catalogue écrase toujours, même à 0), reproduite dans `prixLigneSousRecette` (`recettes.js`) — **2 copies de cette règle à garder alignées**. Le prix est arrondi à 5 décimales, comme `selectSR`. L'unité de la ligne n'est jamais modifiée.
- **Sprint 13** (`c8240ec`) : libellé du coût unitaire des sous-recettes corrigé (`EUR/kg`, `EUR/L`, `EUR/pièce`) dans `SousRecettes.jsx` et `IngredientAutocomplete.jsx` ; calcul inchangé.
- **Sprint 14** (`ab36acd`) : `FicheTechnique.jsx` affiche une ligne suivie (`ligneSuivie` = identifiant trouvé et même famille d'unité) comme un ingrédient : étiquette d'unité cohérente sans `⚠️`, champ prix grisé en édition, `⚠️` « Prix manquant » si la sous-recette n'a pas de prix, pas de bannière « Associer ».
- **Sprint 15** (`193780e`) : le `⚠️` « Sous-recette : prix copié à l'ajout… » est supprimé pour les anciennes lignes sans identifiant (prix > 0) ; les `⚠️` « Prix manquant » des lignes à prix 0 sont conservés. **Limite connue** : une ancienne ligne ne suit pas la sous-recette et ne l'indique plus.

### Menu Engineering
- Import des ventes via scan IA (image/PDF rapport de caisse → extraction automatique nom plat + quantités)
- Matrice BCG automatique : **Stars** (marge haute + ventes hautes), **Plowhorses** (marge faible + ventes hautes), **Puzzles** (marge haute + ventes faibles), **Dogs** (marge faible + ventes faibles) ; un plat sans prix de vente n'apparaît dans aucun quadrant (voir « Plat sans prix de vente »)
- Recommandations automatiques par catégorie (garder, valoriser, ajuster prix, retirer)
- **Marge en HT − HT** (MENU-ENG-1b, `0de8755`, règle décidée le 2026-10-27) : marge unitaire HT = `prixVenteHT(prixVente TTC, parametres.tva) − coutMat` (HT) ; marge totale = marge unitaire × quantité. `recalculerLigneMargeHT` (`client/src/utils.js`) recalcule à l'affichage les lignes déjà enregistrées (consultation, historique, agrégation de l'Analyse) à partir de `prixVente`, `coutMat` et `quantite` stockés ; rien n'est modifié en base ; une ligne sans `prixVente`, `coutMat` ou `quantite` numérique garde ses marges enregistrées. `computeQuadrant` inchangé par MENU-ENG-1b (modifié ensuite par MENU-ENG-2b, voir « Plat sans prix de vente »). En-têtes « Coût mat. HT », « Marge/u HT », « Marge tot. HT », « Marge unit. HT ». La TVA de vente est lue par `api.parametres.get()` (repli 10). Origine du prix de vente : trois sources (lecture du fichier de caisse `prixVenteIA`, sinon prix pratiqué TTC de la fiche `prixVentePratiqueTTC`, ou saisie manuelle dans le champ « Prix TTC ») ; au calcul, `m.prixVente` (lecture IA ou saisie) prime, sinon le prix de la fiche, sinon 0 ; plusieurs lignes de caisse pour une même fiche sont fusionnées par `recetteId` et seul le prix de la première est conservé. Hypothèse retenue : le prix lu sur le rapport de caisse est TTC (nature réelle introuvable dans le code). Testé en production le 2026-10-27 : formule vérifiée sur 14 plats d'un rapport, consultation et analyse cohérentes, total du rapport identique dans l'historique et l'analyse.
- **Plat sans prix de vente** (MENU-ENG-2b, `eac1685`) : un `prixVente` numérique ≤ 0 donne `sansPrix: true` et des marges `null` (`recalculerLigneMargeHT` pour les rapports enregistrés, même règle à l'import) ; le plat n'est pas classé (quadrant `null`), et il est exclu des moyennes de `computeQuadrant`, du classement et de la marge totale ; ses quantités restent comptées (total des ventes, part des ventes, graphiques). Dans l'Analyse agrégée (`aggregerRapports`), un plat n'est « sans prix » que si aucune de ses lignes n'a de prix ; sinon, sa marge unitaire = marge totale des lignes avec prix ÷ quantités de ces lignes (0 si ces quantités sont nulles). Une ligne enregistrée sans champ `prixVente` numérique garde ses valeurs stockées. Textes affichés : encadré « Non classés, prix de vente manquant : » suivi des noms, sous la matrice ; dans le tableau détaillé, marges « — » et libellé « Prix de vente manquant : marge non calculée » ; note de pied de tableau « 1 plat sans prix de vente, exclu de la marge » ou « N plats sans prix de vente, exclus de la marge ». Le message « ⚠ Urgent — vous perdez de l'argent à chaque vente » ne concerne plus que les marges réellement négatives.
- **Limites connues (après MENU-ENG-2b)** : un plat avec un prix mais un coût matière à 0 a une marge égale à son prix HT et se place en général du côté « rentable » de sa catégorie (marge ≥ moyenne), sans aucun signal. Correction du prix d'un rapport enregistré : la vue consultation ne modifie que les quantités et la date ; le bouton « Modifier » de l'Historique rouvre l'étape de rapprochement avec le champ « Prix TTC » puis « Mettre à jour → » (non vérifié en production ; un champ vidé ou à 0 reprend le prix de la fiche) ; un rapport sans `matchings` (importé avant cette fonction) ne peut pas être modifié : il faut le supprimer puis le réimporter. Le défaut d'affichage de l'Analyse agrégée (qqqq) est corrigé par MENU-ENG-3b : voir « Moyennes de l'Analyse agrégée ».
- **Moyennes de l'Analyse agrégée** (MENU-ENG-3b, `242613c`) : dans `aggregerRapports`, le « Prix TTC » et le coût matière affichés pour un plat sont des moyennes pondérées par la quantité, calculées sur ses lignes avec prix dont `prixVente`, `coutMat` et `quantite` sont numériques ; on a donc Marge/u HT = `prixVenteHT(prix moyen) − coût moyen`, à un centime près (arrondi de l'affichage). Plat sans prix : prix de la première ligne (affiché « — ») et coût = moyenne pondérée par la quantité sur toutes ses lignes dont `coutMat` et `quantite` sont numériques. Poids total à 0 : prix et coût de la première ligne. Un coût non numérique est affiché à 0. Marges, quadrants et totaux inchangés.
- **Autres limites connues (diagnostic MENU-ENG-3a, non corrigées)** : la colonne Qté compte toutes les ventes alors que la marge unitaire n'est calculée que sur les ventes avec prix, donc Marge/u × Qté ne donne pas Marge tot. pour un plat qui a des lignes avec et sans prix ; le champ de quantité de l'édition d'un rapport (vue consultation) accepte une valeur négative malgré `min="0"` (`parseFloat` sans plancher) ; le regroupement de l'Analyse se fait par `recetteId`, puis par `nomFiche`, puis par `nomPOS` : un plat sans fiche liée dont le nom de caisse varie donne plusieurs lignes séparées ; `categorieMenu` est celui de la première ligne rencontrée (classement par catégorie et filtre compris) ; la courbe de marge par date applique la marge unitaire à toutes les quantités (ventes sans prix comprises) et répartit les ventes d'un plat à parts égales entre ses dates.
- **Calendrier des imports** : navigation mensuelle, dates occupées visuellement marquées (basées sur `reportDate`), clic date occupée → vue consultation, clic date libre → import
- **Vue consultation par date** (`DateReportViewer`) : sélecteur en pills si plusieurs rapports sur la même date, affiche `validatedData` (lignes confirmées avec quadrants) et `extractedData` (brut IA)
- **Édition inline** : bouton "Modifier" sur chaque rapport — édition des quantités ligne par ligne + modification de la `reportDate`. Sauvegarde via `PUT /api/ventes/:id`. Depuis MENU-ENG-1b (`0de8755`), la consultation recalcule à l'affichage les marges et les quadrants à partir des valeurs enregistrées ; les valeurs enregistrées en base (marges, quadrants) ne sont pas modifiées par l'édition (comportement de l'édition non vérifié en production).
- **Import multiple à la même date** : depuis la vue consultation, bouton "Ajouter un rapport" démarre un import sans écraser les existants. Bannière de contexte dans l'étape 1 + date verrouillée. Après sauvegarde, retour automatique à la vue consultation avec le nouveau rapport sélectionné.
- **Lien scan source** : chaque rapport mémorise `sourceDocumentId` pointant vers `documents_ventes`. Vue consultation lazy-fetch le fichier et affiche une prévisualisation inline (image) ou lien de téléchargement (PDF).
- **Flow d'import simplifié** : les blocs "Granularité des données" et "Période et carte concernée" ont été supprimés. La `reportDate` est directement la date sélectionnée dans le calendrier (fallback : date du jour). Plus de saisie manuelle de dateDebut/dateFin ni de sélecteur de carte à l'import. Les champs `dateDebut`, `dateFin`, `cartesIds` restent présents en base pour la compatibilité des anciens rapports.
- **Résultats** : seule la matrice 2×2 et l'analyse détaillée (tableau + graphiques) sont affichées. Les 4 cards de synthèse horizontales (⭐ À conserver / 🐄 À retravailler / 🔍 À pousser / 💀 À sortir) ont été supprimées comme redondantes.

### Organisation / Calendrier
- Module accessible depuis la sidebar
- Gestion de rappels, événements et notes avec date
- **Widget dashboard** : affiche les éléments d'agenda du jour (J0) jusqu'à J+2
- **Anecdote du jour** : citation ou fait culinaire affiché sur le dashboard (données statiques `anecdotes.js`)
- **Sprints du 2026-11-03 au 2026-11-04** (validés en production par Seb) :
  - ORGA-DATE-1 (`7c77212`, 2026-11-03) : jours d'un événement sur plusieurs jours calculés entièrement en UTC dans le mini-calendrier (`new Date(… + 'T00:00:00Z')`, `setUTCDate`), indépendants du fuseau du navigateur ; `today()` renvoie la date du jour locale (« aaaa-mm-jj »). Voir (ffffff) et (aaaaaa).
  - ORGA-LIBELLE-1 (`fcfc5f8`, 2026-11-03) : le bloc des éléments sans date s'appelle « Pense-bête », avec un « ? » dont l'infobulle (`title`, au survol seulement) dit « Rappels et notes sans date ».
  - ORGA-DATE-2 (`871e9b7`, 2026-11-03) : un événement ne peut plus être enregistré sans date (`dateEvenementManquante`, message « Indiquez la date de l'événement. »), libellé « Date * » pour un événement. Le formulaire (`ItemModal`) est aussi celui du Dashboard, la règle s'y applique donc. Serveur inchangé (voir (kkkkkk)).
  - DASH-AGENDA-1 (`4c8a7d3`, 2026-11-04) : le widget « À venir · 3 jours » du Dashboard affiche aussi les notes datées ; un élément de statut « fait » n'y apparaît plus.
  - DASH-AGENDA-2 (`afa8c1d`, 2026-11-04) : un événement sur plusieurs jours reste affiché tant que sa fenêtre (début → `dateFin`) touche aujourd'hui → aujourd'hui + 2 ; une fois commencé, sa ligne affiche « Jusqu'au 14 nov. », sans heure. Le filtre compare des jours, pas des heures.
  - AGENDA-HEURE-1 (`760fc8e`, 2026-11-04) : heure affichée « 18h30 » (`formatHeure`, `client/src/utils.js`), dans les cartes d'Organisation et le widget du Dashboard ; la saisie (`<input type="time">`) et la valeur enregistrée ne changent pas.
  - ORGA-COULEURS-1 (`11566bb`, 2026-11-04) : couleur = type (rappel `#3B82F6`, événement `#2D6A4F`, note `#C9A84C`) ; `TYPE_COLORS` exporté par `Organisation.jsx` et importé par le Dashboard (fin de `TYPE_COLORS_AG`) ; un point par type sous chaque jour du mini-calendrier (blancs sur le jour sélectionné) ; légende Rappel / Événement / Note sous le calendrier.
  - ORGA-POINTS-1 (`6d55bcb`, 2026-11-04) : points du mini-calendrier à 4 px.
  - ORGA-STATUT-1 (`40893e4`, 2026-11-04) : statut = forme et gris (`#9CA3AF`) ; fait : rond gris plein avec coche blanche ; reporté : rond à bordure grise avec une flèche ; à faire inchangé. Titres de section du Pense-bête, étiquette « Reporté » et boutons de statut du formulaire en gris ; `STATUT_COLORS` supprimé.
- **Décisions de Seb (consignées le 2026-11-04)** : nom « Pense-bête » pour les éléments sans date ; un événement exige une date ; dans le widget du Dashboard, le jour fait foi (un élément reste affiché jusqu'à la fin de sa journée) ; statut = forme et gris, type = couleur.
- **Décision de Seb (consignée le 2026-11-05)** : pas de rappels en retard dans le widget du Dashboard (DASH-AGENDA-3), à reprendre si des clients le demandent (voir (llllll)).

### Onboarding & Product Tour
- **Onboarding inscription** : 6 écrans au premier login depuis ONBOARD-8 (`client/src/pages/Onboarding.jsx`, barre de progression à 6 points) :
  1. « Bienvenue, parlons de vous. » : prénom et nom de l'établissement (prérempli avec le nom de l'inscription depuis ONBOARD-5).
  2. « Quel type d'établissement ? » (Gastro, Brasserie / traditionnel, Fast-food / snacking, Traiteur, Hôtel / restaurant d'hôtel, Autre) et « Quel est votre rôle ? » (Chef, Gérant, Directeur d'établissement, Autre). Le type préremplit le food cost cible de l'écran 3 (`FC_PRESETS`, FC-COHERENCE-1) : Gastro 32, Brasserie / traditionnel 32, Fast-food / snacking 28, Traiteur 30, Hôtel / restaurant d'hôtel 30, Autre 30, 30 sans choix. Recliquer un type, même déjà choisi, remet la cible au préréglage de ce type.
  3. « Deux réglages pour des calculs justes » : « Votre objectif de food cost » (curseur de 20 à 50, pas de 1, prérempli selon le type ; aide « Valeur proposée pour votre type d'établissement. Vous pourrez la modifier à tout moment dans Paramètres. ») et « Votre TVA de vente » (10 %, 5,5 %, 20 %, aucune présélection ; aide « La TVA que vous appliquez à vos ventes (celle que vous facturez à vos clients). »).
  4. « Qu'est-ce qui vous amène ? » (objectifs, choix multiple, champ libre facultatif si « Autre »), « Combien de plats gérez-vous environ ? », « Comment nous avez-vous connu ? » et, depuis ONBOARD-10, « Comment gérez-vous vos fiches techniques aujourd'hui ? » (« Sur papier ou cahier », « Sur Excel ou Google Sheets », « Avec un autre logiciel », « Je n'en ai pas encore » ; champ « Lequel ? » obligatoire si « Avec un autre logiciel », 100 caractères au plus ; changer de choix vide ce champ).
  5. « Comment souhaitez-vous démarrer ? » : « Commencer avec un exemple » (`POST /api/onboarding/inject-example`, `examplePackChoice: 'example'`) ou « Créer avec mes propres données » (`POST /api/onboarding/skip-example`, `examplePackChoice: 'blank'`) ; en cas d'échec du pack, message et lien « Continuer sans exemple → ».
  6. « Votre espace est prêt. » : bouton « Accéder à mon espace → ».
  Réponses obligatoires (ONBOARD-8, `reponsesOk`) : écran 1, prénom et nom non vides après `trim()` ; écran 2, type et rôle ; écran 3, TVA ; écran 4, au moins un objectif, nombre de plats, source, gestion des fiches et « Lequel ? » le cas échéant. Tant qu'il manque une réponse, « Continuer → » est grisé et la ligne « Merci de répondre à toutes les questions pour continuer. » s'affiche. Pas d'obligation côté serveur (décision : le client suffit pour l'instant).
  « ← Retour » (ONBOARD-9) : écrans 2 à 5, masqué pendant l'injection du pack à l'écran 5 ; pas sur les écrans 1 et 6 ; les réponses sont conservées.
  Les réponses restent dans l'état React ; le choix du pack est envoyé dès l'écran 5 ; à l'écran 6, `finish()` envoie `PUT /api/auth/profil` (`prenom`, `etablissement` s'il n'est pas vide, `typeEtablissement`, `role`, `objectifs`, `nbPlats`, `foodCostCible`, `tva`, `sourceDecouverte`, `gestionFiches`, `gestionFichesAutre` nettoyé par `trim()`, `onboardingComplete: true`). Côté serveur : enregistrement dans `users` ; `foodCostCible` copié dans `parametres` ; `tva` validée (5.5, 10 ou 20, sinon 400) et rangée seulement dans `parametres` ; `gestionFiches` et `gestionFichesAutre` validés (chaîne, `trim()`, 100 caractères au plus, `gestionFiches` égal à l'une des quatre réponses, sinon 400) ; les autres réponses ne sont pas validées (voir (hhhhhhh)).
- **Product tour driver.js** : visite guidée 7 étapes déclenchée post-onboarding, relançable depuis Aide → "Revoir la démonstration"
- `localStorage.onboarding_done` contrôle le déclenchement
- **Sprints du 2026-11-05 et 2026-11-06 (onboarding, visite guidée)** (ONBOARD-2 et ONBOARD-3 validés en production par Seb le 2026-11-06 sur ordinateur, six vérifications : menu non coupé à toutes les étapes, boutons nets, compteur « Étape N sur 7 », logo reconnaissable, bouton « Nouvelle fiche » entier, textes sans tirets ; téléphone non testé) :
  - ONBOARD-1 (lecture seule, sans commit, 2026-11-05) : lecture de la visite guidée (`client/src/utils/onboardingTour.js`, `tour.css`, `App.jsx`), cause de six défauts visibles identifiée.
  - ONBOARD-2 (`886c9df`, 2026-11-05) : le menu garde la hauteur de son contenu pendant la visite (`flex: '1 0 auto'` sur le `<nav>`, `App.jsx`) ; boutons de la visite sans `text-shadow` ; police Inter à la place de DM Sans (non chargée par `index.html`, qui ne charge que Inter et Playfair Display) ; compteur « Étape N sur 7 » propre à chaque étape ; petit logo à gauche du titre à la place du grand logo répété ; fenêtre à droite de l'élément du menu sur ordinateur (`side: 'right'`, `align: 'start'`, `align: 'end'` pour l'étape « Nouvelle fiche »), centrée sur écran de moins de 768 px comme avant ; texte de l'étape « Nouvelle fiche » sans « IA ».
  - ONBOARD-3 (`43b8f48`, 2026-11-06) : plus de compteur sur la fenêtre d'accueil (driver.js 1.4.0 remplace un `showProgress: false` d'étape par la valeur globale quand elle est vraie ; le global passe à false et chaque étape ciblée met true) ; logo de la visite = favicon (`/FAVICONoff.png`, trèfle seul) à 36 px ; bloc du bouton « + Nouvelle fiche » avec `flexShrink: 0` (`App.jsx`) ; textes des étapes Paramètres, Ingrédients, Fiches Techniques, Nouvelle fiche et Dashboard sans « — ».
  - ONBOARD-4 (lecture seule, sans commit, 2026-11-06) : lecture de l'onboarding (`Onboarding.jsx`, portes d'accès d'`App.jsx`, `PUT /api/auth/profil`, `server/routes/onboarding.js`) ; résultats dans les points ouverts (zzzzzz) à (ggggggg).
  - ONBOARD-5 (`51f54de`, 2026-11-06) : le champ « Nom de l'établissement » de l'écran 1 est prérempli avec le nom saisi à l'inscription (prop `etablissementInitial`, passée par `App.jsx`) ; si le champ est vidé, `finish()` n'envoie pas la clé `etablissement`, ce qui évite d'écraser le nom de l'inscription par une chaîne vide. Validé en production par Seb le 2026-11-06. [Mis à jour le 2026-11-08 : le nom étant obligatoire à l'écran 1 depuis ONBOARD-8, le cas d'un champ vidé ne se produit plus depuis l'onboarding ; le code de finish() reste en place.]
  - ONBOARD-6 (`1309760`, 2026-11-06) : mascotte chef dans la visite : grand chef sur la fenêtre d'accueil (`chef-accueil.webp`, 368 × 460, affiché à 220 px de haut) à la place du grand logo ; portrait rond de 56 px devant le titre de chaque étape ciblée (`chef-etape.webp`, 128 × 128) à la place du petit trèfle. Validé en production le 2026-11-06.
  - ONBOARD-7 (`30cd7ff`, 2026-11-06) : `align: 'end'` pour l'étape Paramètres (seule étape modifiée ; « Nouvelle fiche » l'était déjà depuis ONBOARD-2) : driver.js place la flèche à 15 px du bas de la fenêtre dès que celle-ci est remontée pour tenir à l'écran, donc loin de l'entrée avec `align: 'start'` ; commentaire de `titreAvecLogo` mis à jour. Validé par Seb en production le 2026-11-06 (la flèche « Paramètres » pointe bien sur son entrée).
  - HOOKS-1 (lecture seule, sans commit, 2026-11-06) : dans `App.jsx`, cinq hooks (`useState` de `token` et `user`, trois `useEffect`) sont après les `return` des pages publiques (`/admin`, `/cgu`, `/politique-confidentialite`, `/mentions-legales`). Risque théorique seulement : depuis l'application et la connexion, tous les liens vers ces pages s'ouvrent dans un nouvel onglet (`target="_blank"`) ; les liens entre CGU, Politique et Mentions sont internes mais restent entre pages publiques (même nombre de hooks). Décision de Seb (2026-11-06) : on laisse tel quel. Voir « Pages publiques et hooks d'App.jsx » dans les patterns techniques. [Mis à jour le 2026-11-08 : six hooks depuis PARAM-PROFIL-1 (`497d3b8`), qui ajoute l'écouteur `profil_modifie` à côté des écouteurs `trial_expired` et `session_invalide` ; risque toujours théorique, règle inchangée.]
- **Sprints du 2026-11-06 au 2026-11-08 (food cost, onboarding, Paramètres, prix suggérés)** (poussés sur `origin/main` ; validés en production par Seb : FC-COHERENCE-1 et ONBOARD-8 (avant le 2026-11-08, date exacte non consignée), puis ONBOARD-9, PARAM-PROFIL-1, ONBOARD-10, TOUR-TEXTE-1 et PRIX-HT-TTC-2 le 2026-11-08 ; PRIX-APPLIQUER-1 : poussé, pas encore testé en production) :
  - FC-COHERENCE-1 (`8606375`, 2026-11-06) : nouvelles cibles proposées par type (`FC_PRESETS`, `Onboarding.jsx`), voir l'écran 2 ci-dessus. Indicateur de Paramètres (`getIndicator`, `Parametres.jsx`) : seuils `TYPE_FC` Gastro [33, 37], Brasserie / traditionnel [33, 37], Fast-food / snacking [29, 33], Traiteur [31, 35], Hôtel / restaurant d'hôtel [31, 35] ; type vide ou « Autre » : `FC_GENERIQUE` [31, 35] ; la cible est « Excellent » si ≤ premier seuil, « Acceptable » si ≤ second, sinon « À retravailler » ; couleur, libellé et message viennent du même palier ; `fcColor` et `fcLabel` supprimés ; message vert générique « — Marges confortables : vérifiez la qualité. » (le message « Zone idéale pour la restauration gastronomique » n'est plus affiché). Comptes existants : `foodCostCible` enregistré inchangé (pas de migration). Provenance des valeurs (selon Claude, non vérifiable dans le code) : Gastro, Brasserie et Fast-food s'appuient sur des sources publiques (Hayot, Keobiz) ; Traiteur et Hôtel sont des estimations de Claude, non sourcées.
  - ONBOARD-8 (`dff68d3`, 2026-11-06) : onboarding à 6 écrans avec le nouvel écran 3 (food cost cible et TVA de vente) ; réponses obligatoires côté client ; `PUT /api/auth/profil` valide `tva` et l'enregistre seulement dans `parametres`.
  - ONBOARD-9 (`8a75612`, 2026-11-07) : bouton « ← Retour » sur les écrans 2 à 5.
  - PARAM-PROFIL-1 (`497d3b8`, 2026-11-07) : après l'enregistrement réussi d'un nom non vide, Paramètres émet l'événement `profil_modifie` ; `App.jsx` l'écoute et met à jour l'état `user` et le `user` du `localStorage` : le nom en bas du menu change tout de suite. Type d'établissement modifiable dans la carte « Établissement » (liste des six types de l'onboarding, option « Choisir… » si le type est vide ou inconnu ; enregistrement immédiat par `PUT /api/auth/profil`, ancienne valeur remise en cas d'échec ; la cible n'est pas modifiée ; aucune validation côté serveur).
  - ONBOARD-10 (`4c49b6e`, 2026-11-08) : question « Comment gérez-vous vos fiches techniques aujourd'hui ? » à l'écran 4 (`users.gestionFiches`, `users.gestionFichesAutre`, validés par `PUT /api/auth/profil`) ; bloc « Profil onboarding » du CRM complété (voir « CRM Admin »).
  - TOUR-TEXTE-1 (`ca1972f`, 2026-11-08) : texte de l'étape 1 de la visite (Paramètres) : « Commencez ici : vérifiez votre food cost cible et votre TVA. Tout se calcule automatiquement à partir de ces valeurs. »
  - PRIX-HT-TTC-2 (`01d6ea8`, 2026-11-08) : prix suggérés libellés HT ou TTC, et plus de prix placé par l'application à l'ajout d'une fiche à une carte ; détail dans « Conventions de calcul ».
  - PRIX-APPLIQUER-1 (`ac91a6e`, 2026-11-08) : « Appliquer » (rapport d'impact d'une facture, `Ingredients.jsx`) passe par `api.recettes.updatePrix` (`PUT /recettes/:id/prix`) : il met à jour le prix de la fiche et celui du plat dans toutes les cartes qui la contiennent (avant : `api.recettes.update`, fiche seule).
- **Décisions de Seb (consignées le 2026-11-06)** : dans les textes de la visite, le mot « IA » apparaît au maximum 2 fois (conservé aux étapes Ingrédients et Fiches Techniques, retiré à l'étape Nouvelle fiche) ; plus de « — » dans les textes de la visite (jugé « langage IA, pas humain ») ; logo de la visite : le favicon (trèfle seul).
- **Décisions de Seb du 2026-11-06 (suite)** : les 7 étapes de la visite sont conservées ; mascotte chef validée ; action « Supprimer les exemples » abandonnée ; infobulles « ? » au toucher traitées avec le responsive, qui se fera à la toute fin ; ING-AUTO-1b abandonné (origine inconnue, sans description, probablement couvert par ING-FICHE-1b ; à rouvrir seulement si Seb retrouve un cas concret).
- **Décisions de Seb du 2026-11-06 au 2026-11-08** : TVA de vente et food cost cible choisis dès l'onboarding, avec des valeurs proposées selon le type ; toutes les réponses de l'onboarding obligatoires ; l'onboarding sert aussi à connaître l'avatar client, et toutes ses réponses doivent apparaître dans le CRM ; indicateur de Paramètres indulgent (référence du type + 1 point, pas d'orange pour 1 % d'écart) ; texte de la TVA de l'onboarding centré sur « vos ventes », sans mention des achats ; bouton Retour dans l'onboarding ; type et nom de l'établissement modifiables dans Paramètres ; HOOKS-1 laissé tel quel ; c'est le chef qui fixe son prix de vente, CloverIA ne fait que le suggérer à partir du food cost cible.
- **Recommandations de Claude, non décidées par Seb** : mascotte chef dans la visite, à placer au moment de la réécriture du contenu de la visite (pas avant), au buste, environ 56 à 64 px à côté des titres et plus grande sur l'accueil, en PNG transparent d'environ 200 px de large et moins de 60 Ko ; Seb doit fournir le fichier ; le trèfle épinglé sur la veste doit rester visible (charte). Les « — » ailleurs dans l'application : 225 occurrences dans `client/src` (comptées le 2026-11-05), mélange de textes affichés, de commentaires de code et de « — » utilisés comme valeur vide dans des tableaux ; pages CGU et Politique de confidentialité : 44 au total, à ne pas modifier sans raison ; si Seb le souhaite, faire d'abord une lecture qui ne retient que les textes visibles par un client. [Mis à jour le 2026-11-06 : mascotte validée par Seb et posée par ONBOARD-6 (`1309760`), en WebP.]

### Pack démarrage exemple
Proposé à l'écran 5 de l'onboarding (sur 6 depuis ONBOARD-8), avec les libellés « Commencer avec un exemple » et « Créer avec mes propres données ».  
Si accepté, injecte via `POST /api/onboarding/inject-example` :
- 15 ingrédients (`server/data/example_pack.json`)
- 3 fiches techniques
- 2 sous-recettes
- 1 carte
- 3 éléments d'agenda

Les ingrédients, sous-recettes, fiches et la carte injectés ont `_source: 'example'` pour être exclus des compteurs CRM et des critères d'activation ; les 3 éléments d'agenda ne l'ont pas (`server/routes/onboarding.js` l.92-107, précisé le 2026-11-05, voir (oooooo)).  
Choix mémorisé dans `user.examplePackChoice` (`'example'` ou `'blank'`).

### Abonnement Stripe
- Essai gratuit 14 jours dès l'inscription (sans carte bancaire)
- Abonnement mensuel 39 €/mois sans engagement, via Stripe Checkout
- Page `/abonnement` (paywall) affichée automatiquement après expiration de l'essai (event `trial_expired` dispatché par `api.js` sur réponse 403)
- Pendant l'essai, `/abonnement` affiche le titre « Votre essai gratuit est en cours » et prévient que le paiement est débité immédiatement (ABO-TEXTE-1, `f6c9ff2`).
- Garde contre le double abonnement : `create-checkout-session` refuse un compte lifetime ou un compte dont l'abonnement Stripe est encore vivant (DOUBLE-ABO-2, `b88cf0d`) ; `/abonnement` masque le bouton « S'abonner » pour un compte actif et la carte de prix pour un compte lifetime (DOUBLE-ABO-3, `2d24b6c`). Voir (yy).
- Page `/abonnement-confirme` (succès post-paiement)
- Webhook Stripe gère activation/désactivation du compte
- Champ `trialEndDate` + `subscriptionStatus` sur le document `users`
- `subscriptionStatus: 'lifetime'` → accès permanent, jamais bloqué par `checkAccess`
- Portail client Stripe réglé sur « annuler à la fin de la période de facturation » (déclaré par Seb le 2026-10-15 ; en mode réel, le test du 2026-10-09 a montré une annulation programmée à la fin de la période depuis le portail)
- La suppression de compte annule l'abonnement immédiatement, sans remboursement au prorata (CGU art. 5) — testé de bout en bout sur un vrai abonnement payant le 2026-10-20 (voir « Test réel de bout en bout (2026-10-20) »)

### Documents
- Archive des factures fournisseurs uploadées (JPEG/PNG/PDF)
- Lié au scan facture de la page Ingrédients
- Les trois collections `documents_*` stockent le fichier original complet en base64 dans MongoDB ; supprimables par l'utilisateur depuis l'écran Documents ; effacés avec le compte

### Landing page
- Fichier HTML statique dans `landing/index.html`, repo séparé `cloveria-landing`
- Déployée sur `cloveria-pro.fr` (Vercel)
- Sections : Hero, Reassurance, Features (4 blocs alternés), How it works, Pricing, FAQ, Footer
- Lightbox images, FAQ accordion, fade-up animations

### SEO (À vérifier — non confirmé depuis le code)
- Bing Webmaster Tools : vérifié
- `sitemap.xml` : présent
- `robots.txt` : présent
- IndexNow : configuré
- Google Search Console : en attente validation DNS
- Meta tags optimisés sur la landing

### Légal & Conformité RGPD
- **CGU** : 13 articles (Objet → Droit applicable), date « octobre 2026 », accessible sans login sur `/cgu` — mises à jour (`b17186d`) : nouvel article 12 « Données personnelles et sous-traitance », ancien article 12 devenu article 13
- **Politique de confidentialité** : 11 sections RGPD, données obligatoires/facultatives labellisées, sous-traitants, transferts hors UE, cookies, droits exercice — accessible sans login sur `/politique-confidentialite` — alignée sur le comportement réel (P1 `5123e67`, P1b `4e12663`). Sa section 1 (« édité à titre individuel ») n'est pas modifiée, en attente du SIRET
- **Mentions légales** : NON réécrites, en attente du SIRET
- Case à cocher CGU obligatoire à l'inscription, vérifiée côté serveur depuis CGU-2 (voir « Authentification »)
- Liens CGU/Politique dans : Login, Register, Abonnement, Aide, footer landing

### Autres fonctionnalités
- **Duplication de fiche technique** : depuis la liste Recettes
- **Scan caméra mobile** : capture photo facture directement depuis l'appareil photo du téléphone
- **Responsive mobile** : `useWindowWidth` hook, `isMobile` dans toutes les pages, sidebar hamburger. Détail du chantier responsive : voir « Responsive téléphone et tablette » (2026-11-10).
- **Page Aide** : FAQ, raccourcis vers sections principales, product tour, documents légaux

### IA — qualité des prompts
- **Temps de cuisson** : calculés analytiquement ingrédient par ingrédient. Si aucun ingrédient n'est soumis à chaleur directe, `tempsCuisson = 0`.
- **description_commerciale** : ton naturel d'ami qui recommande, 2-3 phrases, goûts/textures. Mots bannis : sublimé, nappé, réalisé, élaboré, déglacer, thermoplongeur, bain-marie, blanchir, monter, infuser, chiffonnade + températures + temps de cuisson.

### Interface
- Sidebar fixe desktop (224px), hamburger mobile avec overlay
- Responsive : < 768px mobile, 768-1024px tablet, > 1024px desktop
- Police : Inter partout, forcée par `index.css` (`* { font-family: 'Inter', … !important }`), sauf le nom de recette de la fiche (attribut `data-font-playfair`), en Playfair Display ; les `fontFamily` écrits dans le code sont ignorés (voir (wwwww))
- Couleurs : vert `#2D6A4F`, or `#C9A84C`, fond `#F8F6F1`, texte `#1C2B1E`

### Responsive téléphone et tablette (chantier RESP, documenté le 2026-11-10)
- **Méthode** : un sprint = une page ou un bloc, un seul fichier, correctifs conditionnels au seuil, rendu inchangé au-dessus. Pour chaque sprint : lecture d'abord, diff brut relu ligne par ligne, script de comparaison Node (évaluation avec l'indicateur de téléphone ou de tablette à faux, résultat identique à HEAD), build Vite, commit puis push séparés, test sur le vrai téléphone de Seb (référence) et en émulation Chrome. Aucun test automatique dans le dépôt.
- **Seuils** : moins de 768 px téléphone, 768 à 1023 px tablette, 1024 px et plus ordinateur. Chaque composant lit `useWindowWidth()` (lecture de `window.innerWidth` au montage et à chaque `resize`) et calcule son propre `isMobile = width < 768`. Exception : `VueCarte` (`Cartes.jsx`) a `isMobile = width < 900` (laissé tel quel) et un `isPhone = width < 768` ajouté pour les correctifs de téléphone. `isTablet` existe dans `App.jsx` (l.78) mais n'est utilisé par aucune page, sauf `ResultatsView` (`MenuEngineering.jsx`) qui a son propre `isTablet` depuis RESP-11b. Le hook partagé n'a pas été modifié.
- **Constat important (zoom arrière du navigateur)** : sur Chrome Android, une page plus large que l'écran fait dézoomer le navigateur ; `window.innerWidth` dépasse alors 768 et l'application passe en affichage ordinateur (menu latéral, colonnes écrasées). L'émulation Chrome ne reproduit jamais ce phénomène : seul le vrai téléphone le montre. Cas observé : en tournant le téléphone de paysage (environ 800 px, plage tablette) vers portrait sur Menu Engineering, la page restait en affichage ordinateur. Cause trouvée par l'audit RESP-11a : la matrice 2×2 de la vue Résultats (grille `1fr 1fr`, noms de plats en `nowrap`) pouvait élargir la page dans la plage 768 à 1023 px. Corrigé par RESP-11b ; rotation testée et confirmée par Seb sur son téléphone.
- **Techniques utilisées** : `{isMobile ? (version téléphone) : ( bloc existant non réindenté )}` ; styles conditionnels `...(isMobile ? { propriété: valeur } : {})` ; `flex: isMobile ? '1 1 100%' : 1` ; `minmax(0, 1fr)` et `minWidth: 0` pour que les noms longs soient coupés au lieu d'élargir une colonne ; CSS local à la page quand nécessaire ; `CadreTableau` (`isMobile ? 'div' : Fragment`) pour donner un cadre à défilement horizontal à un tableau sur téléphone sans changer le DOM sur ordinateur (RESP-7k) ; `touchAction: 'none'` sur les poignées de glisser-déposer de dnd-kit ; `alignSelf: 'stretch'` pour empêcher un enfant de flex en colonne de se rétrécir ; `gridColumn: '1 / -1'` pour étendre un élément sur toutes les colonnes ; zones tactiles d'au moins 36 px sur téléphone (`minHeight`, `minWidth`). Un `<Link>` enfant direct d'un flex prend déjà le `minHeight` sans `display` supplémentaire.
- **Commits RESP** :
  - `a3cf109` — RESP-1 : retour à la ligne des onglets et largeur maximale des menus (Documents, Menu Engineering)
  - `994c939` — RESP-2 : en-tête de la fiche et donut sur téléphone (FicheTechnique)
  - `a811181` — RESP-3 : liste des fiches en cartes sur téléphone (Recettes)
  - `9129af6` — RESP-4a : ingrédients de la fiche en cartes sur téléphone, en lecture (FicheTechnique)
  - `19afd6f` — RESP-5b : NouvelleRecette sur téléphone, champs en border-box et grille 2 colonnes
  - `90b74bb` — RESP-5c : NouvelleRecette sur téléphone, ingrédients en cartes
  - `67de7d1` — RESP-6b : Documents sur téléphone, nom du document en pleine largeur
  - `10e22ed` — RESP-6d : Menu Engineering sur téléphone, matrice en une colonne
  - `37c2bb3` — RESP-6e : Menu Engineering sur téléphone, analyse détaillée en cartes
  - `c312cbf` — RESP-6c : Sous-recettes sur téléphone, formulaire en cartes
  - `87e4a20` — RESP-6f : Sous-recettes sur téléphone, liste en cartes, en-tête et alignement du formulaire
  - `43db0e3` — RESP-7b : Ingrédients, tableau d'impact après import défilant sur téléphone
  - `8952e03` — RESP-7i : Ingrédients, comparaison fournisseurs sur téléphone (en-tête et tableaux)
  - `5c95e08` — RESP-7h : Ingrédients, fenêtre Historique sur téléphone (boutons, lignes d'impact)
  - `3115489` — RESP-7k : Ingrédients, tableau de l'historique défilant seul sur téléphone
  - `d113257` — RESP-8b : Cartes, en-tête de la vue d'une carte sur téléphone
  - `a1b350b` — RESP-8c : Cartes, panneau des fiches techniques non collé sur téléphone
  - `e4ad262` — RESP-8e : Cartes, en-tête de l'éditeur sur téléphone
  - `0afa452` — RESP-8d : Cartes, ligne d'un plat de l'éditeur sur téléphone
  - `7ef6d12` — RESP-8i : Cartes, glisser-déposer au toucher (poignées)
  - `d078b77` — RESP-8f : Cartes, ligne d'un plat dans la vue d'une carte sur téléphone
  - `2dfa9cb` — RESP-8g : Cartes, zones tactiles des petits boutons sur téléphone
  - `ba36b14` — RESP-10 : Organisation, calendrier en pleine largeur et texte adapté sur téléphone
  - `0ee84fd` — RESP-9 : Fiche technique, zones tactiles du × de carte et de « ← Retour » sur téléphone
  - `587b4aa` — RESP-9b : Fiche technique, boutons « − » et « + » des couverts sur téléphone
  - `5322b35` — RESP-11b : Menu Engineering, matrice 2×2 qui ne déborde plus en tablette
- **Validés par Seb sur son téléphone** (d'après la conversation de travail) : RESP-6c, 6f, 7i, 7h, 7k, 8b, 8c, 8e, 8d, 8i, 8f, 8g, 9, 9b, 10, 11b. Le statut de test des sprints antérieurs (RESP-5b, 5c, 6b, 6d, 6e et avant) n'est pas consigné ici. Captures téléphone relues sans sprint nécessaire : Dashboard, Paramètres, liste des fiches.
- **Poussé mais non testé** : RESP-7b (`43db0e3`, Ingrédients) : il faut importer une vraie facture pour le tester.
- **Non faits** : RESP-8h (Cartes) ; RESP-7j (résultats d'import de facture, impossible à tester sans facture réelle) ; RESP-11c (graphiques de Menu Engineering en une colonne en tablette, optionnel) ; RESP-11d (Menu Engineering, tablette, choix de design) ; tableau principal d'Ingrédients en cartes sur téléphone (environ 5 sprints) ; aucun audit tablette des autres pages sans défaut constaté.
- **Décisions en attente de Seb** : RESP-4b (la fiche en mode modification sur téléphone) ; visite guidée / onboarding sur téléphone ; ordre du panneau « Fiches techniques » dans l'éditeur de carte (il précède les sections sur téléphone) ; confirmation avant retrait d'un plat (✕) dans l'éditeur de carte et avant retrait d'une fiche d'une carte depuis son badge (× de la fiche) : ces retraits enregistrent tout de suite, sans confirmation.
- **Hors périmètre, signalé et non corrigé** : champs de saisie à moins de 16 px (zoom automatique d'iOS au focus) ; pas de `box-sizing: border-box` global ; toasts fixés en bas à droite ; infobulles `title` invisibles au toucher ; ligne « Axe vertical » de Menu Engineering affichée sur téléphone ; bouton flottant « + Ajouter » d'Ingrédients qui peut recouvrir des lignes ; Organisation : la liste des éléments pourrait être étroite sur téléphone si tous les éléments sont courts (non vérifié) ; points produit à rapprocher des points déjà ouverts : seuils de `fcColor` (`<` contre `<=`), import absent de la pile d'annulation, « 1 sections » sans accord, `exportAllergenesB` jamais appelé, `onAutoSave` inutilisé dans `VueCarte`, accents dans les comparaisons contre les filtres, remontage de l'éditeur (`editKey`) après sauvegarde automatique, nom de la carte perdu avec « ← Retour » sans avertissement, noms de section en double, « Il y a 52sem », recommandations citant des chiffres sans source, description enregistrée sans indication visuelle.
- **Limites connues** : le code téléphone et le code ordinateur sont dupliqués dans plusieurs pages (deux versions à garder cohérentes) ; le rendu n'est vérifié que sur le téléphone de Seb et en émulation ; les tablettes réelles n'ont pas été testées.

---

## Conventions de calcul

```
coutIng(ing) = ing.quantite × CONVERSIONS[ing.unite] × ing.prixUnitaire
  masse  : prixUnitaire en €/kg  — g=0.001, kg=1
  volume : prixUnitaire en €/L   — ml=0.001, cl=0.01, L=1
  pièce  : prixUnitaire en €/pièce — facteur=1

coutPortionHT(r)  = Σ coutIng(i) / r.portions
coutPortionTTC(r) = Σ (coutIng(i) × (1 + ing.tva/100)) / r.portions   (toujours exportée, n'entre plus dans le food cost)

prixVenteHT(prixVenteTTC, tva)         = prixVenteTTC / (1 + tva/100)            tva = parametres.tva (TVA de vente)
foodCostHT(coutPortionHT, pvTTC, tva)  = coutPortionHT / prixVenteHT × 100       (null si pvTTC ≤ 0)
foodCostRecetteHT(r, tva)              = foodCostHT(coutPortionHT(r), r.prixVentePratiqueTTC, tva)

Menu Engineering (recalculerLigneMargeHT) :
  margeUnitaire = prixVenteHT(ligne.prixVente, tva) − ligne.coutMat      (prixVente TTC, coutMat HT)
  margeTotal    = margeUnitaire × ligne.quantite
  si prixVente est un nombre ≤ 0 : margeUnitaire = null, margeTotal = null, sansPrix = true      (MENU-ENG-2b, eac1685)

prixSuggereTTC = coutPortionHT / (foodCostCible/100) × (1 + tva/100)
```

- **Food cost** (FOODCOST-1 `1656c34`, FOODCOST-2 `b1cda8f`) : coût matière HT par portion ÷ prix de vente HT × 100, avec prix de vente HT = `prixVentePratiqueTTC / (1 + parametres.tva/100)`. `parametres.tva` est la TVA de vente : défaut 10, options 10 / 20 / 5,5, un seul taux par compte. Fonctions dans `client/src/utils.js` : `prixVenteHT`, `foodCostHT`, `foodCostRecetteHT` ; `foodCostPct` et `calculerFoodCost` ont été supprimées ; `coutPortionTTC` et `coutIngTTC` restent exportées.
- Utilisé sur : fiche (écran et PDF), Recettes, Dashboard, Cartes, historique de prix d'un ingrédient (qui ignore le rendement). La TVA des achats (champ `tva` des ingrédients) n'influence pas le food cost. Le PDF de la fiche utilise `prixVentePratiqueTTC`.
- **Marge du Menu Engineering** (MENU-ENG-1b, `0de8755`) : même conversion en HT que le food cost (`prixVenteHT` avec `parametres.tva`) ; détail dans « Menu Engineering ».
- **Statuts de rentabilité** (CARTE-SEUILS-1 `b1e2e20`, STATUT-LABELS-1 `a0c42be`) : vocabulaire unique « Rentable / Acceptable / À retravailler » sur la fiche, Recettes, le Dashboard et les Cartes ; la carte ajoute « Excellent » sous cible − 5. Seuils : < cible ; < cible + 5 ; au-delà (cible = `parametres.foodCostCible`). Les comparateurs diffèrent aux bornes exactes : voir (vvv). La tuile du Dashboard « Fiches au-dessus de la cible » (TEXTES-1 `4717652`) compte les fiches avec fc > cible, donc aussi les « Acceptable ». Dans Paramètres, `getIndicator` (`TYPE_FC`, `FC_GENERIQUE`, depuis FC-COHERENCE-1) juge la cible choisie, pas un plat.
- **Prix de vente suggéré** (PRIX-HT-TTC-2 `01d6ea8`) : HT = coût portion HT ÷ (cible / 100) ; TTC = HT × (1 + TVA de vente / 100). Libellés : fiche « Prix de vente suggéré HT (objectif X%) » et « Prix de vente suggéré TTC (TVA X%) » ; PDF « PV suggéré HT » et « PV suggéré TTC (X%) » ; Paramètres « Prix de vente HT suggéré = Coût matière ÷ 0,3 » (diviseur selon la cible, virgule française), avec l'exemple « coût matière 4,50 € par portion → prix suggéré 15,00 € HT (16,50 € TTC avec votre TVA) » pour 30 % et 10 % ; rapport d'impact d'une facture : colonnes « PV actuel TTC » et « PV suggéré TTC » (calcul direct en TTC, `Ingredients.jsx`). La fonction `prixSuggereTTC` de `utils.js` n'est appelée nulle part. Le prix de vente saisi (fiche, carte) est TTC.
- **Ajout d'une fiche à une carte** (PRIX-HT-TTC-2) : décision de Seb, le chef fixe son prix ; prix repris de `prixVentePratiqueTTC`, sinon de l'ancien `prixVente`, sinon 0 (`FicheTechnique.jsx` `ajouterACarte`, `Cartes.jsx` `addToSection` ; plus de repli `coût ÷ 0,30`). Un plat à 0 n'a pas de food cost, compte dans les « incomplets », n'a pas de prix imprimé, et son champ prix est vide dans la vue et dans l'éditeur de carte.
- **Paramètres** (PARAM-TVA-1 `7eb5812`) : section « TVA sur vos ventes », options « 10 % — Repas et plats consommés sur place ou immédiatement », « 20 % — Boissons alcoolisées », « 5,5 % — Produits alimentaires conditionnés pour une consommation différée », et une ligne d'aide (en cas de doute, le comptable ; la TVA des achats ne change pas le food cost). [Mis à jour le 2026-11-08 : la TVA est aussi choisie à l'onboarding (ONBOARD-8) ; la carte « Établissement » a un champ « Type d'établissement » (PARAM-PROFIL-1) ; indicateur de la cible décrit dans FC-COHERENCE-1 (« Onboarding & Product Tour »).]

---

## Patterns techniques importants

### MongoDB — règles absolues
```js
const PROJ = { projection: { _id: 0 } };     // toujours exclure _id
await col.insertOne(item); delete item._id;   // supprimer avant de renvoyer
await col.replaceOne({ id, user_id }, doc);   // PUT = replaceOne, jamais updateOne
const db = await getDb();                     // singleton Promise, réutilisé
```

### Isolation des données
```js
// Données privées
db.collection('recettes').find({ user_id: req.userId })

// Ingrédients : isolation stricte, aucun repli sur un autre compte
db.collection('ingredients').find({ user_id: req.userId })
```

> **Décision prise le 2026-10-08 (Seb)** : isolation stricte, aucun repli sur le compte demo (Sprint S4, commit `61fc55e`). `GET /api/ingredients` (`server/routes/ingredients.js`) était déjà strict sur `{ user_id: req.userId }` avant ce sprint ; `recettes.js`, `sous_recettes.js` et `ia.js`, qui utilisaient un repli `$or` avec `user_id: 'demo'`, filtrent désormais eux aussi strictement sur `{ user_id: req.userId }`. Le compte demo lui-même reste inchangé : son `user_id` vaut `'demo'`, donc ce filtre continue de lui renvoyer ses propres données.

### Saisie des nombres et affichage des quantités
- `client/src/components/DecimalInput.jsx` et `parseDecimal` (`client/src/utils.js`) (DECIMAL-1 `5a526a8`, DECIMAL-2 `e9d996a`) : champ texte `inputMode="decimal"` ; accepte la virgule et le point et retire les espaces (collage de « 1 234,5 ») ; ne réécrit jamais le texte pendant le focus ; `onValueChange(nombre | null)` à chaque frappe valide, `onBlur(nombre | null)` à la sortie du champ.
- Champs migrés : quantité, prix de ligne et prix de vente pratiqué de la fiche ; prix du catalogue (édition et ajout) ; sous-recettes (quantité, prix, quantité produite) ; nouvelle recette (quantité, prix) ; import de facture (quantité, prix) ; rendement (vide ou < 1 → 100, plafonné à 100) ; prix de vente des plats dans les cartes (CARTE-PRIX-1).
- Restent en `type="number"` : portions, couverts et temps de `FicheTechnique.jsx` et `NouvelleRecette.jsx` (conversion à chaque frappe) et de `ImportFicheModal.jsx` (valeur gardée telle quelle pendant la frappe) ; MenuEngineering (quantités, PV ; conversion à chaque frappe).
- `formatQuantite` (`utils.js`, QTE-FORMAT-1 `96b6950`) : quantités affichées jusqu'à 3 décimales sans zéros inutiles (2 chiffres significatifs si l'arrondi donnerait 0), sur la fiche (lecture) et dans le PDF.

### Sync prix bidirectionnelle — règle impérative
`PUT /api/recettes/:id/prix` est le seul point d'entrée pour modifier `prixVentePratiqueTTC`.  
Il met à jour la recette ET parcourt toutes les cartes de l'utilisateur pour y synchroniser `prixVente`.  
Ne jamais modifier `prixVentePratiqueTTC` via `PUT /api/recettes/:id` seul si on veut la propagation aux cartes.

### Auto-save debounced (référence historique)
Ce schéma n'est plus utilisé par VueCarte depuis CARTE-PRIX-1 (`d57fbe8`), et le paramètre `debounce` de `setFormAndSave` (EditeurCarte) n'a plus d'appelant. Extrait conservé pour référence :
```js
clearTimeout(timerRef.current);
timerRef.current = setTimeout(() => {
  api.cartes.update(id, data).then(saved => callback?.(saved));
}, 500);
```

### editKey — forcer le remontage d'EditeurCarte
`editKey` est un compteur incrémenté dans `Cartes.jsx` par `handleAutoSave` quand `remonter` vaut `true` (valeur par défaut), c'est-à-dire après chaque enregistrement automatique de l'éditeur (`setFormAndSave`). Il n'est plus incrémenté après l'enregistrement d'un prix de plat ni par VueCarte, qui n'appelle plus `onAutoSave`.  
Il est passé en `key` à `<EditeurCarte key={...}>` pour forcer son remontage et resynchroniser les sections locales.

### checkAccess — middleware d'accès
Appliqué sur toutes les routes protégées sauf `/auth/*` et `/stripe/*`.  
Ordre des vérifications : compte introuvable, supprimé ou désactivé → `403 account_disabled` | `trialStartDate` absent → accès libre (anciens comptes) | `betaAccess` | `active` | `lifetime` | `past_due` avec `pastDueSince` de moins de 7 jours (`delaiDeGraceActif`, Sprint S2d) | `trial` non expiré → sinon 403 `trial_expired`.

### SAFE_PROJECTION (admin)
```js
const SAFE_PROJECTION = {
  projection: { _id: 0, password_hash: 0, emailVerificationToken: 0,
    emailVerificationExpiry: 0, emailVerificationSentAt: 0,
    stripeCustomerId: 0, stripeSubscriptionId: 0 }
};
```
Les champs sensibles ne sont jamais renvoyés par les routes admin.

### driver.js 1.4.0 (visite guidée)
- La feuille de style contient `:not(body):has(>.driver-active-element){overflow:hidden!important}` : le parent direct de l'élément mis en avant perd sa hauteur minimale automatique et peut être coupé ; pour un élément flex il faut une base `auto` et `flexShrink: 0` (et non `flex: 1`, dont la base est 0).
- Un `showProgress: false` d'étape est remplacé par le `showProgress` global s'il est vrai.

### Pages publiques et hooks d'App.jsx (HOOKS-1)
- Ne jamais ajouter un lien interne sans `target="_blank"` vers `/cgu`, `/politique-confidentialite`, `/mentions-legales` ou `/admin` depuis l'application ou la connexion : `App.jsx` appelle six hooks après les `return` de ces pages (cinq jusqu'à PARAM-PROFIL-1, `497d3b8`), et un passage page publique ↔ application dans le même document ferait lever à React l'erreur « Rendered more hooks than during the previous render ».
- Si on touche un jour à ces pages, séparer `App` en deux composants (tri des pages publiques, puis application).

### Environnement — aucun environnement local isolé
`client/src/api.js` pointe en dur vers le backend de production (`https://cloveria-fichetech.onrender.com/api`) — `VITE_API_URL` est défini dans `vite.config.js` mais jamais utilisé dans `api.js`. Démarrer le serveur en local avec le `.env` actuel écrit directement dans la base de production dès `getDb()` (seed conditionnel, `createIndex` sur `users`, migration `ventes_imports`, reset du compte démo) — avant même toute requête API. **Il n'existe aujourd'hui aucun environnement local isolé pour ce projet.**

---

## Performance & maintenance

### Optimisations appliquées
- **Code splitting Vite** (2026-05-27) : 5 chunks séparés (`vendor-react`, `vendor-charts`, `vendor-dnd`, `vendor-pdf`, `vendor-tour`). Gain estimé : -30 à -50% sur le bundle initial chargé au premier accès.
- **`updateLastSeen` optimisé** (2026-05-27) : 1 seule opération MongoDB (`updateOne` avec filtre temporel) au lieu de `findOne` + `updateOne` conditionnelle.
- **`console.log` debug supprimés** (2026-05-27) : `FicheTechnique.jsx` (render + data dump), `relances.js` (startup + envois verbeux), `ia.js` (log clé API sur chaque appel), `verification.js` (logs envoi).
- **`trialEndDate` corrigé** (2026-05-27) : `sendTrialEmails()` utilisait `user.trialEndsAt` (champ inexistant) → corrigé en `user.trialEndDate`. Les relances essai étaient silencieusement désactivées.
- **Lazy loading React pages** (Sprint 2) : `React.lazy()` + `Suspense` sur les pages lourdes (MenuEngineering, Ingredients, FicheTechnique, Cartes). Implémenté dans `App.jsx`.
- **Index MongoDB sur `users.id`** (Sprint 1) : index créé sur Atlas — `checkAccess` et `updateLastSeen` font un lookup par `id` sur chaque requête. Plus de full scan.

### Recommandations non appliquées
- ~~**CORS** : vérifier que `CORS_ORIGIN` est défini sur Render (sinon `*` en production).~~ confirmé par Seb le 2026-10-01 (voir « À vérifier, non confirmé »)

---

## Audit de pré-lancement (2026-10-08)

### Corrigé
- **S1** (`e3eb40e`) : la route `DELETE /api/auth/delete-test-account` (publique, sans jeton) a été supprimée. Dans les `POST /` de `recettes.js`, `ingredients.js`, `cartes.js`, `sous_recettes.js`, `id` et `user_id` sont désormais placés **après** `...req.body`, pour qu'un corps de requête ne puisse plus les écraser (ex. imposer `user_id: 'demo'`). Le corps de la requête est toujours spreadé en entier — des champs parasites non attendus restent possibles, hors scope de ce correctif.
- **S2a** (`b9bd046`) : le webhook Stripe est monté avec `express.raw({ type: 'application/json' })` **avant** `express.json()` global (le corps brut est désormais disponible pour la vérification de signature). Si `STRIPE_WEBHOOK_SECRET` est absent, la route répond `500 { error: 'Webhook non configuré' }` au lieu de faire confiance à un corps non vérifié. Un `console.error` a été ajouté quand un événement valide ne trouve aucun utilisateur correspondant. Vérifié par un test de signature invalide (→ 400) et de secret absent (→ 500), puis par le test réel du 2026-10-09 : livraisons en 200, le secret configuré sur Render correspond à celui de Stripe.
- **S3** (`7fd5c94`) : la bibliothèque `xlsx` (vulnérabilité élevée sans correctif disponible) a été supprimée ; l'import `.xlsx`/`.xls` dans `POST /api/ia/analyser-ventes` est désactivé. CSV, PDF et images restent acceptés. Les textes de `MenuEngineering.jsx` (formats acceptés, message d'erreur) ont été mis à jour en conséquence. `npm audit` côté serveur : 8 → 7 vulnérabilités. **Reste ouvert** : un fichier rejeté par `multer` (ex. `.xlsx` envoyé malgré tout) renvoie une erreur `500` faute de middleware d'erreur dédié — le client bloque déjà ces fichiers avant l'envoi, donc sans impact pour un usage normal de l'interface — [corrigé par S8, 056b95e : le middleware d'erreurs renvoie désormais 400 avec un message clair].
- **S4** (`61fc55e`) : suppression du repli `demo` à 4 endroits : `ia.js` (`matchIngredientPrice`), `recettes.js` (`syncIngredientsToBase` et `chargerCatalogue`), `sous_recettes.js` (`enrichIngredients`). Isolation stricte sur `{ user_id: req.userId }` pour la résolution des prix d'ingrédients. **Effets connus** : les prix déjà enregistrés dans les lignes de fiches restent affichés mais ne suivent plus le catalogue demo ; les nouvelles fiches créées par IA affichent `0` / `⚠️ Prix manquant` pour un ingrédient absent du catalogue de l'utilisateur ; `syncIngredientsToBase` peut créer une entrée à prix `0` dupliquant un nom qui n'existait que côté demo. **À vérifier, non confirmé** : une sous-recette dont un ingrédient n'existe plus que dans le catalogue `demo` pourrait voir son prix tomber à `0` si une entrée à prix `0` est créée dans le catalogue de l'utilisateur (la règle « le catalogue écrase toujours » des sous-recettes).
- **S5** (`d640173`) : `aliases.js` filtre désormais `GET /` sur `{ user_id: req.userId }` et `POST /` enregistre `user_id` dans l'upsert (`{ from, user_id }`). Les alias créés avant ce correctif, sans `user_id`, sont devenus invisibles pour tous les utilisateurs (non supprimés, toujours en base). Aucun index créé sur `aliases` ; aucune validation de longueur ajoutée.
- **S2b** (`84e4833`) : `create-checkout-session` envoie désormais `client_reference_id` et `subscription_data.metadata.userId` ; le webhook recherche l'utilisateur par cet identifiant, puis par `stripeCustomerId`, puis par e-mail (uniquement pour `checkout.session.completed`). Les 5 handlers (`checkout.session.completed`, `customer.subscription.deleted`, `customer.subscription.updated`, `invoice.payment_failed`, `invoice.payment_succeeded`) ne modifient jamais un compte `lifetime` ; garde de rejeu via `stripeLastEventAt` (comparaison stricte) ; `mapStripeSubscriptionStatus()` centralise la correspondance statut Stripe → statut interne. L'endpoint Stripe « CloverIA Webhook Live » écoute désormais ces 5 événements (réglé dans le tableau de bord le 2026-10-08).
- **S2c** (`2e85441`) : ajout de `POST /api/stripe/create-portal-session` ; section « Mon abonnement » dans `Parametres.jsx` ; lien de gestion d'abonnement dans `Abonnement.jsx` ; `GET /profil` renvoie désormais `hasStripeCustomer` et plus `stripeCustomerId`/`stripeSubscriptionId`. Portail client Stripe configuré dans le tableau de bord (factures, informations client, moyens de paiement, annulation à la fin de la période, motif de résiliation demandé, abonnements désactivés dans le portail).
- **S6** (`b3faf40`) : `buildProfilResponse()` retire désormais de `GET` et `PUT /profil` : `password_hash`, `emailVerificationToken`/`Expiry`/`SentAt`, `passwordResetToken`/`Expiry`, `stripeCustomerId`, `stripeSubscriptionId` — ces champs restent écrits en base, seule la réponse change. `PUT /profil` utilise une liste blanche (`ALLOWED`) : `subscriptionStatus`, `betaAccess`, `trialEndDate`, `emailVerified`, `email` ne sont pas modifiables par l'utilisateur via cette route.
- **S7** (`d1ba0fe`) : quota IA mensuel par utilisateur, 300 points par fenêtre (`description-commerciale` = 1, `structurer` = 2, `analyser-facture`/`fiche`/`ventes` = 3), fenêtre au format `AAAA-MM` calculée en UTC, champs `iaCallsCount` et `iaCallsWindow` sur `users`, réservation atomique avant chaque appel Anthropic, remboursement si l'appel échoue, réponse `429` avec `code: 'quota_ia_atteint'`. Aucune exception pour le compte `demo`. **La limite de 300 est une valeur de départ, à recaler avec la consommation réelle.** Un incrément de compteur peut être écrasé en cas d'écriture simultanée du document utilisateur (`PUT /profil`, webhooks Stripe) — risque faible, noté.
- **S2d** (`594c521`) : délai de grâce de 7 jours après un premier échec de paiement — champ `pastDueSince` posé dans `invoice.payment_failed` et `customer.subscription.updated` (statut `past_due`), effacé au retour à `'active'` ; `checkAccess` laisse passer un compte `past_due` pendant 7 jours (lecture seule, aucune écriture) ; `'cancelled'` reste sans délai ; e-mail de prévenance `envoyerPastDue()` (`relances.js`), envoyé une seule fois par épisode ; page `Abonnement.jsx` adaptée pour un compte avec `hasStripeCustomer`. **Limite** : le chemin du paiement échoué (`invoice.payment_failed`) et l'envoi réel de l'e-mail de délai de grâce n'ont pas été testés (le test réel du 2026-10-09 a couvert le parcours nominal).
- **S8** (`056b95e`) : `messageErreurIA()` (`ia.js`) — les erreurs Anthropic ne renvoient plus `err.message` au client, remplacées par des messages génériques avec `code: 'ia_indisponible'` ou `'ia_erreur'` ; journal préfixé `[IA][ALERTE]` pour les erreurs de configuration ou de crédit épuisé ; `try/catch` ajouté autour de `getDb()`/`reserverQuota()` dans les 5 routes IA ; délai Anthropic fixé à 90 s, `maxRetries: 0` ; middleware d'erreurs à 4 arguments ajouté en fin de pile dans `index.js` (gère `MulterError`, fichier trop volumineux, erreurs `4xx`, `500` générique) ; `process.on('unhandledRejection')` journalise sans arrêter le processus ; bouton « Mettre à jour mon moyen de paiement » (page Abonnement) harmonisé en vert pleine largeur.
- **S9** (`0c47cf9`) : `annulerAbonnementStripe()` (`stripe.js`) — lit l'abonnement, ne fait rien s'il est introuvable ou déjà `'canceled'`, sinon l'annule immédiatement ; appelée par `DELETE /api/auth/account` et `DELETE /api/admin/users/:id` avant l'archivage ; si Stripe est injoignable, la suppression est bloquée (`503`, compte intact). `checkAccess` refuse (`403 account_disabled`) un compte `deleted` ou `disabled` avant toute autre vérification (`betaAccess` et `lifetime` compris). Le webhook ignore un compte supprimé (`shouldApplyStripeEvent`). **Limite** : l'annulation d'un vrai abonnement n'était pas testée de bout en bout — testée le 2026-10-20 (voir « Test réel de bout en bout (2026-10-20) »).
- **S10** (`6823d8e`) : `server/lib/effacerUtilisateur.js` (`effacerDonneesUtilisateur`) — coupe l'accès (`deleted`/`disabled`), supprime les données de 12 collections (`recettes`, `ingredients`, `cartes`, `sous_recettes`, `aliases`, `historique_prix`, `parametres`, `agenda`, `ventes_imports`, `documents_ventes`, `documents_fiches`, `documents_factures`) puis le document `users` en dernier (l'adresse e-mail est libérée) ; relançable sans erreur ; en cas d'échec, `503` et le compte reste. `checkAccess` refuse désormais un compte introuvable (`403 account_disabled`). Seule `DELETE /api/auth/account` utilise cet effacement. Testé le 2026-10-12 sur un compte de test : compte et données absents, réinscription avec la même adresse réussie. Le customer Stripe n'est pas supprimé (conservation de la facturation).
- **C1** (`6b65a09`) : `api.js` exporte `estSessionInvalide(status, body, aUnToken)` ; un `401` dont le message est « Non authentifié » ou « Token invalide ou expiré », ou un `403 account_disabled`, avec un jeton présent, vide `token` et `user` du `localStorage` et déclenche l'événement `session_invalide` ; `App.jsx` l'écoute (`handleLogout` puis `/login`). Appliqué dans `request()` et dans `analyserFiche` et `analyserVentes` (qui ne signalent que `session_invalide`, en excluant explicitement `trial_expired` — elles ne déclenchent jamais cet événement, contrairement à `request()`). `trial_expired` reste évalué en premier et inchangé dans `request()`. Testé le 2026-10-12 : jeton remplacé à la main dans le navigateur, retour à la page de connexion. **Non couvert** : les appels `fetch` directs de `Parametres.jsx` et `Ingredients.jsx`, qui ne passent pas par `api.js`.
- **C2** (`9a1868d`) : `App.jsx` — la route `/verify-email` existe maintenant aussi pour un compte connecté dont l'e-mail est vérifié et pour un compte en onboarding (avant le catch-all vers `/onboarding`) ; `handleVerified` navigue vers `/` ; ajout d'un catch-all `*` vers `/` en dernier dans la branche principale. Testé le 2026-10-12 avec demo connecté dans le même navigateur : la page de confirmation s'affiche au lieu d'un écran vide.
- **S11** (`144014d`) : `server/lib/eligibilitePurge.js` (`dateFinReference`, `joursDepuisFin`, `statutPurge` → `'exclu'`|`'attente'`|`'prevenir'`|`'effacer'`) ; champs `abonnementTermineLe` et `prevenuEffacementLe` sur `users`, posés par le webhook Stripe (`stripe.js`) ; remis à `null` au retour à `'active'` (`checkout.session.completed`, `customer.subscription.updated` mappé `'active'`, `invoice.payment_succeeded` depuis `'past_due'`). E-mail de prévenance (`envoyerPrevenanceEffacement`, `relances.js`) envoyé dans la fenêtre 45-59 jours, cron quotidien 9h00 (`index.js`) ; simulation par défaut, envoi réel seulement si `PREVENANCE_EFFACEMENT_ACTIVE === 'true'` ; limite 50 comptes par exécution ; réservation atomique de `prevenuEffacementLe` avant l'envoi.
- **S12** (`5db4b29`) : `server/lib/purgeComptes.js` (`modePurge`, `decisionPurge`, `executerPurge`), cron quotidien 10h00 (`index.js`). `PURGE_MODE` : `'reel'` uniquement si la valeur est exactement `'reel'`, `'off'` uniquement si exactement `'off'`, `'simulation'` dans tous les autres cas (y compris absente). N'efface que si `statutPurge === 'effacer'` **et** `prevenuEffacementLe` posé depuis au moins 10 jours ; relit le compte juste avant l'effacement (un réabonnement entre-temps l'épargne) ; limite 10 comptes par exécution ; journalisation en comptages uniquement.
- **S12b** (`ad6b723`) : `envoyerPrevenanceEffacement()` capture désormais le retour `{ error }` de Resend et lève `'prevenance_envoi_echoue'` si `error` est présent (le `catch` de `sendPrevenanceEffacement()` dans `index.js` remet alors `prevenuEffacementLe` à `null`).
- **S12c** (`372643c`) : texte final de l'e-mail de prévenance (sujet et corps) ; lève désormais `'prevenance_date_indisponible'` avant tout appel à Resend si `dateEffacementPrevue(user)` ne renvoie rien.
- **SEC1** (`1176ed5`) : `JWT_SECRET` obligatoire en production (`RENDER` défini ou `NODE_ENV=production`) — le serveur refuse de démarrer sans ; repli local conservé hors production. La valeur est résolue une seule fois dans `server/middleware/auth.js` et réutilisée par `server/routes/auth.js`.
- **P1** (`5123e67`) et **P1b** (`4e12663`) : Politique de confidentialité alignée sur le comportement réel (documents conservés, rétention 60 jours, sous-traitants dont Resend et Google Fonts, jeton en `localStorage`, journaux attribués aux hébergeurs) ; « documents importés » cités dans la Zone dangereuse (`Parametres.jsx`).
- **CGU** (`b17186d`) : CGU mises à jour (date « octobre 2026 », rétention 60 jours, partage limité aux sous-traitants, résultats IA à vérifier, suspension à 7 jours) ; nouvel article 12 « Données personnelles et sous-traitance » (article 28 RGPD), ancien article 12 devenu article 13.
- **E1** (`a091c2a`) : relance `post2`, « dès que vous vous abonnez » au lieu de « à tout moment ».
- **A1** (`6d90a05`) : `DELETE /api/admin/users/:id` et `/test-accounts*` annulent l'abonnement Stripe puis appellent `effacerDonneesUtilisateur` (plus d'archivage, plus de données orphelines) ; en cas d'échec Stripe ou d'effacement, rien n'est supprimé et un message d'erreur est renvoyé ; les comptes payants (`active`, `lifetime`, `past_due` ou `stripeCustomerId`) ne sont jamais supprimés par les routes comptes test.
- **A2** (`62199a5`) : un compte test = uniquement `sebastienmifsud+test<chiffres>@gmail.com` (correspondance exacte ; anciens motifs « test », « beuce », « chez » supprimés).
- **A3** (`882fc5e`) : `Admin.jsx` aligné sur le serveur (règle comptes test, message « Compte supprimé, données effacées », ligne retirée immédiatement, comptes ignorés et échecs affichés). Test réel en production le 2026-10-15 : inscription puis suppression d'un compte test, OK.
- **CGU-2** (`265e70d`) : `POST /register` exige `cguAcceptees === true` (`400`, `code: 'cgu_non_acceptees'` sinon, avant toute lecture en base) et enregistre `cguAccepteesLe` et `cguVersion`. **CGU-3** (`8647a77`) : libellé de la case « J'accepte les CGU et la Politique de confidentialité ».
- **NOTIF-1** (`6e81825`) : la notification interne de suppression (`notifierSuppressionCompte`) ne contient plus ni e-mail, ni établissement, ni id : uniquement la date et « Abonnement Stripe : oui/non » (oui si `stripeSubscriptionId` ou `stripeCustomerId`, calculé par l'appelant avant l'effacement). Sujet : « Compte supprimé — abonnement Stripe : oui/non ».
- **UNIQ-1** (`55eb82e`) : index unique sur `users.email` créé au démarrage (`server/db.js`, dans un `try/catch` : en cas d'échec le serveur démarre quand même et journalise le code d'erreur) ; `POST /register` répond `409` « Un compte existe déjà avec cet email » si l'insertion échoue avec le code `11000` (inscriptions simultanées). Vérifié le 2026-10-15 : aucun doublon dans la base réelle, index créé sans erreur au déploiement.
- **ORPHELINS-1** (`733ad85`) : script `server/scripts/purger-orphelins.js` — depuis le dossier `server` : `node scripts/purger-orphelins.js` = simulation, `--reel` = effacement ; refuse si `users` est vide ou inaccessible ; documents sans `user_id` et compte démo jamais supprimés ; connexion directe sans `getDb`. Exécuté en réel par Seb le 2026-10-15 : 310 documents orphelins supprimés (anciens comptes supprimés avant S10/A1), recomptage à 0.
- **ADMIN-4** (`97049ee`) : le bouton de suppression (🗑, `DELETE /admin/users/:id`) existe aussi sur les lignes de comptes archivés ; infobulle « Supprimer définitivement ce compte ». Les 3 comptes archivés (anciens tests de Seb) ont été supprimés par ce bouton le 2026-10-15 ; plus aucun compte archivé en base.
- **RESEND-1** (`9c167ea`) : Resend renvoie `{ data, error }` sans lever d'exception ; les envois (`relances.js`, `verification.js`, `notifications.js`) vérifient désormais `resultat.error`, journalisent seulement `error.name` et lèvent un code (`notification_envoi_echoue`, `relance_envoi_echoue`, `lifecycle_envoi_echoue`, `pastdue_envoi_echoue`, `reset_envoi_echoue`, `confirmation_envoi_echoue`) ; les crons journalisent l'échec sans e-mail et ne marquent pas la clé comme envoyée.
- **LOGS-1** (`5bce957`) : politique de journalisation du serveur — aucun e-mail, établissement, prénom, jeton, mot de passe ni `req.body` dans `console.*` ; `user.id` toléré ; erreurs journalisées par `name` et `code`/`codeName` ; le message n'est conservé, dans le gestionnaire 5xx et `unhandledRejection` (`index.js`), que pour les erreurs qui ne sont pas des erreurs MongoDB. Laissés volontairement : `db.js:48` (chemin de fichier de seed), `ia.js` (messages d'erreur Anthropic : lignes 243, 322, 384, 466, 519), `purger-orphelins.js:96` (message affiché seulement pour nos propres codes), e-mails du compte démo (`db.js:31`, `change-demo-password.js:19`).
- **PROXY-1/2/3** (`b62bcec`, `2e38ad1`, `8ba585d`) et **CLIENT-DIRECT-1** (`f6bfc8f`) : connexion et inscription appellent directement Render ; `app.set('trust proxy', 2)` (Render + Cloudflare), vérifié en production le 2026-10-19 par une route temporaire de mesure sans IP, supprimée ensuite (voir « URLs de déploiement »).
- **REGISTER-1** (`ac8a38d`) : format d'e-mail vérifié à l'inscription et limite de tentatives sur `/login` et `/register` (voir « Authentification »).

### Test réel de paiement (2026-10-09)
- Parcours testé avec un compte de test dédié (inscription, confirmation d'e-mail, onboarding), puis paiement de 39 € par Stripe Checkout en mode live.
- Résultats : le secret `STRIPE_WEBHOOK_SECRET` de Render correspond bien à celui de Stripe (livraisons en 200) ; le compte est passé à `'active'` ; la section « Mon abonnement » affichait « Abonnement CloverIA actif · 39 €/mois » ; le portail client s'ouvre, le retour vers `/parametres` fonctionne, la résiliation depuis le portail programme l'annulation à la fin de la période (« Annulation prévue 9 nov. 2026 », aucune facture supplémentaire, motif enregistré) ; le paiement a été remboursé depuis Stripe ; une annulation immédiate depuis le tableau de bord Stripe a envoyé `customer.subscription.deleted` (200), le compte est passé à `'cancelled'` (CRM), et tous les écrans sauf Paramètres renvoient vers `/abonnement` avec « Votre abonnement n'est plus actif ».
- Constat : le premier événement `checkout.session.completed` est arrivé en erreur de type délai expiré (réponse vide, aucun code HTTP) ; Stripe l'a renvoyé automatiquement 16 secondes plus tard et le renvoi a réussi (200). Cause probable, non confirmée par les journaux Render : instance gratuite en veille.
- Non couvert par ce test : le chemin du paiement échoué (`invoice.payment_failed`), l'e-mail de délai de grâce, le blocage à la date réelle de fin de période, et ce que fait la suppression d'un compte sur un abonnement Stripe (couvert depuis par le test du 2026-10-20).
- Aucun e-mail n'a été reçu par le client de test (ni reçu, ni message de CloverIA) : les interrupteurs Stripe « Paiements réussis » et « Remboursements » (Paramètres > Entreprise > Adresses e-mail de clients) étaient désactivés, et la langue par défaut des e-mails Stripe était « Anglais ». Seb a activé les deux interrupteurs le 2026-10-09 ; le passage de la langue à « Français » n'est pas confirmé.

### Test réel de bout en bout (2026-10-20)
- Mode réel (session Checkout `cs_live_`, 3D Secure, 39,00 €/mois, aucun essai appliqué côté Stripe), rapporté par Seb à partir de Stripe et de l'appli.
- Parcours : compte créé → abonnement payé → statut « actif » dans l'appli (webhook) et « Actif » dans Stripe → suppression du compte depuis « Zone dangereuse » de Paramètres → abonnement Stripe « Annulé » (immédiat), compte disparu de l'admin, e-mail interne « Compte supprimé — abonnement Stripe : oui » reçu, retour à la page de connexion → paiement remboursé manuellement dans Stripe.
- Précédent test du 2026-10-09 (mode réel, paiement 39 € avec 3D Secure, portail client, modification puis annulation de l'abonnement, remboursement manuel) : circuit paiement/portail/annulation validé (voir « Test réel de paiement (2026-10-09) »).
- Constats : les frais Stripe ne sont pas remboursés : 0,84 € de frais de traitement + 0,27 € de « Billing - Usage Fee » par paiement de 39 €, soit environ 1,11 € par test (constaté dans Stripe le 2026-10-23, tests des 2026-10-09 et 2026-10-20) ; le solde Stripe est négatif (−2,22 € après ces deux tests), la façon dont Stripe le récupère n'est pas vérifiée ; le client Stripe subsiste après la suppression du compte (historique de facturation) ; le remboursement bancaire peut prendre plusieurs jours ouvrés.

### Test réel du 2026-10-23
- Compte créé avec un alias Gmail, essai en cours : /abonnement affiche « Votre essai gratuit est en cours » avec le texte sur le débit immédiat ; paiement réel de 39 € ; retour sur /abonnement : « Votre abonnement est actif », sans bouton « S'abonner » ; Paramètres affiche un abonnement actif.
- Annulation depuis le tableau de bord Stripe, « Immédiatement » avec remboursement du dernier paiement (avoir émis automatiquement) : paiement remboursé ; /abonnement affiche « Votre abonnement n'est plus actif » avec le bouton ; clic sur « S'abonner » : arrivée sur la page de paiement Stripe (non payée) ; compte test supprimé.
- Non couvert : le refus 409 de DOUBLE-ABO-2 sur un abonnement vivant (aucun bouton ne permet de le provoquer), le paiement échoué.
- E-mail de confirmation reçu en boîte de réception Gmail.
- Rapporté par Seb à partir de Stripe et de l'appli.

### Tests automatiques et vérifications (2026-10-24)
- Le dépôt n'a aucun test automatique (client et serveur), constaté le 2026-10-24 ; le build client passe ; `node --check` passe sur les 32 fichiers serveur.
- Test manuel en ligne du 2026-10-24 après SEC-DEPS-1 : l'envoi d'une facture à l'IA (multer 2.5) fonctionne.
- Export PDF d'une fiche testé en production le 2026-10-24 après SEC-DEPS-1 (dompurify 3.4.17) : 2 pages, contenu complet. Un « undefined » apparaissait en en-tête (le nom d'établissement était absent de la collection `parametres` pour les comptes passés par l'onboarding), sans lien avec SEC-DEPS-1 : le code date du MVP (`3013e90`, 2026-05-17).
- PDF-1 (`313a05f`) : `GET /api/parametres` renvoie toujours `etablissement` (profil `users` d'abord, puis document `parametres`, puis « Mon Restaurant »), `tva` (10 par défaut) et `foodCostCible` (30 par défaut). Seul `server/routes/parametres.js` est modifié, la route PUT et les données en base sont inchangées. Test en mémoire : 9 cas. Vérifié en production sur le compte demo (nom en en-tête) et sur un compte neuf avec la fiche d'exemple de l'onboarding (nom saisi en en-tête et en pied de page, PV TTC 10 %, ni « undefined » ni « NaN »).
- Effet de bord assumé de PDF-1 : dans Paramètres, un compte qui n'a jamais choisi de TVA voit « 10 % » coché ; rien n'est écrit en base avant sa première modification du formulaire.
- Export PDF d'une carte : aucun bouton d'export visible sur la page d'une carte en production ; le code contient un export html2pdf (`Cartes.jsx`, l.200) dont le point d'entrée n'a pas été identifié ni testé.

### Reste ouvert
- Pas de `helmet` ; comparaison non constante dans le temps de `ADMIN_SECRET`. (Limite de tentatives sur `/login` et `/register` depuis REGISTER-1, `ac8a38d` ; `app.set('trust proxy', 2)` depuis PROXY-2, `2e38ad1`.) (`JWT_SECRET` : la valeur par défaut codée en dur n'est plus utilisée en production depuis SEC1, `1176ed5`.)
- Les documents base64 stockés par les routes IA n'ont pas de purge (risque vis-à-vis du quota MongoDB Atlas M0).
- Aucun index MongoDB sur `user_id` (seuls `users.id` et, depuis UNIQ-1, `users.email` sont indexés) ; le champ `photo` est renvoyé en entier dans `GET /api/recettes` (liste, pas seulement le détail), ce qui alourdit les écrans qui chargent la liste depuis que les photos s'enregistrent (PHOTO-1b, voir (jjjjj)) ; pas de middleware de compression des réponses.
- Dépendances : depuis SEC-DEPS-1 (`40d090b`), mises à jour sans changement majeur (serveur : express 4.22.3, body-parser 1.20.9, qs 6.16.1, proxy-addr 2.0.8, multer 2.5.0 ; client : dompurify 3.4.17, react-router(-dom) 6.30.6, nanoid, postcss, browserslist, source-map-js) ; `nodemailer` retiré de `server/package.json` (jamais importé). Il ne reste plus de faille critique dans `npm audit`. Restent : serveur `uuid` (moyenne, correctif en version majeure ; seul `v4` est utilisé) ; client `vite` (élevée) et `esbuild` (moyenne), `react-router`/`react-router-dom` (moyenne), tous en version majeure, non appliqués. Les variables Render `EMAIL_USER`/`EMAIL_PASS` sont obsolètes (remplacées par Resend). Aucun champ `engines` déclaré dans les `package.json`.
- Le cron quotidien (relances/lifecycle, 9h00) n'a pas de rattrapage si le service Render dort à cette heure-là.
- `.catch(() => {})` silencieux (sans log) sur l'archivage des documents générés par les routes IA et sur `syncIngredientsToBase()`.
- Variables Render non documentées ici : `DEMO_PASSWORD`, `NODE_ENV` — aucune des deux n'est référencée dans le code serveur (recherche sans résultat dans `server/`, hors `node_modules`). Leur existence et leur usage réel sur Render restent à vérifier directement sur le tableau de bord ; rien n'est supposé sur leur rôle ici.
- (a) Les routes `recettes.js`, `ingredients.js`, `cartes.js`, `sous_recettes.js`, `aliases.js`, `parametres.js` n'ont pas de `try/catch` autour de leurs accès base — le filet `unhandledRejection` (Sprint S8) évite l'arrêt du processus, mais la requête concernée reste sans réponse.
- (b) La confirmation d'e-mail n'est contrôlée que côté client (`App.jsx`) — aucun middleware serveur ne vérifie `emailVerified`.
- (c) Le jeton de vérification d'e-mail est stocké en clair (non haché, contrairement au jeton de réinitialisation de mot de passe).
- (d) `POST /register` distingue « compte archivé » de « compte existant » dans sa réponse — énumération de comptes possible.
- (e) `resend-verification` a un délai de 60 s entre deux envois, mais aucun plafond quotidien.
- (f) `POST /api/ia/description-commerciale` renvoie le texte brut de l'IA (`raw`) dans une réponse `422` si le JSON retourné est invalide.
- (g) Les anciens alias sans `user_id` (créés avant le Sprint S5) restent en base, invisibles pour tous.
- (h) Corrigé par la mise à jour des CGU (`b17186d`) : l'article 10 ne parle plus de « délai raisonnable » (7 jours).
- (i) Dans Stripe, l'e-mail de confirmation de paiement (3D Secure) et ses rappels à 3, 5 et 7 jours sont activés ; les e-mails Stripe d'échec de paiement restent désactivés.
- (j) Corrigé par C2 (`9a1868d`) : la page était blanche parce que la route `/verify-email` n'existait pas pour un compte connecté dont l'e-mail était vérifié (comme demo) ; contrairement à ce qui était noté, l'e-mail n'avait pas été confirmé lors du test initial.
- (k) Corrigé par ABO-TEXTE-1 (`f6c9ff2`) : la page `/abonnement` affichait « Votre période d'essai est terminée » pour un compte en essai non expiré qui s'y rend ; voir (tt).
- (l) `POST /register` renvoie des liens vers `cloveria-fichetech.vercel.app` dans son message « compte existant » (adresse technique que le serveur refuse en CORS).
- (m) Corrigé par A1 (`6d90a05`) : la suppression volontaire (Zone dangereuse, S10), la suppression depuis le CRM (`DELETE /users/:id`) et les routes `/test-accounts*` effacent toutes réellement les données.
- (n) L'abonnement Stripe est annulé à la suppression (S9) ; le customer Stripe est conservé volontairement.
- (o) Mentions légales et informations d'entreprise des reçus et factures Stripe à vérifier avec un comptable.
- (p) L'accès à `/parametres` reste possible pour un compte résilié (comportement constaté, non analysé).
- (q) Corrigé par A2 (`62199a5`) et A3 (`882fc5e`) : un compte test = uniquement `sebastienmifsud+test<chiffres>@gmail.com` (correspondance exacte, serveur et écran admin) ; les comptes payants ne sont jamais supprimés par ces routes (A1).
- (r) Décision du 2026-10-12 (Seb) : un compte dont l'abonnement est terminé (`cancelled`) ou dont l'essai gratuit est terminé sans abonnement doit être effacé comme à une suppression volontaire 60 jours après cette fin, avec un e-mail de prévenance au 45e jour ; jamais pour un compte `lifetime`, `betaAccess`, demo, `active`, ni `past_due` encore dans son délai de grâce. **Implémenté, en simulation par défaut** : S11 (`144014d`, éligibilité `statutPurge`, champ `abonnementTermineLe`, e-mail de prévenance actif seulement si `PREVENANCE_EFFACEMENT_ACTIVE === 'true'`), S12 (`5db4b29`, purge quotidienne, effacement réel seulement si `PURGE_MODE` vaut exactement `'reel'`, et au moins 10 jours après la prévenance), S12b (`ad6b723`) et S12c (`372643c`) pour l'envoi et le texte de la prévenance. S13 sans objet (décision de Seb, 2026-10-23) : le CRM admin du 2026-10-23 montre 7 comptes (trial et lifetime), aucun cancelled, past_due ni active, aucun compte archivé ; les comptes résiliés après S11 reçoivent abonnementTermineLe par le webhook Stripe. À rouvrir si un compte résilié avant S11 était découvert. Tant que ces deux variables ne sont pas activées sur Render (valeur réelle non vérifiable depuis le code), rien n'efface les données d'un compte résilié ou d'un essai non converti.
- (s) Corrigé par P1 (`5123e67`), P1b (`4e12663`) et la mise à jour des CGU (`b17186d`) : CGU et Politique de confidentialité alignées sur le comportement réel (rétention 60 jours, documents conservés). Mentions légales non réécrites (en attente du SIRET).
- (t) Corrigé par C1 pour `request()` et les appels IA ; subsiste pour les `fetch` directs de `Parametres.jsx` (lecture et enregistrement de `/api/parametres`, sans vérification de `res.ok`).
- (u) `PUT /api/auth/profil` ne vérifie pas `deleted` : un jeton encore valide pourrait recréer un document `parametres` pour un compte en cours d'effacement (fenêtre étroite).
- (v) Corrigé par NOTIF-1 (`6e81825`) : la notification interne de suppression (`notifierSuppressionCompte`) ne contient plus l'adresse du client (ni établissement, ni id) — uniquement la date et « Abonnement Stripe : oui/non ».
- (w) À confirmer avec un professionnel : durée de conservation des factures de vente (6 ou 10 ans), clauses de sous-traitance (article 28 RGPD) dans les CGU (ajoutées en article 12, `b17186d`), liste des prestataires dans la politique de confidentialité.
- (x) Deux circuits réseau coexistent : `api.js` appelle l'URL absolue du serveur Render ; les deux appels de `Parametres.jsx` utilisent encore des chemins relatifs `/api/...` via le rewrite de `vercel.json` (`Login.jsx` et `Register.jsx` appellent Render directement depuis CLIENT-DIRECT-1, `f6bfc8f`). L'intercepteur `fetch` de `main.jsx` ne s'applique qu'aux chemins relatifs, donc jamais aux appels de `api.js`.
- (y) VerifyEmail : un lien déjà utilisé et un lien jamais valide affichent le même message « Lien invalide ou déjà utilisé » (le jeton est supprimé après usage) ; une erreur réseau affiche le texte brut du navigateur.
- (z) `api.health()` n'a aucune gestion d'erreur.
- (aa) Corrigé par RESEND-1 (`9c167ea`) : `envoyerRelance` et `envoyerLifecycle` (et les autres envois Resend) vérifient désormais le retour `{ error }` et lèvent un code.
- (bb) S13 (migration des comptes déjà résiliés sans `abonnementTermineLe`) : S13 sans objet (décision de Seb, 2026-10-23) : le CRM admin du 2026-10-23 montre 7 comptes (trial et lifetime), aucun cancelled, past_due ni active, aucun compte archivé ; les comptes résiliés après S11 reçoivent abonnementTermineLe par le webhook Stripe. À rouvrir si un compte résilié avant S11 était découvert.
- (cc) Rediriger `cloveria-fichetech.vercel.app` vers `app.cloveria-pro.fr` (le CORS refuse l'ancien domaine, erreurs silencieuses côté client).
- (dd) Corrigé par A1 (`6d90a05`) : `DELETE /users/:id` et `/test-accounts*` appellent désormais `effacerDonneesUtilisateur`.
- (ee) `Parametres.jsx` : ses deux appels `fetch` directs (`/api/parametres`, lecture et enregistrement) ne vérifient pas `res.ok`. `Admin.jsx` stocke la clé admin (`X-Admin-Key`) en clair dans `sessionStorage`. `PUT /api/auth/profil` ne vérifie pas `deleted` (cf. (u)).
- (ff) `POST /register` : unicité de l'e-mail réglée par UNIQ-1 (`55eb82e`, index unique sur `users.email`) ; format de l'e-mail et limite de tentatives réglés par REGISTER-1 (`ac8a38d`). Reste ouvert : mot de passe de 6 caractères minimum (8 pour la réinitialisation par l'admin).
- (gg) Les comptes créés avant CGU-2 n'ont ni `cguAccepteesLe` ni `cguVersion` : décision à prendre (acceptation implicite selon l'article 11 des CGU, préavis de 30 jours, ou nouvelle demande d'acceptation).
- (hh) La version des CGU est écrite à deux endroits : constante `CGU_VERSION` (`server/routes/auth.js`) et en-tête de `CGU.jsx` — à mettre à jour ensemble.
- (ii) La landing (dépôt `cloveria-landing`, non modifiée) affiche « Nous ne partageons ni ne vendons vos données à des tiers », phrase plus large que la réalité (sous-traitants listés dans la Politique de confidentialité).
- (jj) En-tête de la Politique de confidentialité « Conforme au RGPD (UE 2016/679) » à reformuler — décision de Seb en attente.
- (kk) `PATCH /api/admin/users/:id/restore` réactive n'importe quel compte sans vérifier Stripe : un ancien compte archivé avant A1 alors qu'il était `active` repasserait `active` sans abonnement. La route existe toujours, mais ne concerne plus aucun compte archivé aujourd'hui (les 3 derniers ont été supprimés le 2026-10-15, ADMIN-4).
- (ll) Auto-hébergement des polices Google Fonts possible (éviterait la transmission de l'adresse IP à Google).
- (mm) Quand une opération de base échoue sans être interceptée (ex. insertion dans `POST /register` pour une erreur autre que `11000`), la requête reste sans réponse jusqu'au délai d'expiration au lieu de renvoyer une erreur ; observé dans `POST /register` ; les autres routes n'ont pas été vérifiées (cf. (a)).
- (nn) Une relance (ou un e-mail de cycle de vie) en échec n'est pas renvoyée le lendemain : les conditions du cron portent sur des jours exacts (`daysElapsed === 9`, etc., `index.js`).
- (oo) Plusieurs routes renvoient encore `err.message` dans leur réponse HTTP `500` : dans `admin.js` (lignes 103, 121, 137, 165, 180, 197, 215, 243, 273, dont `GET /admin/users`) et dans `onboarding.js` (lignes 122 `inject-example` et 136 `skip-example`) ; aussi `create-checkout-session` (`err.message` dans sa réponse 500, `stripe.js:271` à l'époque, `stripe.js:308` depuis DOUBLE-ABO-2 ; cf. (iii)).
- (pp) `Parametres.jsx` (lignes 66 et 80) appelle encore `/api/parametres` en chemin relatif, donc via Vercel, contrairement au reste de l'application (cf. (x)).
- (qq) Atlas M0 : alerte sur la taille des données non configurée (interface confuse). Plan B : rappel mensuel pour vérifier « Data Size », passage en M10 à 70 % ou au premier client payant. Pas de sauvegarde sur M0. Export manuel disponible depuis BACKUP-1 (`fb6b7b5`) : voir « Sauvegarde manuelle (BACKUP-1) ».
- (rr) Délivrabilité : un e-mail de confirmation vers un Gmail de test est parti en « Delivered » côté Resend mais n'a pas été vu en boîte de réception (spam probable) ; le 2026-10-23 : l'e-mail de confirmation est arrivé en boîte de réception sur Gmail (alias de test) et sur Outlook. Zone DNS de cloveria.fr (capture partielle, rapportée par Seb) : DKIM resend._domainkey présent, SPF du sous-domaine send (include:amazonses.com), SPF racine Hostinger, DMARC déjà posé (v=DMARC1; p=quarantine; rua=mailto:contact@cloveria.fr). Non revérifié : l'onglet « Records » de Resend.
- (ss) Les comptes de test en `@outlook.com` ne sont pas reconnus comme comptes test, donc pas supprimables en masse (règle A2).
- (tt) Corrigé par ABO-TEXTE-1 (`f6c9ff2`) : la page `/abonnement` affiche « Votre essai gratuit est en cours » et le sous-texte sur le débit immédiat quand `subscriptionStatus === 'trial'`, sans `hasStripeCustomer`, avec `trialEndDate` (ISO) dans le futur (horloge du navigateur). Limites : profil non chargé = ancien titre « essai terminé » un court instant ; cas lifetime, bêta et essai expiré inchangés. Constat d'origine : la page `/abonnement` affichait « Votre période d'essai est terminée » même pour un compte dont l'essai était en cours (Paramètres indique « Essai gratuit en cours · jusqu'au … », `Parametres.jsx:119`) — même constat que (k). Dans le code : le titre ne dépendait que de `profil.hasStripeCustomer` (`abonnementTermine`, `Abonnement.jsx:41`), jamais de l'état de l'essai.
- (uu) S'abonner pendant l'essai : Stripe débite immédiatement, sans prise en compte des jours d'essai restants (confirmé dans le code : la session Checkout de `stripe.js` est en `mode: 'subscription'` sans aucun jour d'essai) ; décision produit à prendre (garder tel quel ou accorder les jours restants) avant la communication. Décision (2026-10-22) : fonctionnement inchangé, débit immédiat conservé ; seul le texte de `/abonnement` est corrigé (ABO-TEXTE-1).
- (vv) Factures Stripe : ni SIRET, ni numéro de TVA, ni mention de TVA ; l'adresse affichée est publique (envoyée aux clients) ; les mentions à faire figurer dépendent du dossier SIRET/TVA de Seb (à faire valider, hors juriste). À traiter dans Stripe (détails publics de l'entreprise, modèle de facture) après le dossier SIRET (cf. (o)).
- (ww) Console Anthropic : le refus de paiement du 2026-10-20 venait d'un bug côté banque, réglé ; plus de carte à réparer. Reste : racheter un petit solde (0,49 $ au 2026-10-20), réactiver le rechargement automatique, conserver la limite mensuelle de 25 $, identifier les deux autres clés (voir « Réglages hors code »).
- (xx) Liste « avant de communiquer » : test Stripe (fait, 2026-10-20) ; dossier SIRET puis mentions légales ; factures Stripe (vv) ; page `/abonnement` (tt, fait, ABO-TEXTE-1) ; décision jours d'essai (uu, faite le 2026-10-22 : débit immédiat conservé) ; Console Anthropic (ww : racheter un solde, réactiver le rechargement automatique, identifier les clés) ; prévenance d'effacement puis purge (toujours sans activation sans l'accord explicite de Seb). Risque de double abonnement (yy) : traité (DOUBLE-ABO-2/3).
- (yy) Corrigé par DOUBLE-ABO-2 (`b88cf0d`, serveur) et DOUBLE-ABO-3 (`2d24b6c`, page) : `create-checkout-session` refuse (`409 compte_a_vie` pour un compte lifetime ; `409 abonnement_deja_actif` si l'abonnement Stripe du compte est `active`, `trialing`, `past_due`, `paused` ou de statut inconnu ; `503 stripe_indisponible` si Stripe ne répond pas) et autorise `canceled`, `incomplete_expired`, `incomplete`, `unpaid` ou un abonnement introuvable (fonction pure exportée `peutCreerNouvelAbonnement`). Un compte `active` ne voit plus le bouton « S'abonner » (titre « Votre abonnement est actif »), un compte lifetime voit « Votre accès à vie est actif » sans carte de prix, et les trois messages de refus sont affichés tels quels. Limites : testé en mémoire avec des imitations (28 cas), pas en réel ; fenêtre entre un paiement et l'arrivée du webhook non couverte (le compte local n'a pas encore le nouvel abonnement) ; `incomplete` et `unpaid` autorisés (risque résiduel : paiement tardif d'une facture ouverte) ; comptes bêta : les deux bêta-testeurs ayant un compte au 2026-10-23 ont le statut lifetime dans le CRM (les deux qui ont un compte ; un troisième bêta-testeur n'a pas encore de compte et démarrera en essai normal, avec possibilité de payer, tant que l'admin ne lui a pas accordé l'accès à vie), donc couverts par DOUBLE-ABO-2/3 (paiement refusé, page « Votre accès à vie est actif »). Un futur compte avec betaAccess mais sans statut lifetime n'est pas traité : il verrait encore « période d'essai terminée » et pourrait payer. Constat d'origine : risque de double abonnement : un compte actif qui ouvre `/abonnement` (adresse directe ou retour d'un Checkout abandonné) voit « Votre abonnement n'est plus actif » et le bouton « S'abonner pour 39 €/mois » (`Abonnement.jsx` l.124, affiché sauf en `past_due`) ; un deuxième abonnement pourrait être créé. Existence d'une garde côté serveur dans `create-checkout-session` : non vérifiée. À diagnostiquer avant la communication.
- (zz) Les comptes lifetime et bêta qui ouvrent `/abonnement` voient « Votre période d'essai est terminée ». Corrigé pour les comptes lifetime (DOUBLE-ABO-3) ; comptes bêta : les deux bêta-testeurs ayant un compte au 2026-10-23 ont le statut lifetime dans le CRM (les deux qui ont un compte ; un troisième bêta-testeur n'a pas encore de compte et démarrera en essai normal, avec possibilité de payer, tant que l'admin ne lui a pas accordé l'accès à vie), donc couverts par DOUBLE-ABO-2/3 (paiement refusé, page « Votre accès à vie est actif »). Un futur compte avec betaAccess mais sans statut lifetime n'est pas traité : il verrait encore « période d'essai terminée » et pourrait payer.
- (aaa) `Parametres.jsx:119` affiche « Essai gratuit en cours » pour un essai expiré (`subscriptionStatus` reste `'trial'`).
- (bbb) La règle « essai en cours » existe en deux exemplaires (`checkAccess.js:38` côté serveur, `Abonnement.jsx` côté client, plus stricte avec `!hasStripeCustomer`) ; le serveur reste seul décideur de l'accès. Le commentaire du code dit « même règle que checkAccess », légèrement imprécis.
- (ccc) La page `/abonnement` affiche « Sans engagement — annulable à tout moment » ; l'annulation réelle passe par le portail, à la fin de la période, sans remboursement des jours déjà payés : texte à revoir avec les textes légaux.
- (ddd) `create-checkout-session` passe `customer_email` et non `customer` : un nouveau client Stripe est créé à chaque paiement (comportement Stripe documenté, non vérifié en direct).
- (eee) Si un compte a deux abonnements actifs chez Stripe (cas désormais rare), `customer.subscription.deleted` passe le compte en `cancelled` même si l'autre reste actif ; `annulerAbonnementStripe` n'annule que `stripeSubscriptionId` ; les factures de l'ancien abonnement ne retrouvent plus le compte (recherche par `customerId`).
- (fff) `/stripe/*` est exempté de `checkAccess` (`checkAccess.js:15`) : un compte désactivé par l'admin peut lancer un paiement.
- (ggg) Le webhook renvoie `err.message` dans sa réponse `400` en cas de signature invalide (`stripe.js:109`).
- (hhh) Un compte lifetime ayant aussi un client Stripe perd, sur `/abonnement`, le lien vers le portail (carte masquée) ; Paramètres ne l'affiche pas non plus pour un compte lifetime (« Accès à vie · aucun abonnement à gérer. », `Parametres.jsx:95-96`) : aucun accès au portail depuis l'appli pour ce cas.
- (iii) Le catch final de `create-checkout-session` renvoie encore `err.message` en `500` (`stripe.js:308`) ; voir (oo).
- (jjj) Les comptes désactivés par l'admin (`disabled`) sont exclus de la purge pour toujours (`eligibilitePurge.js:35`).
- (kkk) Les anciens comptes sans `trialStartDate` ont un accès libre (`checkAccess.js:32`) et ne sont jamais purgés.
- (lll) Le filtre « Abonnement » du CRM n'a pas d'option `cancelled` ni `past_due` (`Admin.jsx:438-440`), et `GET /admin/users` ne renvoie ni `abonnementTermineLe` ni `stripeCustomerId` (`admin.js`, liste des champs autour de la l.77 ; `stripeCustomerId` masqué par `SAFE_PROJECTION`).
- (mmm) Rapprochement des ingrédients d'une facture : nom exact à la casse près, plus alias ; aucune normalisation (accents, espaces, pluriel), pas de rapprochement partiel (« Lardon fumé » contre « lardon », « Crème liquide 35 % MG » contre « Crème liquide 35% MG » non proposés) ; la fonction `normalize()` de `ia.js:96-107` n'est pas utilisée ; les alias ne se créent qu'après une association manuelle. L'association manuelle reste possible. Idée évoquée, non décidée : proposer 2 à 3 candidats classés, jamais d'association automatique.
- (nnn) À l'association d'une ligne de facture, le prix remplace celui de l'ingrédient existant sans comparer les unités (`Ingredients.jsx`, `importer()`).
- (ooo) `importer()` n'a pas de garde propre contre une ligne « Associer » sans ingrédient (le bouton bloqué l'empêche depuis l'écran).
- (ppp) `UNITES_IA` contient `piece`, `c.s.`, `c.c.` (sans accent / avec point final) alors que les unités officielles sont `pièce`, `c.s`, `c.c`.
- (qqq) Le menu d'association affiche « (prix EUR HT/unité) » avec l'unité de l'ingrédient (ex. « 9.8 EUR HT/g ») alors que le prix est au kilo pour un ingrédient en g.
- (rrr) Le prompt d'analyse de facture (`ia.js:354`) ne fixe pas la liste des unités ; l'unité renvoyée par l'IA n'est pas normalisée côté serveur.
- (sss) Les documents `parametres` en base restent incomplets : l'onboarding (`auth.js:289-295`) les crée avec `{ user_id, foodCostCible }` seulement, le `PUT /api/parametres` les remplace en entier sans `etablissement` (stocké dans `users`). Seule la route GET compense (PDF-1). Pas de migration prévue. [Mis à jour le 2026-11-08 : depuis ONBOARD-8, `PUT /api/auth/profil` y écrit aussi `tva` (copie dans `parametres` désormais en `auth.js:310-318`).]
- (ttt) Corrigé par QTE-FORMAT-1 (`96b6950`) : quantités affichées jusqu'à 3 décimales sans zéros inutiles (`formatQuantite`, `utils.js`) sur la fiche (lecture) et dans le PDF. Constat d'origine : « 0.0 kg » de fleur de sel pour un coût de 0,11 €, « 0.0 L » d'huile pour 0,20 € (arrondi `toFixed(1)` à l'affichage ; les quantités enregistrées étaient exactes).
- (uuu) PDF d'une fiche : le pied de page n'apparaît qu'en page 2, pas en bas de la page 1. Constaté sur un PDF, cause non vérifiée dans le code.
- (vvv) Statuts de rentabilité : les comparateurs diffèrent aux bornes exactes : fiche (`statusLabel`) et Recettes (`fcBadge`, `getStatus`) `< cible` / `< cible + 5` ; Dashboard (`fcLabel`) `< cible` / `≤ cible + 5` ; carte (`fcBadge`) `≤ cible` / `≤ cible + 5`. Un plat pile sur une borne n'a pas le même libellé partout. [Mis à jour le 2026-11-08 : non traité. Paramètres juge maintenant la cible avec `≤` (FC-COHERENCE-1) ; la cible proposée pour chaque type s'y affiche en vert « Excellent », effet voulu de la décision de Seb (indicateur indulgent).]
- (www) Ingrédients : le bouton « ↩ Annuler » de l'en-tête (`undo`) ne restaure que l'écran ; rien n'est renvoyé au serveur, la valeur annulée revient au rechargement. [Mis à jour le 2026-11-05 : pour cette raison, la suppression en lot d'ING-SUPPR-1 n'empile aucune annulation.]
- (xxx) Corrigé par FICHE-ANNULER-1 (`285a515`) : en mode édition, plus aucune action n'enregistre le formulaire entier avant « Sauvegarder ». Le point couvrait le badge allergène (`toggleAllergene`), la sortie du champ prix de vente pratiqué (`savePrixVentePratiqueTTC`) et « Associer » (`associerIngredient`). La photo n'était pas concernée : `handlePhotoUpload(…, true)` n'enregistre la fiche entière qu'en mode lecture, où `form` = `recette`.
- (yyy) Ingrédients : une saisie en cours sur une ligne en édition est perdue sans avertissement si l'on quitte l'écran par le menu latéral ; `saveEdit` n'a pas de gestion d'erreur (en cas d'échec, la ligne reste ouverte sans message). [Mis à jour le 2026-11-03 : perte de saisie en quittant l'écran couverte en partie par ING-LEAVE-2 (`e439847`, `useAvertirAvantDepart`) ; restent non couverts le bouton retour du navigateur et les navigations faites par le code.]
- (zzz) Prix saisi sur une ligne de fiche pour un ingrédient du catalogue : remplacé par le prix du catalogue à chaque lecture (`enrichirLignesAvecCatalogue`, `recettes.js`), donc sans effet durable. Comportement maintenu (décision de Seb) ; depuis ING-FICHE-5 (`6ef9149`), « Prix géré dans Ingrédients : modifiez-le là-bas, cette valeur sera ignorée. » s'affiche sous le champ en mode Modifier de la fiche quand la valeur diffère du prix du catalogue. Absent de `NouvelleRecette.jsx` et `SousRecettes.jsx` (voir « Points ouverts du 2026-11-03 »).
- (aaaa) Corrigé en partie par ING-FACT-3b (`a8cfe80`) : le rapport d'impact de l'import de facture utilise `coutIng` (conversion d'unités et rendement). Reste ouvert : la fenêtre d'historique d'un ingrédient (« Impact sur vos fiches ») ignore toujours le rendement (`calculerCoutIngredient`). Constat d'origine : Import de facture : le rapport d'impact (`Ingredients.jsx`, `importer()`) calcule le coût par quantité × prix sans conversion d'unités ; l'historique de prix d'un ingrédient (« Impact sur vos fiches ») ignore le rendement.
- (bbbb) Nouvelle ligne d'ingrédient sur la fiche : TVA par défaut = `parametres.tva` (`FicheTechnique.jsx:213`), alors que `parametres.tva` est la TVA de vente.
- (cccc) Textes et détails : exemple « Prix = Coût matière ÷ cible » sans « HT » (`Parametres.jsx:193` et `198`) ; alerte de la carte « votre seuil cible est dépassé » déclenchée seulement à cible + 5 ; prix par défaut à l'ajout d'un plat dans une carte = `cp / 0.30` (`Cartes.jsx:740`, `addToSection`, et `FicheTechnique.jsx:295`, `ajouterACarte`, à l'ajout depuis la fiche) ; marge de MenuEngineering = PV TTC − coût HT (corrigé par MENU-ENG-1b, `0de8755`) ; food cost global de la carte = moyenne non pondérée ; libellé PDF « PV TTC (x %) » ambigu (il s'agit du prix suggéré) ; pied de page du PDF seulement en page 2 (cf. (uuu)).
- (dddd) Cartes : code devenu inutile (paramètre `debounce` de `setFormAndSave` et `autoSaveTimer`, prop `onAutoSave` de `VueCarte`, paramètre `remonter` de `handleAutoSave`) ; erreurs d'API ignorées sans message ; « ← Retour » d'une nouvelle carte perd le contenu sans avertissement ; prix non enregistré si l'onglet est fermé sans quitter le champ. [Mis à jour le 2026-11-05 : points à reprendre lors de l'audit de fin de série (recommandation de Claude, non contestée par Seb : pas de barre collée pour l'instant) : le nom est le seul champ de Cartes sans enregistrement automatique ; « ← Retour » d'une nouvelle carte perd tout sans avertissement ; `sauvegarder()` de Cartes n'a pas de `catch` (échec silencieux) et les erreurs de l'enregistrement automatique sont ignorées.]
- (eeee) Dashboard : libellé « Fiches au-dessus de la cible » long, à contrôler sur téléphone (tuiles en `minmax(85px, 1fr)`). [Mis à jour le 2026-11-03 : tuile « Fiches au-dessus de la cible » retirée du Dashboard par DASH-2 (`22e9f0c`).]
- (ffff) Fiche, allergène hors édition : en cas d'échec de l'enregistrement, la liste d'avant ce clic est rétablie (`FicheTechnique.jsx:248`, `toggleAllergene`) ; si un autre badge a été cliqué entre-temps, ce second changement est aussi annulé à l'écran.
- (gggg) Fiche : les erreurs de l'enregistrement du PV pratiqué (`savePrixVentePratiqueTTC`) et de l'alias (`api.aliases.create` dans `associerIngredient`) sont ignorées sans message (`.catch(() => {})`).
- (hhhh) Fiche : le bouton photo hors édition (`handlePhotoUpload(…, true)`, `FicheTechnique.jsx:196` ; `{ ...form, photo }` l.203 depuis PHOTO-1b) envoie la fiche entière (`{ ...form, photo }`) ; sans effet aujourd'hui puisque `form` = `recette` hors édition.
- (iiii) Fiche : une modification en cours en mode édition est perdue sans avertissement si l'on quitte la page (« ← Retour » ou barre latérale) ; il n'existe ni `beforeunload` ni blocage de navigation dans `client/src`. Seules les actions qui enregistrent tout de suite (PV pratiqué, allergène hors édition, alias) restent en base. [Mis à jour le 2026-11-03 : perte de saisie en quittant l'écran couverte en partie par ING-LEAVE-2 (`e439847`, `useAvertirAvantDepart`) ; restent non couverts le bouton retour du navigateur et les navigations faites par le code.]
- (jjjj) Corrigé par BACKUP-2b (`9064484`) : la Politique de confidentialité mentionne désormais les exports (section 6, nouvelle puce « Sauvegardes » : exports sur un poste chiffré à accès protégé, supprimés au plus tard 30 jours après création, sans les codes de vérification ni de réinitialisation) et précise en section 7 que l'effacement est immédiat dans l'application, avec copies possibles dans les exports 30 jours au plus, utilisées seulement en cas de restauration. CGU non modifiées ; en-tête « octobre 2026 » inchangé ; `CGU_VERSION` inchangé. Constat d'origine : la Politique ne mentionnait pas les exports manuels conservés (BACKUP-1 : durée maximale 30 jours, présence de données de comptes supprimés pendant cette durée), alors que la décision Atlas du 2026-10-15 prévoyait une phrase dès qu'un export est conservé.
- (kkkk) Politique section 6 : « supprimées 60 jours après la fin de l'abonnement… un e-mail vous prévient » est annoncé comme en vigueur alors que `PREVENANCE_EFFACEMENT_ACTIVE` et `PURGE_MODE` sont en simulation par défaut (vérifié par Seb le 2026-10-27 dans le tableau de bord Render : les deux variables sont absentes, donc simulation ; l'écart avec la Politique est donc confirmé ; étapes 10 et 11 de l'ordre d'activation). Signalé par BACKUP-2a, non traité. [2026-11-10 : le texte « 60 jours » se trouve aussi dans les CGU, articles 3 et 5. Délai réel d'au moins 60 jours : prévenance entre le 45e et le 59e jour, puis 10 jours minimum avant l'effacement. Décision de Seb (2026-11-10) : il s'en remet à la recommandation de Claude. Purge en simulation pour l'instant ; en décembre (avant le 2026-12-07), après vérification dans les journaux Render (ligne `[PrevenanceEffacement] (simulation) comptes au statut 'prevenir' : N`) et dans le CRM que les comptes concernés sont uniquement des comptes de test, activer seulement `PREVENANCE_EFFACEMENT_ACTIVE` (e-mail seul, aucun effacement) ; `PURGE_MODE=reel` seulement à la préparation du lancement, après un export frais, la vérification qu'aucun vrai testeur ou client n'est resté sans statut protégé (`lifetime` ou `betaAccess`) et au moins 10 jours de prévenance observée. Le texte « 60 jours » ne peut être pris en défaut que 60 jours après la fin du premier vrai essai. Chaque activation exige l'accord explicite de Seb au moment de l'activation.]
- (llll) Le client Stripe (e-mail, factures) est conservé après suppression du compte ; la Politique ne le dit pas clairement. Signalé par BACKUP-2a, non traité. [Texte corrigé par LEGAL-1 (d327775, 2026-11-10, vérifié en production par Seb) : la Politique (section 7, droit à l'effacement) dit maintenant que Stripe conserve de son côté les données de paiement et de facturation selon ses propres obligations légales. Le code n'appelle toujours aucune suppression du client Stripe (seul l'abonnement est annulé) : décision de ne pas le supprimer par le code, la documentation Stripe indiquant qu'il peut conserver des données comme la loi l'exige et que les factures émises peuvent être soumises à des obligations de conservation.]
- (mmmm) La notification « nouveau client » (e-mail, établissement, id) reste dans la boîte de réception admin après suppression du compte ; non mentionné dans la Politique. Signalé par BACKUP-2a, non traité. [Texte ajouté par LEGAL-1 (d327775, 2026-11-10) : puce « Notification d'inscription » en section 6 de la Politique. La suppression de l'e-mail dans la boîte contact@cloveria.fr se fait à la main, à la demande du client ; aucun code ne la fait. Non vérifié : la durée de conservation de l'e-mail chez Resend.]
- (nnnn) Les journaux Render contiennent des identifiants de comptes (relances, cycle de vie) ; durée fixée par Render ; non mentionné dans la Politique. Signalé par BACKUP-2a, non traité. [Corrigé en partie par LEGAL-1 (d327775, 2026-11-10) : l'identifiant du compte est retiré des deux journaux de réussite [Relance] et [Lifecycle] (`index.js`). Les deux journaux d'erreur gardent l'identifiant, pour pouvoir retrouver le compte concerné par un échec d'envoi.]
- (oooo) Les réponses admin de suppression renvoient l'e-mail du compte supprimé (`admin.js`, non stocké côté serveur). Signalé par BACKUP-2a, non traité. [2026-11-10 : laissé tel quel ; ces réponses ne reviennent qu'à l'administrateur et ne sont pas stockées côté serveur.]
- (pppp) `CGU_VERSION` est une seule constante pour les CGU et la Politique, enregistrée seulement à l'inscription ; aucun mécanisme de nouvelle acceptation ni d'information. Le préavis de 30 jours promis (Politique section 11, CGU article 11) n'est appliqué par aucun code : envoi manuel. Signalé par BACKUP-2a, non traité. [2026-11-10 : recommandation de Claude, non validée : laisser le préavis en envoi manuel et le grouper avec le message aux comptes existants pour l'article 9 (décision de Seb en attente, voir (bbbbb)). Les ajouts de LEGAL-1 ne modifient ni l'en-tête de date ni `CGU_VERSION`.]
- (qqqq) Corrigé par MENU-ENG-3b (`242613c`, validé en production le 2026-10-28) : prix et coût affichés = moyennes pondérées par la quantité (voir « Moyennes de l'Analyse agrégée » dans « Menu Engineering »). Exceptions qui restent : plat avec 0 vente (prix et coût de la première ligne repris, marge unitaire 0) ; anciennes lignes à marges stockées (comptées dans la marge mais pas dans les moyennes) ; marge stockée sans coût (coût affiché à 0). Dans ces cas, prix et coût affichés ne recoupent pas la marge. Constat d'origine : Menu Engineering, analyse sur plusieurs rapports (`aggregerRapports`) : « Prix TTC » et « Coût mat. » affichés = ceux de la première ligne rencontrée, alors que la marge est calculée sur toutes ; les colonnes ne se recoupent pas quand les prix varient d'un rapport à l'autre. Constaté le 2026-10-27 (5 plats sur 14).
- (rrrr) Menu Engineering : la marge moyenne servant au seuil « rentable » (`computeQuadrant`) est une moyenne simple des marges des plats, alors que la méthode de référence utilise la marge moyenne pondérée par les ventes.
- (ssss) Un seul taux de TVA par compte (`parametres.tva`) : marges du Menu Engineering légèrement faussées pour les produits vendus à un autre taux (boissons à 20 %, par exemple).
- (tttt) Résolu par MENU-ENG-2b (`eac1685`, validé en production le 2026-10-28) : voir le point 29 du tableau des bugs et « Plat sans prix de vente » dans « Menu Engineering ». Constat d'origine : rappel du point 29 du tableau des bugs : un plat sans prix reçoit « Urgent — vous perdez de l'argent à chaque vente » (constaté le 2026-10-27 sur deux plats du rapport du 08/10/2026).
- (uuuu) Allergènes, sous-recette modifiée après coup : les fiches qui l'utilisent ne se mettent pas à jour ; « Sauvegarder » ne détecte rien tant que la ligne n'a pas changé ; il faut « Recalculer depuis la fiche ».
- (vvvv) Allergènes : `NouvelleRecette.jsx` ne connaît pas les sous-recettes (bug n°26) ; une fiche créée avec une sous-recette n'a pas ses allergènes avant un « Recalculer depuis la fiche ».
- (wwww) Import de fiche (`ImportFicheModal.jsx:188`) : enregistre toujours `allergenes: []` ; un plat importé apparaît sans allergène dans les exports.
- (xxxx) Rien ne distingue « aucun allergène » de « non renseigné » dans l'export serveurs (ligne sans ●) ni dans le PDF de fiche (section Allergènes absente). [Mis à jour le 2026-11-04 : décision de Seb : la ligne vide est conservée dans les exports (le chef coche au stylo) et le PDF sans section Allergènes est accepté.]
- (yyyy) `exportAllergenesB` (export de la carte, version clients) n'est appelé nulle part (code mort) ; son pied de page « Document d'information sur les allergènes réglementaires (Règlement UE n°1169/2011) » et sa phrase « Aucun allergène majeur déclaré » n'ont pas de réserve ; à revoir avant tout branchement.
- (zzzz) Corrigé en partie par ALLERG-LAIT-1 (`67bed20`) : beurre d'amande, de noisette et de (noix de) cajou ne donnent plus Lait. Restent ouverts : « beurre noisette » (donne aussi Fruits à coque), « lait d'amande » (Lait), « beurre de pistache/macadamia/noix » (Lait), « beurre de sésame » (Lait et Sésame), « beurre de karité/cacao » (Lait), « pâte de noisette » (Gluten), et les autres faux positifs du constat d'origine. Constat d'origine : Détection des allergènes : faux positifs connus, « bar » (établissement), « beurre d'amande/noisette/cajou » (Lait), « Comte de Provence », « Champagne-Ardenne », « poisson d'avril » ; faux négatifs : un mot absent de la liste n'est pas détecté. [Mis à jour le 2026-11-04 : ALLERG-FAUXPOS-1 (`e12194f`) corrige « lait d'amande », « beurre de pistache/macadamia/noix/sésame/karité/cacao » et « pâte de noisette ». Restent ouverts : « beurre noisette » (beurre cuit) coche à tort Fruits à coque, mais retirer la règle ferait disparaître l'allergène si un chef écrit ainsi un beurre de noisette (décision à prendre avec Seb) ; « pâte de curry / de tomate / de piment / de fruits » cochent Gluten à tort. Observations (test node du 2026-11-04) : « noix de beurre » → Lait (correct) ; « noix de muscade » et « noix de veau » → aucun ; « noix de Saint-Jacques » → Mollusques ; une pâte de noix de coco ne donne plus aucun allergène (cohérent avec « lait de coco », la noix de coco n'étant pas parmi les 14 allergènes).]
- (aaaaa) Sans effet visible (vérifié avec node le 2026-11-03, aucun code modifié) : pour les 14 allergènes, le tri par clé donne le même ordre que le tri par libellé. Seul cas où ils diffèrent : une valeur d'allergène hors des 14 clés, que rien ne valide côté serveur (aucun contrôle dans `server/routes/recettes.js`). Constat d'origine : Liste des fiches (`Recettes.jsx`) : le filtre allergènes est trié par clé, pas par libellé.
- (bbbbb) Article 9 des CGU modifié par ALLERG-3b (`7edd51a`) sans changement de `CGU_VERSION` ni de l'en-tête de date ; le préavis de 30 jours (article 11) n'est appliqué par aucun code (voir (pppp)) ; décision de Seb à prendre.
- (ccccc) Page Abonnement (« Export PDF fiches + allergènes ») et landing (dépôt `cloveria-landing`) non vérifiées vis-à-vis des allergènes.
- (ddddd) Corrigé par FICHE-TITRE-1 (`ab10381`) : titre « Ingrédients ». Constat d'origine : Titre « Ingredients » sans accent dans `NouvelleRecette.jsx`.
- (eeeee) Photo, messages d'erreur : le toast de la fiche est vert, y compris pour « Enregistrement impossible… » et « Photo non enregistrée… ». [Mis à jour le 2026-11-04 : corrigé par PHOTO-TOAST-1 (`08ed478`), non vérifié en production.]
- (fffff) Photo : le format HEIC (`image/heic`) est refusé par le contrôle de format (JPEG, PNG, WebP seulement). [Mis à jour le 2026-11-04 : reste ouvert. Audit PHOTO-AUDIT-1 : aucune conversion HEIC n'existe dans le projet ; ajouter HEIC à la liste n'aiderait que les navigateurs qui savent le décoder (Safari), et Safari iOS convertirait déjà en JPEG à la sélection (non vérifié) ; le message « Format non supporté. Utilisez JPEG, PNG ou WebP. » s'affiche aussi pour un JPEG illisible. Recommandation de Claude, non décidée par Seb : ne pas ajouter HEIC, seulement améliorer le message.] [Mis à jour le 2026-11-05 : décision de Seb : pas de HEIC, à reprendre si des clients le demandent.]
- (ggggg) Photo : les cadres carré (400 px) et portrait (300 px) ont une largeur fixe à l'écran et peuvent dépasser sur téléphone (seul le paysage s'adapte depuis PHOTO-3). [Mis à jour le 2026-11-04 : corrigé par PHOTO-CADRE-1 (`d05c4af`), non vérifié en production.]
- (hhhhh) Photo : en carré et en portrait, la marge du bas est perdue (`margin: '0 auto'` placé après `marginBottom`), à l'écran en lecture et dans le PDF. [Mis à jour le 2026-11-04 : corrigé par PHOTO-CADRE-1 (`d05c4af`), à l'écran et dans le PDF, non vérifié en production.]
- (iiiii) Photo : l'infobulle du bouton « Paysage » (`desc: 'Pleine largeur'`, `FicheTechnique.jsx:652`) est devenue inexacte depuis PHOTO-3 (cadre plafonné à 600 px) ; décision de Seb en attente. [Mis à jour le 2026-11-04 : depuis PHOTO-CADRE-1, les infobulles « Carré 400×400 » et « Portrait 300×400 » décrivent des tailles maximales.]
- (jjjjj) Photo : les photos sont stockées en base64 dans les documents `recettes` (taille de la base vis-à-vis du M0 de 512 Mo) et `GET /api/recettes` renvoie toutes les photos (voir « Reste ouvert »).
- (kkkkk) Photo : pas de bouton de suppression de la photo hors édition (« ✕ Supprimer » seulement en édition).
- (lllll) PDF de la fiche lourd avec une photo (`image: { type: 'jpeg', quality: 1.0 }`, `html2canvas: { scale: 2 }`).
- (mmmmm) Ingrédients : le compteur de l'en-tête (« N ingrédients dans le catalogue ») compte tout le catalogue, pas les lignes filtrées.
- (nnnnn) Ingrédients : « ↩ Annuler » (`undo`) de l'en-tête peut faire réapparaître un ingrédient derrière « Afficher plus » (non couvert par `garderVisible`).
- (ooooo) Ingrédients : pas de défilement automatique vers une ligne ajoutée ou modifiée loin dans la liste.
- (ppppp) Ingrédients : « Comparaison fournisseurs » regroupe sans ignorer les accents (`toLowerCase().trim()`, Metro ≠ Métro), alors que le filtre fournisseur les regroupe.
- (qqqqq) Ingrédients : le choix de fournisseur est conservé en mémoire ; si le fournisseur disparaît puis réapparaît, le filtre se réactive.
- (rrrrr) Ingrédients : champ `fournisseurs` (tableau) apparemment inutilisé (présent dans le formulaire, aucun usage trouvé).
- (sssss) Ingrédients : `autoSaveTimer` n'est plus jamais lancé, seulement vidé (reste d'avant ING-EDIT-1).
- (ttttt) Résolu par ING-VISU-4 (`929d503`) : `minWidth: 0` dans `mainStyle` (`App.jsx`) ; le contenu large défile dans son cadre au lieu d'élargir la page. Constat d'origine : débordement horizontal probable de toute la page à fort zoom : `<main>` est un élément flex sans `minWidth: 0` (`App.jsx`) ; non vérifié dans un navigateur ; concerne tous les écrans à grands tableaux.
- (uuuuu) Tri des autres listes (Recettes, Cartes, sous-recettes) non vérifié pour les accents.
- (vvvvv) Traité par la refonte visuelle du tableau (maquette B1 validée) : ING-VISU-1 à 5 et ING-CAT-1 et 2, voir « Ingrédients ». Constat d'origine : chantier visuel du tableau Ingrédients (dont le bouton « Afficher plus » à rendre plus visible) décidé par Seb, à traiter après maquette validée.
- (wwwww) `index.css` impose la police Inter avec `* { font-family: 'Inter', … !important }` : tous les `fontFamily: 'DM Sans'` écrits dans le code sont ignorés. Il n'y a pas de `box-sizing: border-box` global : un `<input>` à largeur fixe mesure environ 21 px de plus que la valeur écrite (les `<select>` sont déjà en `border-box`). [Mis à jour le 2026-11-08 : concerne aussi la phrase d'accueil de la visite guidée (`onboardingTour.js`, `'DM Sans'` en style en ligne) et l'onboarding : sans effet visible.]
- (xxxxx) Largeur du tableau Ingrédients : environ 1 420 px estimés (≈ 1 590 avant ING-VISU-5), non mesurés ; tient sur un grand écran. D'après Seb, sur une fenêtre plus étroite (moins de ~1 150 à 1 200 px de contenu), la dernière colonne et le rendement sortent de la vue et le cadre du tableau défile horizontalement (barre en bas du cadre). Pas de version tablette ou téléphone dédiée. Le filtre catégorie ne propose que les catégories de `CATEGORIES` et « Non classé » : pas de filtre pour une autre valeur hors liste.
- (yyyyy) Backlog du tableau Ingrédients : ING-RESP-1 (colonnes masquées, bouton réduit à l'icône sur petit écran, à décider selon l'usage réel sur tablette ou téléphone) ; ING-PRIX-1 (diagnostic d'un signal de variation de prix par ligne, l'historique étant chargé ingrédient par ingrédient) ; variante allégée du bouton Évolution prix si jugé trop lourd ; masquer ou griser le bouton quand il n'y a pas d'historique ; le formulaire d'ajout (dans le `tfoot`) descend quand on clique « Afficher plus » ; `prixUnitaire.toFixed(2)` fragile si le prix est vide ; catégorie faite uniquement d'espaces ; infobulles en texte natif (« ? » du rendement) invisibles au toucher ; cohérence du vocabulaire entre le bouton « Évolution prix » et la fenêtre « Historique » ; majuscule « Non classé » (filtre) contre « non classé » (menus). [Mis à jour le 2026-11-04 : même limite au toucher pour le « ? » du Pense-bête (ORGA-LIBELLE-1).]
- (zzzzz) `minWidth: 0` sur `<main>` (ING-VISU-4) concerne toutes les pages : les huit autres pages ont été contrôlées visuellement par Seb après le déploiement (aucun changement constaté).
- **Points ouverts du 2026-11-03** :
  - Le message « Prix géré dans Ingrédients » (ING-FICHE-5) n'existe que dans `FicheTechnique.jsx` : absent de `NouvelleRecette.jsx` (le prix du catalogue remplace celui de la ligne au premier chargement de la fiche) et de `SousRecettes.jsx` (le serveur remplace le prix de la ligne par celui du catalogue même à 0, `server/routes/sous_recettes.js`, `enrichIngredients`).
  - Après « Sauvegarder » une fiche, la réponse du `PUT /api/recettes/:id` n'est pas complétée par le catalogue : le prix saisi (ignoré au rechargement) reste affiché, avec les coûts qui en dépendent, jusqu'au rechargement de la page.
  - `ImportFicheModal.jsx` : en mode « créer », le prix lu par l'IA est enregistré tel quel (`api.ingredients.create`, l.158), sans conversion par unité de base (risque de facteur 1000 pour une ligne en g ou en ml) ; affichage « {prix} €/{unité de la ligne} » (l.445, 503) et « {prix} €/{unité du catalogue} » (l.485) trompeur, le prix étant par kg, L ou pièce.
  - Un ingrédient déjà au catalogue avec un prix à 0 n'est jamais complété depuis une ligne de fiche : `syncIngredientsToBase` ne traite que les noms absents du catalogue, et l'enregistrement d'une fiche ne modifie pas le catalogue.
  - Recherche catalogue sensible aux accents (comparaison `toLowerCase()` seulement) : `FicheTechnique.jsx` (l.503, ⚠️ et message ING-FICHE-5), `NouvelleRecette.jsx` (l.270, étiquette d'unité) et rapport d'impact de l'import de facture (`Ingredients.jsx`, l.1104 et 1111), alors que le serveur ignore les accents.
  - Rapport d'impact de l'import de facture : fiches touchées par une sous-recette contenant l'ingrédient importé non comptées ; « Appliquer le prix suggéré » (`appliquerPrixSuggere`) envoie la fiche entière relue à `PUT /api/recettes/:id` (prix du catalogue réécrits dans les lignes, route `/:id/prix` et mise à jour des cartes non utilisées) ; la fenêtre d'historique (« Impact sur vos fiches ») ignore le rendement (voir (aaaa)).
  - Import de facture : l'unité `piece` (sans accent, `UNITES_IA`) est affichée telle quelle (« EUR HT / piece ») ; champ « Nom facture » de largeur fixe 140 px.
  - Facture uniquement en TTC (sans colonne HT) : non couverte ; le prompt demande des montants HT sans convertir un montant TTC, et `prix_unitaire` reste attendu comme un nombre ; comportement de l'IA non vérifié.
  - Données de test créées pendant les essais du 2026-11-02 et du 2026-11-03 à supprimer par Seb (non vérifiable dans le code). [Mis à jour le 2026-11-04, liste donnée par Seb : éléments d'agenda de test (événement « test » du 12 au 14 novembre, « teeeest » du 15 avril, éléments sans date de test) ; anciens ingrédients de test (farine, huile, safran, vanille, œufs, persil, citrons, « test echalotte ») ; vérifier qu'aucune vraie fiche ne contient une ligne « Lait d'amande » à 0 g ; remettre le prix du beurre doux à 9,5 € s'il a été modifié.]
- (aaaaaa) Corrigé en partie par ORGA-DATE-1 (`7c77212`) : `today()` d'`Organisation.jsx` renvoie la date du jour locale. Reste ouvert dans `Ingredients.jsx` et `MenuEngineering.jsx` (numéros de ligne de l'état d'origine). Constat d'origine : Date du jour calculée en UTC (`new Date().toISOString().slice(…)`) : `Ingredients.jsx` (`HistoriqueModal`, seuils « Sur 1 / 3 / 6 mois » de `varSince`, l.138-140 ; la variable `today` de la l.131 est calculée de même mais n'est pas utilisée), `MenuEngineering.jsx` (l.504, l.598 pour le mois du calendrier, l.779) et `Organisation.jsx` (l.17, `today()`). Entre minuit et 1 h à Paris (2 h en été), ils donnent la veille.
- (bbbbbb) `HistoriqueModal` : `d.prix.toFixed(2)` (`Ingredients.jsx`, l.193) planterait avec un prix `null`.
- (cccccc) Fenêtre d'historique : l'axe du graphique (`tickFormatter`, `Ingredients.jsx`, l.172-175) utilise le fuseau du navigateur, alors que le tableau est en heure de Paris (HIST-DATE-2).
- (dddddd) `FicheTechnique.jsx` l.747-748 : « Temps prep » et « Temps cuisson » (« prep » sans accent). [Mis à jour le 2026-11-04 : « Temps prep » corrigé en « Temps prép. » par FICHE-TEXTE-3 (`d734e77`, validé en production par Seb) ; « Temps cuisson » inchangé.]
- (eeeeee) Libellés différents entre la création (`NouvelleRecette.jsx`) et la fiche (`FicheTechnique.jsx`) : « Qté » (l.259) / « Quantité » (l.783 écran, l.478 PDF) ; « Total matières » (l.331) / « Total coût matière HT » (l.904 écran) / « Coût total matières » (l.480 PDF) ; « Coût / portion » (l.336) / « Coût par couvert (HT) » (l.911 écran) / « Coût par couvert » (l.481 PDF) ; colonne « Coût » seule (l.259 ; aussi dans le PDF, l.478) / « Coût HT » et « Coût TTC » (l.783 écran).
- (ffffff) Corrigé par ORGA-DATE-1 (`7c77212`, validé en production par Seb). Constat d'origine : Organisation, mini-calendrier (`MiniCalendar`, `client/src/pages/Organisation.jsx`, l.47-60) : les jours d'un événement sur plusieurs jours (`type: 'evenement'` avec `dateFin`) sont calculés avec `new Date(i.date + 'T00:00:00')` (minuit en heure locale) puis `toISOString().slice(0, 10)` (date UTC), l.51-55 : chaque jour est décalé d'un jour en arrière, à toute heure, dès que le navigateur est à l'est de UTC. Test : machine en `Europe/Paris`, `new Date('2026-11-05T00:00:00').toISOString().slice(0, 10)` donne `2026-11-04` ; un événement du 2026-11-05 au 2026-11-07 donne les jours `2026-11-04`, `2026-11-05`, `2026-11-06` au lieu de `2026-11-05`, `2026-11-06`, `2026-11-07`. À l'écran : le point vert (`hasDot`, l.82) du calendrier apparaît la veille du premier jour et manque le dernier jour. Les éléments sur un seul jour (`i.date.slice(0, 10)`) ne sont pas concernés. Constaté par test node sur une machine en heure de Paris le 2026-11-03, non vu à l'écran.
- (gggggg) Toast de la fiche technique : les minuteurs des messages d'échec et de « Sauvegardé » effacent le message courant sans condition (`setSaveToast('')`), même s'il a été remplacé entre-temps ; seul `afficherToastCrees` compare le message. Effet pratique minime, non corrigé. [Mis à jour le 2026-11-05 : le « Sauvegardé » ajouté par BARRE-FICHE-2 dans `sauvegarder()` a le même minuteur sans condition.]
- (hhhhhh) `Dashboard.jsx`, widget agenda : décalage possible d'un jour pour un navigateur à l'ouest de UTC (`new Date(it.date)` lu comme minuit UTC puis `setHours`, de même pour `dateFin` et `formatAgendaDate`). Sans effet en heure de Paris (raisonnement sur le code, non testé).
- (iiiiii) `Dashboard.jsx` : `TYPE_LABELS_AG` est une copie de `TYPE_LABELS` d'`Organisation.jsx`.
- (jjjjjj) Organisation : contraste de la coche blanche sur le rond gris `#9CA3AF` (« fait ») à vérifier ; le rond « à faire » est beige (`#D6D0C8`) dans `ItemCard` (liste) et de la couleur du type dans `SidebarCard` (Pense-bête).
- (kkkkkk) Serveur : `server/routes/agenda.js` accepte un événement sans date (`date || null`, aucune validation) ; des événements sans date peuvent déjà exister en base (non vérifié).
- (llllll) Rappels en retard sur le Dashboard (DASH-AGENDA-3) : proposé, sans réponse de Seb, non fait. [Mis à jour le 2026-11-05 : décision de Seb : non, à reprendre si des clients le demandent.]
- (mmmmmm) Signalés par Seb, non vérifiés dans le code : chevauchement dans la sidebar ; infobulles « ? » inopérantes au toucher (voir (yyyyy)) ; sous-recette en double ; réécriture de l'onboarding ; décision sur l'unité « pincée » ; ING-AUTO-1b. Photos en base64 : voir (jjjjj). [Mis à jour le 2026-11-05 : « pincée » réglé par décision de Seb (on laisse, le chef écrit « 1 gramme ») ; « sous-recette en double » réglé par SOUS-DUPLIQUER-1 (`ad8d38f`) ; restent ouverts : réécriture de l'onboarding (lecture ONBOARD-1 à lancer), ING-AUTO-1b, chevauchement de la barre latérale.] [Mis à jour le 2026-11-06 : contenu de l'onboarding toujours ouvert (3 écrans de bienvenue et textes de la visite : raccourcir ? centrer sur la première fiche ?) ; action « Supprimer les exemples » : voir (oooooo) ; la lecture ONBOARD-1 a été faite le 2026-11-05 ; chevauchement de la barre latérale : celui observé pendant la visite guidée (menu et bouton « + Nouvelle fiche ») est corrigé par ONBOARD-2 (`886c9df`) et ONBOARD-3 (`43b8f48`) ; hors visite, non vérifié (à confirmer avec Seb)] [Mis à jour le 2026-11-06 : onboarding revu (ONBOARD-4 à 7), contenu validé ; chevauchement de la barre latérale : corrigé pendant la visite, hors visite toujours non vérifié ; infobulles « ? » au toucher : avec le responsive, à la toute fin ; ING-AUTO-1b abandonné par décision de Seb (voir les décisions du 2026-11-06 dans « Onboarding & Product Tour »).]
- (nnnnnn) Catalogue (données en base, non vérifiées dans le code) : unité « piece » sans accent pour Citron et Concombre, catégorie « boisson » pour « ail » ; à confirmer avec Seb.
- (oooooo) Pack exemple : les 3 éléments d'agenda injectés n'ont pas `_source: 'example'` (`server/routes/onboarding.js` l.92-107). Une future action « Supprimer les exemples » ne les retrouvera pas par ce marqueur : à ajouter côté serveur pour les futures inscriptions ; pour les comptes déjà créés, à décider. [Mis à jour le 2026-11-06 : décision de Seb : action « Supprimer les exemples » abandonnée.]
- (pppppp) Fiche : « Sauvegarder » n'a pas d'état « en cours » (double clic = deux requêtes).
- (qqqqqq) Fiche : en modification, le lien « ← Retour » affiche l'avertissement générique avant de quitter, avec un autre texte que la confirmation d'« Annuler ».
- (rrrrrr) Ingrédients : quatre boutons pour la même action (« + Ajouter » de l'en-tête, deux « + Ajouter un ingrédient » en pointillés, bouton flottant).
- (ssssss) Création de fiche : les erreurs passent par `alert()` (« Le nom est obligatoire. », « Erreur lors de la sauvegarde. ») et non par un message.
- (tttttt) Responsive : chantier important (Seb : « beaucoup de travail »). Audit en lecture seule prévu après les mini-modifications, avec captures d'écran de téléphone de Seb. Points déjà repérés : filtres de `Recettes.jsx` construits comme ceux d'Ingrédients (même défaut possible, non vérifié) ; Ingrédients sans écran de chargement (la mise en page change quand les données arrivent). [Mis à jour le 2026-11-08 : l'audit (dernière étape prévue, lecture seule) devra couvrir les nouveaux écrans de l'onboarding sur téléphone, en particulier les écrans 3 et 4, longs.] [Mis à jour le 2026-11-10 : le chantier responsive téléphone est documenté dans « Responsive téléphone et tablette ». Reste ouvert : onboarding sur téléphone (non vérifié dans ce chantier), tableau principal d'Ingrédients, tablette réelle, et les décisions en attente listées dans cette section.]
- (uuuuuu) Visite guidée sur téléphone : le menu est fermé par défaut, les cibles de la visite ne sont pas visibles, la fenêtre reste centrée (`side: 'over'`) ; non testé sur téléphone. Voir aussi la case « Vérifier le déclenchement correct du product tour sur mobile » de la checklist.
- (vvvvvv) Visite guidée : `allowClose: false` alors que chaque étape demande le bouton « close » : le ✕ s'affiche (captures du 2026-11-05) ; son fonctionnement n'a pas été testé.
- (wwwwww) Visite guidée : la navigation entre les pages repose sur des `setTimeout` de 400 ms ; si la page met plus longtemps à s'afficher, la visite peut passer à l'étape suivante avant.
- (xxxxxx) Visite guidée : `onboarding_done` est enregistré dans `localStorage` à la fin de la visite quelle que soit la façon dont elle se termine (`onDestroyed`), y compris si elle est interrompue.
- (yyyyyy) Visite guidée : la largeur de l'écran (seuil mobile, 768 px) est lue une seule fois au lancement de la visite.
- (zzzzzz) Onboarding : les réponses restent dans l'état React jusqu'à l'écran 5 ; un rechargement de la page ou une fermeture de l'onglet en cours de route fait repartir de l'écran 1 avec tout à ressaisir. [Mis à jour le 2026-11-08 : non traité ; 6 écrans depuis ONBOARD-8, avec toutes les réponses obligatoires : la perte est plus pénible.]
- (aaaaaaa) Pack exemple : l'injection (`server/routes/onboarding.js`) n'est pas faite d'un seul bloc ; un échec en cours de route laisse en base ce qui est déjà inséré sans écrire `examplePackChoice`, et un nouveau clic refait toute l'injection (doublons possibles). Après un rechargement, choisir « Créer avec mes propres données » alors que le pack a déjà été injecté écrit `examplePackChoice: 'blank'` (valeur incorrecte dans le CRM).
- (bbbbbbb) Onboarding : `role`, `objectifs`, `nbPlats` et `sourceDecouverte` ne sont relus que par la fiche client du CRM (`Admin.jsx`) ; le produit ne les utilise pas. [Mis à jour le 2026-11-08 : de même `gestionFiches` et `gestionFichesAutre` (ONBOARD-10) ; toutes les réponses sont désormais visibles dans le bloc « Profil onboarding » du CRM, but décidé par Seb (connaître l'avatar client).]
- (ccccccc) Serveur : `users.food_cost_cible` (30, écrit à l'inscription dans `server/routes/auth.js`) n'est relu nulle part ; la valeur utilisée est `foodCostCible`. [Mis à jour le 2026-11-08 : de même `users.tva_defaut` (10, écrit à l'inscription) ; la TVA utilisée est `parametres.tva`.]
- (ddddddd) Onboarding : `finish()` appelle `onComplete()` sans l'attendre avant `navigate('/')` ; passage probable et invisible par `/onboarding` avant l'arrivée sur `/` (non vérifié dans un navigateur).
- (eeeeeee) Onboarding : si `PUT /api/auth/profil` échoue à l'écran 5, le bouton redevient actif sans aucun message. [Mis à jour le 2026-11-08 : écran 6 depuis ONBOARD-8 ; un 400 de validation (TVA, gestion des fiches) serait lui aussi silencieux.]
- (fffffff) Comptes créés avant ONBOARD-5 dont le nom d'établissement a pu être écrasé par une chaîne vide : non réparés, à vérifier dans le CRM.
- (ggggggg) `App.jsx` : les routes `/cgu`, `/politique-confidentialite` et `/mentions-legales` déclarées dans les branches qui suivent les `return` des pages publiques (non connecté, e-mail non vérifié, onboarding, application) ne sont jamais atteintes.
- (hhhhhhh) Serveur : `PUT /api/auth/profil` ne valide ni `sourceDecouverte`, ni `role`, ni `objectifs`, ni `nbPlats`, ni `typeEtablissement` (envoyé aussi par Paramètres depuis PARAM-PROFIL-1), ni `prenom`, ni `foodCostCible` (seuls `tva`, `gestionFiches` et `gestionFichesAutre` le sont). Non traité.
- (iiiiiii) Onboarding : « ← Retour » reste visible pendant « Créer avec mes propres données » (`chooseBlank` sans état de chargement) : un clic sur Retour avant la réponse ramène à l'écran 4, puis la réponse fait passer à l'écran 6 (déduit du code, non testé dans un navigateur). Non traité.
- (jjjjjjj) Textes en double, à garder alignés à la main : libellés de TVA (`TVA_OPTIONS` d'`Onboarding.jsx` et options de `Parametres.jsx`), cibles par type (`FC_PRESETS` et `TYPE_FC`), liste des six types, quatre réponses de gestion des fiches (`Onboarding.jsx` et `GESTION_FICHES` de `server/routes/auth.js`). Non traité.
- (kkkkkkk) Paramètres : les messages de l'indicateur sont préfixés par « — » ; le message vert gastro s'affiche « — Excellent pour un gastro — marges très confortables » (deux tirets). À reprendre avec la lecture des « — » des textes visibles (recommandation de Claude du 2026-11-05).
- (lllllll) Code et champs morts : `FicheTechnique.jsx` l.554-560 (`prixVente`, `prixVenteTTC`, `foodCost`, `coeff` et `fcColor` ne servent à rien ; dans ces lignes, seuls `pvHTSuggere` et `pvTTC` sont affichés) ; fonction `prixSuggereTTC` (`utils.js`) ; champs `users.food_cost_cible` et `users.tva_defaut` (voir (ccccccc)). Non traité.
- (mmmmmmm) Anciennes données : le champ `recettes.prixVente` (présent dans `server/data/recettes.json`, données d'avant MongoDB) était traité comme HT (code mort de `FicheTechnique.jsx`), mais il sert de repli de prix TTC à l'ajout d'une fiche à une carte. Non vérifié : en reste-t-il en production ?
- (nnnnnnn) Ingrédients, « Appliquer » du rapport d'impact : échec silencieux (aucun message, bouton toujours visible) ; colonne « PV actuel TTC » non rafraîchie après application. Non vérifié : l'import d'une facture met-il à jour les lignes d'ingrédients des fiches, ou seulement le catalogue ?
- (ooooooo) Paramètres : un nom d'établissement vidé est enregistré vide dans `users` et aucun événement `profil_modifie` n'est envoyé : le menu garde l'ancien nom. Au chargement suivant de Paramètres, le nom de repli (« Mon Restaurant ») est affiché puis réenregistré par la sauvegarde automatique (constaté par Seb pour « Mon Restaurant » ; enchaînement déduit du code). Non traité.
- (ppppppp) `PUT /api/auth/profil` : une valeur non textuelle pour `gestionFiches` reçoit le message « … 100 caractères au plus. » (refus correct, message trompeur) ; le champ « Lequel ? » a `autoFocus`, qui ouvre le clavier d'un coup sur téléphone (comme le champ « Autre » des objectifs). Non traité.
- (qqqqqqq) Aide (`Aide.jsx` l.11) : « Définissez votre food cost cible et votre TVA pour des calculs précis. » Laissé tel quel (reste vrai depuis TOUR-TEXTE-1).
- (rrrrrrr) Paramètres : l'aide sous « TVA sur vos ventes » (`Parametres.jsx` l.251) mentionne encore les achats : « En cas de doute sur votre taux, demandez à votre comptable. La TVA de vos achats (vin de cuisson, par exemple) ne change pas votre food cost : il est calculé hors taxes. », alors que la décision « texte centré sur vos ventes » a été appliquée à l'onboarding. À confirmer avec Seb.

> Toujours ouverts parmi les points rappelés le 2026-10-15 (déjà notés ci-dessus) : redirection de `cloveria-fichetech.vercel.app` (cc) ; `envoyerRelance`/`envoyerLifecycle` ignorent l'erreur Resend (aa, corrigé depuis par RESEND-1) ; `Parametres.jsx` sans contrôle `res.ok`, clé admin en `sessionStorage`, `PUT /profil` sans contrôle de `deleted` (ee) ; échec silencieux de l'insertion des documents dans `ia.js` (« `.catch(() => {})` silencieux ») ; région Vercel non vérifiée (« Infrastructure et réglages hors code »).

### Règle de rétention et effacement automatique (décision du 12-13 octobre 2026)
- Effacement 60 jours après `abonnementTermineLe` ou `trialEndDate` (essai non converti = `subscriptionStatus: 'trial'` sans `stripeCustomerId`). Jamais pour un compte `lifetime`, `betaAccess`, demo, `active`, `deleted`, `disabled`, ni `past_due` en délai de grâce (implémenté par S11/S12, voir « Corrigé »). Le customer Stripe est conservé (historique de facturation, S9). Factures émises conservées 10 ans (fait de gestion, non vérifiable depuis le code).
- Un ancien client qui se réinscrit avec la même adresse (après effacement S10) repart de zéro : aucune donnée n'est restaurée, confirmé par `server/routes/auth.js` (`POST /register` ne retrouve aucun compte existant une fois le document `users` effacé).

### État d'activation (S11/S12, au 2026-10-20, mis à jour le 2026-10-27)
- `PREVENANCE_EFFACEMENT_ACTIVE` et `PURGE_MODE` : en l'absence de ces variables, le code retombe toujours sur le mode le plus sûr (simulation) — confirmé par `index.js`/`purgeComptes.js`. Vérifié par Seb le 2026-10-27 dans le tableau de bord Render : `PREVENANCE_EFFACEMENT_ACTIVE` et `PURGE_MODE` sont absentes, donc simulation.
- État du CRM admin au 2026-10-27 : 6 comptes, dont 3 comptes lifetime (clients réels, jamais effacés) et 3 comptes de test (un résilié, deux en essai). Dates indicatives de décision : la prévenance concernerait le compte de test résilié vers le 7 décembre 2026 si sa fin d'abonnement date du 23/10 (date exacte `abonnementTermineLe` non vérifiée), et les deux essais vers le 21 décembre ; activation à décider par Seb avant ; un rappel est prévu le 2026-11-30.
- Ordre d'activation retenu (2026-10-15) :
  1. Textes légaux alignés sur le comportement réel — **fait** (P1, P1b, CGU `b17186d`).
  2. Effacement réel depuis l'écran admin — **fait** (A1, A2, A3).
  3. Acceptation des CGU vérifiée côté serveur — **fait** (CGU-2, CGU-3).
  4. Notification interne de suppression sans l'adresse du client — **fait** (NOTIF-1, `6e81825`).
  5. Effacement des données orphelines et des comptes archivés — **fait** le 2026-10-15 (ORPHELINS-1, ADMIN-4).
  6. Sauvegardes MongoDB Atlas — **décidé** : pas de sauvegardes en M0, déclencheurs de passage en M10 (voir « Infrastructure et réglages hors code »). Export manuel disponible depuis BACKUP-1 (`fb6b7b5`) : voir « Sauvegarde manuelle (BACKUP-1) ».
  7. Migration S13 des comptes déjà résiliés sans `abonnementTermineLe` — S13 sans objet (décision de Seb, 2026-10-23) : le CRM admin du 2026-10-23 montre 7 comptes (trial et lifetime), aucun cancelled, past_due ni active, aucun compte archivé ; les comptes résiliés après S11 reçoivent abonnementTermineLe par le webhook Stripe. À rouvrir si un compte résilié avant S11 était découvert.
  8. Mentions légales et SIRET — à faire.
  9. Test réel Stripe de bout en bout sur un vrai abonnement payant — **fait** le 2026-10-20 (voir « Test réel de bout en bout (2026-10-20) »).
  10. `PREVENANCE_EFFACEMENT_ACTIVE=true`.
  11. Au moins 10 jours plus tard, `PURGE_MODE=reel`.
- Ne pas activer sans accord explicite de Seb.

### Six décisions pour les textes légaux (2026-10-13)
1. Construire la purge (S11, S12) avant de réécrire les textes légaux.
2. Droit à la portabilité/accès traité par export manuel sur demande (pas de route d'export automatisée — confirmé, aucune route de ce type trouvée dans `server/`).
3. Case CGU vérifiée côté serveur (avec date d'acceptation) — fait (CGU-2, `265e70d`).
4. Google Fonts à ajouter à la liste des prestataires (`PolitiqueConfidentialite.jsx`, section 5) — fait (P1, `5123e67`).
5. Notification interne de suppression (`notifierSuppressionCompte`) sans l'adresse du client (date + statut abonnement Stripe oui/non) — fait (NOTIF-1, `6e81825`, cf. point (v)).
6. Factures émises conservées 10 ans (cohérent avec `PolitiqueConfidentialite.jsx:114`, déjà ce texte).

### Audit des textes légaux (fait le 2026-10-13)
Points identifiés le 2026-10-13 (les numéros de ligne renvoient à l'état du 2026-10-13, sauf la ligne 28 dont les numéros de ligne renvoient à l'état du 2026-10-26) et leur traitement :
- `CGU.jsx:51` (30 jours après l'essai) et `:69` (conservation 12 mois) ; Article 8 (`:88-91`, partage avec des tiers vs sous-traitance Anthropic) ; Article 10 (`:98-101`, « délai raisonnable ») — **traités** par la mise à jour des CGU (`b17186d`).
- `PolitiqueConfidentialite.jsx:74` (factures « supprimées après analyse », faux) ; `:87` (« analyse agrégée et anonymisée des usages », aucun code correspondant trouvé) ; `:111-114` (durées de conservation) ; `:121-124` (droits d'accès/portabilité non automatisés) ; `:137` (journalisation des accès serveur, aucun système trouvé dans le code applicatif) ; `:142` (parle de « cookies » d'authentification alors que l'app utilise `localStorage`, pas de cookie) — **traités** par P1 (`5123e67`) et P1b (`4e12663`).
- Ajouter Resend et Google Fonts à la liste des sous-traitants (`PolitiqueConfidentialite.jsx`, section 5) — **fait** (P1).
- Mentions légales : ajouter MongoDB Atlas (absent de la section Hébergement, qui ne liste que Render et Vercel) ; harmoniser les dates de mise à jour (CGU et Politique : désormais « octobre 2026 » ; Mentions légales : « mai 2026 ») — **non fait** : mentions légales non réécrites, en attente du SIRET (de même pour la section 1 de la Politique, « édité à titre individuel »).
- Ajouter une clause article 28 RGPD (sous-traitance) adaptée à un SaaS traitant le contenu des clients — **fait** (CGU, article 12, `b17186d`).

### Infrastructure et réglages hors code (2026-10-13, non vérifiable depuis le code)
- Render : région Frankfurt (plan payant 7 $/mois). MongoDB Atlas : AWS Paris (eu-west-3), statut de sauvegarde « Backups Inactive » (décidé le 2026-10-15, voir ci-dessous). Région Vercel : à vérifier. Stripe : langue du portail client et de Checkout réglée sur Français.
- SIRET : pas encore obtenu (dossier micro-entreprise à déposer sur formalites.entreprises.gouv.fr) ; `MentionsLegales.jsx` indique « en cours d'immatriculation », cohérent avec cet état. Pas de facturation avant dépôt. Statut TVA (franchise ou non) à confirmer. Décisions de Seb (2026-10-14/15) : dossier déposé en dernier, puis communication pendant les ~10 jours d'attente ; délai SIRET 8 à 15 jours. Un client peut s'abonner et payer dès l'inscription (Checkout sans jour d'essai, vu en réel le 2026-10-20, cf. (uu)) : il peut donc payer avant la réception du SIRET.
- Mesure de la base (2026-10-15, lecture seule) : base `cloveria` ≈ 22 Mo de données / 27 Mo de stockage ; les documents importés (`documents_ventes`, `documents_factures`, `documents_fiches`) pèsent en moyenne 0,3 à 0,7 Mo chacun et représentent l'essentiel ; le compte démo occupe environ 87 % des données. Atlas affiche environ 138 Mo sur 512 Mo : l'écart est probablement dû aux bases internes du cluster (déduction, non vérifiée dans Data Explorer).
- Atlas — décision de Seb (2026-10-15) : cluster M0 gratuit (512 Mo, région AWS Paris) ; aucune sauvegarde n'est possible en M0 (l'onglet Backup ne propose que « Upgrade cluster for daily/continuous backups ») ; Seb ne passe pas en M10 payant tant qu'il n'a pas de revenu. Déclencheurs retenus pour passer en M10 : premier client payant, ou taille des données ≥ 70 % dans Atlas. Au passage en M10, limiter la rétention des sauvegardes (Backup Policy) à environ 30 jours et ajouter une phrase à la Politique de confidentialité sur la durée de conservation des sauvegardes. À faire par Seb : créer une alerte Atlas sur la taille des données (70 à 80 %). Tant qu'aucune sauvegarde ni export n'est conservé, aucune phrase sur les sauvegardes n'est nécessaire dans la Politique. Cette condition n'est plus remplie depuis BACKUP-1 (des exports peuvent être conservés) : voir (jjjj). Filet de sécurité : script d'export manuel, fait depuis BACKUP-1 (`fb6b7b5`) (exports à garder hors dépôt, supprimés sous 30 jours) : voir « Sauvegarde manuelle (BACKUP-1) ».

#### Sauvegarde manuelle (BACKUP-1)
- Scripts `server/scripts/exporter-base.js` et `server/scripts/restaurer-base.js` (BACKUP-1, `fb6b7b5`), hors application, sans `getDb()` (connexion directe par `MongoClient`). Commandes, depuis `server/` :
  - export : `node scripts/exporter-base.js [--sortie <dossier>]` (lecture seule : `listCollections` et `find`) ;
  - simulation hors ligne, sans connexion : `node scripts/restaurer-base.js <dossier>` (manifeste, SHA-256, nombre de lignes, relecture EJSON) ;
  - restauration réelle : `node scripts/restaurer-base.js <dossier> --cible cloveria_restoretest --reel` (seuls les noms commençant par `cloveria_restoretest` sont acceptés ; `cloveria` exige en plus `--confirmer-production`, et la base cible doit être vide) ;
  - suppression de la base de test : `node scripts/restaurer-base.js --supprimer cloveria_restoretest` (simulation), puis avec `--reel` (`drop()` de chaque collection ; `cloveria` toujours refusé).
- Dossier de sortie par défaut : `<répertoire personnel>/cloveria-backups`, sous-dossier `cloveria-AAAA-MM-JJ-HHMM`. Refus (avant connexion) d'un dossier situé dans le dépôt, d'un chemin contenant « OneDrive », ou d'un sous-dossier déjà existant. `.gitignore` ignore aussi `cloveria-backups/` et `*.ejson`.
- Format : un fichier `<collection>.ejson` par collection, EJSON canonique, un document par ligne, `_id` conservés ; `manifeste.json` avec, pour chaque collection, le fichier, le nombre de documents et le SHA-256. Jetons exclus de `users` : `emailVerificationToken`, `emailVerificationExpiry`, `passwordResetToken`, `passwordResetExpiry`.
- Contenu sensible : e-mails, hachages de mots de passe, identifiants Stripe, factures et autres documents en base64 (`documents_*`).
- Limites connues : les comptes restaurés n'ont plus de jeton de vérification ni de réinitialisation ; suspendre le service Render avant une restauration en production (`getDb()` sème des données d'exemple dans une collection vide) ; pas de fusion, donc pas de restauration après une perte partielle ; seuls les dossiers contenant « OneDrive » sont détectés comme synchronisés ; l'export lit les collections l'une après l'autre, ce n'est pas un instantané cohérent.
- Constats du 2026-10-27 (rapportés par Seb) : l'onglet Backup d'Atlas ne propose que « Upgrade cluster for continuous backups / daily backups », donc aucune sauvegarde sur ce M0 ; test réel de bout en bout : export de 13 collections et 577 documents (7 comptes), simulation hors ligne OK, restauration réelle dans `cloveria_restoretest` conforme au manifeste, base de test supprimée ; disque de la machine d'export chiffré (déclaré par Seb).
- Décision de Seb (2026-10-27) : rester en M0 (M10 jugé trop cher ; estimation ≈ 58 $/mois d'après une source tierce, non vérifiée sur la page officielle). La règle du 2026-10-15 (passage en M10 au premier client payant ou à 70 % de taille) n'est pas modifiée.
- **Pratique recommandée (non décidée)** : export hebdomadaire, et avant toute opération risquée (suppression en masse, activation de `PURGE_MODE` ou de la prévenance) ; conserver les 4 derniers exports ; supprimer les exports de plus de 30 jours.
- Engagement public (BACKUP-2b, `9064484`) : chaque export doit être supprimé au plus tard 30 jours après sa création (Politique, sections 6 et 7). L'export du 2026-10-27 (09:51) contient de vraies données personnelles : à supprimer avant le 2026-11-26. La fréquence des exports (hebdomadaire, 4 derniers conservés) reste une pratique recommandée, non décidée.
- Limite connue : aucune trace d'un compte supprimé ne subsiste (`deletedAt` est supprimé avec le document `users` ; aucune collection de traces ; la notification de suppression ne contient ni id ni e-mail). Après une restauration en production, les comptes supprimés depuis l'export réapparaîtraient. Une phrase « les comptes supprimés seraient supprimés à nouveau » n'a donc volontairement pas été publiée dans la Politique. Évolution possible, non décidée : trace minimale (id + date de suppression), à déclarer alors dans la Politique.
- Base de l'analyse : le RGPD ne fixe aucun délai pour les sauvegardes ; le CEPD (rapport CEF 2025 sur l'effacement, §4.2.6) attend des procédures pour réappliquer les effacements après restauration et demande de pouvoir démontrer l'effacement. Analyse non validée par un juriste.

---

## Réglages hors code (tableaux de bord)

> Décrit d'après les écrans vus le 2026-10-09 et le 2026-10-12 (et le 2026-10-20 pour la Console Anthropic) ; à revérifier si modifié depuis.

- **Anthropic** : limite de dépense mensuelle 25 $, notification e-mail à 10 $, recharge automatique paramétrée (seuil 5 $, solde ramené à 15 $). Au 2026-10-20 (Console Anthropic, clé API de CloverIA sur Render) : coût d'IA actuel négligeable (0,21 $ sur la clé `cloveria-fichetech`) ; un échec de rechargement automatique (paiement refusé sur la carte de la Console) a été signalé par e-mail à Seb le 2026-10-20 ; ce refus venait d'un bug côté banque, réglé : plus de carte à réparer ; solde de crédits 0,49 $ à cette date. Avant la communication : racheter un petit solde, réactiver le rechargement automatique, conserver la limite mensuelle de 25 $, identifier les deux autres clés (`cloveria-leadmagnet`, `secret key`). Aucune valeur de clé dans ce fichier.
- **Stripe** : endpoint webhook « CloverIA Webhook Live » avec 5 événements ; nouvelles tentatives de paiement par carte : Smart Retries, 8 fois sur 2 semaines, puis annulation de l'abonnement ; e-mails clients : reçus de paiements réussis et remboursements activés, langue par défaut français ; portail client configuré (annulation à la fin de la période, motif demandé) — réglage « annuler à la fin de la période de facturation » redéclaré par Seb le 2026-10-15 ; en mode réel, le test du 2026-10-09 a montré une annulation programmée à la fin de la période depuis le portail.
- **Render** : plan payant 7 $/mois (0,5 CPU, 512 Mo) depuis le 2026-10-12 ; maintenance annoncée le 2026-10-14 à 3 h.
- **Hostinger** : domaine cloveria-pro.fr actif, expiration 2027-05-20, renouvellement automatique activé (vu le 2026-10-12) ; des e-mails d'hameçonnage imitant Hostinger ont été reçus (septembre et octobre 2026, expéditeurs sans rapport avec Hostinger) — ne jamais agir depuis un e-mail, passer par l'espace Hostinger.

---

## Bugs connus

| # | Description | Impact | Contournement |
|---|---|---|---|
| 1 | **[Corrigé — ALLERG-5, commit `56a8747`] `bar` absent du scan allergènes auto** : mot trop ambigu (bar = établissement). **ALLERG-5** : `bar` est maintenant détecté (poisson), avec faux positifs possibles sur le lieu « bar ». | N/A — corrigé (ALLERG-5). | — |
| 2 | **[Corrigé — ALLERG-2, commit `849b224`] `vin` absent du scan sulfites** : risquerait de matcher dans "vinaigre". Seuls "vinaigre balsamique" et "vinaigre de vin" déclenchent sulfites. **ALLERG-2** : sulfites contient `vin` et `vinaigre` (mot entier). | N/A — corrigé (ALLERG-2). | — |
| 3 | **[Corrigé — ALLERG-2/2b, commits `849b224`, `35e25fe`] Allergènes détectés en editMode non sauvegardés immédiatement** : le scan dans EtapesEditor met à jour `form.allergenes` mais la sauvegarde MongoDB n'arrive qu'au clic "Sauvegarder". En mode lecture, le toggle badge sauvegarde immédiatement. **ALLERG-2/2b** : plus de détection en continu pendant la frappe des étapes ; voir « Allergènes ». | N/A — corrigé (ALLERG-2/2b). | — |
| 4 | **Render cold start** [Corrigé — 2026-10-12] : backend en plan gratuit, peut mettre 30-60 s à répondre après inactivité. | Gênant en démo — première requête lente. | Corrigé le 2026-10-12 : service passé au plan payant 0,5 CPU / 512 Mo à 7 $/mois (plus de mise en veille). Surveiller la mémoire dans Metrics (imports de fichiers de 10 Mo en simultané). |
| 5 | **[Corrigé — S4, commit `61fc55e`] Isolation données démo** : les ingrédients du compte `demo` étaient visibles par tous les utilisateurs connectés (comportement voulu à l'origine, mais revu pour une isolation stricte). | N/A — corrigé. | — |
| 6 | **Quadrants BCG non recalculés en édition** (Sprint D) : modifier les quantités depuis la vue consultation met à jour `validatedData` mais ne relance pas l'algorithme BCG. Les quadrants affichés restent ceux du dernier import complet. Depuis MENU-ENG-1b (`0de8755`), la consultation recalcule à l'affichage les marges et les quadrants à partir des valeurs enregistrées ; à vérifier en production pour une quantité modifiée. | Mineur — incohérence visuelle si les quantités éditées changeraient de catégorie. | Réimporter le fichier pour recalculer. |
| 7 | **Bouton "Modifier" masqué** (Sprint D) : si un rapport n'a que `extractedData` (brut IA, jamais validé) et pas de `validatedData`, le bouton d'édition n'apparaît pas. | Mineur — cas rare (import interrompu avant validation). | Aucun depuis l'UI. |
| 8 | **Pas de lien scan source sur anciens rapports** (Sprint E) : les rapports importés avant le déploiement de Sprint E ne portent pas `sourceDocumentId`. Le bloc "Document source" n'apparaît pas pour ces rapports. | Faible — informatif uniquement. | Aucun — limitation rétroactive. |
| 9 | **Fichiers base64 lourds sur mobile Safari** (Sprint E) : les images de prévisualisation embarquent le base64 complet en mémoire. Fichiers > 5 Mo peuvent causer des crashs sur mobile Safari. | Faible — usage Desktop majoritaire. | Éviter d'importer des scans > 5 Mo. |
| 10 | **[Corrigé — partiellement] Incohérence unité/prix ingrédients** (catalogue vs fiche technique) — commit `7a1ee78`. Unités officielles désormais : `g`, `kg`, `ml`, `L`, `pièce`, `c.s`, `c.c`. `botte`/`tranche` ne sont plus proposées pour les nouvelles lignes mais restent affichées pour les anciennes fiches (valeurs legacy préservées, non migrées). **Ce correctif ne couvrait que le frontend** — les prompts IA côté serveur n'étaient pas alignés (voir Sprint 1 ci-dessous). <br>**Sprint 1** (commit `b556585`) : les prompts `/structurer` et `/analyser-fiche` (`server/routes/ia.js`) sont désormais alignés sur les 7 unités officielles (`g`, `kg`, `ml`, `L`, `pièce`, `c.s`, `c.c`). Pour `pincée`, `gousse`, `feuille`, `tranche`, `sachet`, `botte` : aucune conversion inventée — la mention reste dans le nom (ex. "Ail (2 gousses)"), quantité à `0` (`/structurer`) ou `null` avec `incertain: true` (`/analyser-fiche`). <br>**Sprint 2** (commit `c7d7c95`) : `conversions.js` normalise désormais l'unité avant recherche (espaces, minuscules, point final supprimé) et ajoute l'alias `gr`. Exporte `estUniteConnue()` (pas encore utilisée ailleurs). Une unité toujours inconnue après normalisation retombe toujours sur le facteur `1`. | N/A — corrigé pour la partie frontend + prompts IA ; voir bugs #11-27 pour les points encore ouverts. | — |
| 11 | **[Corrigé — Sprint 3, commit `e16f136`] Ligne à quantité 0 associée au catalogue sans signal visuel** : une ligne de fiche avec `quantite: 0` mais `prixUnitaire` renseigné via association catalogue affiche `0,00 EUR` sans avertissement — le `⚠️` de `FicheTechnique.jsx` ne couvre que `prixUnitaire === 0`, jamais une quantité nulle. **Sprint 3** : un `⚠️` « Quantité à compléter » a été ajouté à côté de la quantité dans `FicheTechnique.jsx`, `NouvelleRecette.jsx` et `SousRecettes.jsx`, et une ligne « ⚠️ Total incomplet : N ligne(s) à compléter » s'affiche désormais sous les totaux de `FicheTechnique.jsx` dès qu'au moins une ligne est concernée. | N/A — corrigé (Sprint 3). | — |
| 12 | **Unité inconnue = facteur 1 silencieux** dans `convertirEnUniteBase()` (`conversions.js`). Après normalisation (Sprint 2), une unité toujours non reconnue (ex. `"carton"`) n'empêche aucun calcul — elle est traitée comme si elle valait déjà l'unité de référence (kg/L/pièce), sans erreur ni avertissement. **Sprint 3** : les unités vides, inconnues ou approximatives (`tranche`, `botte`, `pincée`, `gousse`, `feuille`, `sachet`, `bouquet`, `boîte`) sont désormais signalées visuellement via `uniteAVerifier()` (`conversions.js`) dans `FicheTechnique.jsx`, `NouvelleRecette.jsx` et `SousRecettes.jsx`. Le calcul lui-même n'a pas changé : une unité inconnue retombe toujours sur le facteur `1` dans `convertirEnUniteBase()`. | Modéré — un écart d'unité non couvert peut fausser silencieusement un coût ; le signal visuel aide à le repérer mais ne corrige pas le calcul. | Vérifier les lignes marquées `⚠️ Unité à vérifier`. |
| 13 | **4 tables d'unités codées en dur hors `conversions.js`** : `baseUnit()` dans `FicheTechnique.jsx` et `Ingredients.jsx` (dupliquée à l'identique), `CONV` dans `IngredientAutocomplete.jsx` et `SousRecettes.jsx`. Elles ne bénéficient pas de la normalisation ajoutée en Sprint 2 (casse, espaces, point final). **Depuis le Sprint 9** (`ee73ccd`), une 3ᵉ copie existe côté serveur, `server/lib/conversions.js` — nécessaire car Render n'autorise aucun import hors de `server/` ; synchronisée manuellement et vérifiée par `node server/scripts/verifier-conversions.js` (non automatique). **Depuis le Sprint 12** (`f8ffb88`), la règle de prix de `sous_recettes.js` (le catalogue écrase toujours) est également dupliquée dans `prixLigneSousRecette` (`recettes.js`) — 2 copies à garder alignées. [Mis à jour le 2026-11-03 : `baseUnit` a une copie supplémentaire dans `client/src/utils.js` (DASH-3, `747a77e`), importée par `Dashboard.jsx` et `NouvelleRecette.jsx`.] | Modéré — incohérence potentielle entre l'affichage/calcul de ces endroits et le reste de l'application pour une unité mal formatée ou une règle modifiée d'un seul côté. | Aucun — contournement = toujours saisir les unités dans leur forme canonique exacte, et relancer le test de cohérence après toute modification de `conversions.js`. |
| 14 | **[Corrigé partiellement — commit `66fde6a`] `matchIngredientPrice()` (`ia.js`) : match exact uniquement** — un nom modifié comme `"Ail (2 gousses)"` ne retrouve pas le prix catalogue de `"Ail"`. Cas diagnostiqués : apostrophe typographique (`'` vs `’`) et ligatures `œ`/`æ` non gérées par l'ancienne `normalize()` — causes désormais corrigées : `normalize()` gère les apostrophes typographiques, les ligatures `œ`/`æ`, et les espaces multiples/de bord. **Reste ouvert** : les noms avec une mention entre parenthèses (ex. `"Ail (2 gousses)"`) ne matchent toujours pas — volontairement non traité (aucun matching partiel/substring) ; le singulier/pluriel n'est volontairement pas géré non plus (risque de collision avec des mots se terminant naturellement par `s` : ananas, cassis, radis). | Modéré à élevé selon fréquence — prix catalogue non appliqué silencieusement. | Vérifier et compléter manuellement le prix pour les noms avec parenthèse ou mismatch singulier/pluriel. |
| 15 | **`ImportFicheModal` — perte du nom d'origine et ingrédients parasites** : l'association à un ingrédient existant remplace le nom de la ligne par celui du catalogue (la mention d'origine, ex. "(2 gousses)", est perdue) ; l'option par défaut "Créer sans prix" crée un nouvel ingrédient catalogue pour chaque nom à parenthèse non associé manuellement. | Modéré — pollution progressive du catalogue, perte d'information de quantité d'origine. | Vérifier le catalogue après chaque import de fiche IA ; associer manuellement plutôt que laisser "Créer sans prix" par défaut. |
| 16 | **[Corrigé — S5, `d640173`] Aliases : création systématique et portée globale** : un alias est créé à chaque association dans `FicheTechnique.jsx`, y compris quand le nom source contient une quantité (ex. "Ail (2 gousses)" → "Ail") — alias à usage unique, jamais réutilisable pour une autre quantité. La collection `aliases` porte désormais `user_id` (isolation par utilisateur). **Reste ouvert** : les alias à usage unique continuent de s'accumuler, maintenant par utilisateur plutôt que globalement. | Faible — accumulation d'alias inutiles, désormais par utilisateur. | Aucun actuellement. |
| 17 | **`findSimilarInCatalog` (FicheTechnique) et le lookup `ingData` non synchronisés** : deux mécanismes de correspondance différents (l'un tolérant via substring, l'autre strict) peuvent désaccorder — l'avertissement "Ingrédient absent de la base — prix saisi manuellement" peut rester affiché sur une ligne pourtant déjà associée au catalogue. | Faible — trompeur visuellement, sans impact sur le calcul du coût lui-même. | Ignorer l'avertissement si le prix est confirmé correct par ailleurs. |
| 18 | **[Corrigé partiellement — Sprint 4, commit `bbdf126`] `matchIngredientPrice()` ne renvoie que le prix, jamais l'unité du catalogue** : une ligne en `g` associée (par nom) à un ingrédient catalogué en €/pièce est comptée avec l'unité de la ligne, pas celle du catalogue — aucune alerte sur ce décalage de famille (masse/volume/pièce). **Sprint 4** : un `⚠️` d'unité s'affiche désormais dans `FicheTechnique.jsx` quand la ligne et le catalogue sont de familles incompatibles (pièce contre masse ou volume), via `familleUnite()` et `famillesIncompatibles()` (`conversions.js`) ; l'infobulle indique les deux unités en cause. Ce signal n'est pas compté dans « Total incomplet ». **Limites** : masse contre volume volontairement non signalé (densité proche de 1 pour de nombreux liquides, aucun facteur de densité dans le code) ; absent de `NouvelleRecette.jsx` et `SousRecettes.jsx` (pas de recherche catalogue dans ces écrans) ; la recherche catalogue de `FicheTechnique.jsx` est insensible à la casse mais pas aux ligatures ni aux apostrophes (voir bug #17) — un nom comme « Œufs » face à « Oeufs » au catalogue n'est donc pas contrôlé ; les unités approximatives (`tranche`, `botte`, etc.) n'ont pas de famille et ne déclenchent que le signal « Unité à vérifier ». **Calcul** : sans signal masse/volume, une ligne en `ml` face à un catalogue en `g` est comptée comme si 1 ml = 1 g (quantité convertie en L × prix au kg). **ING-FICHE-2b** (`68096ad`) : l'infobulle du ⚠️ indique l'unité de la ligne, la base du prix du catalogue (au kg, au litre, à la pièce) et l'unité à utiliser ; règle inchangée, masse contre volume toujours volontairement non signalé. [Mis à jour le 2026-11-03 : `NouvelleRecette.jsx` cherche désormais dans le catalogue depuis ING-FICHE-3 (`19a80e2`), mais seulement pour l'étiquette d'unité, sans signal de famille.] | Modéré à élevé — coût potentiellement très faux sans aucun signal pour les croisements masse/volume ou pour les écrans non couverts. | Vérifier manuellement pour `NouvelleRecette`/`SousRecettes`, et pour tout croisement masse/volume. |
| 19 | **[Traité — Sprint 5, commit `aa40d5a`, comportement voulu] Pas de message indiquant qu'un prix de ligne associée au catalogue sera remplacé au rechargement** : le prix saisi dans une fiche technique est écrit en base à la sauvegarde, mais `enrichirLignesAvecCatalogue()` (`server/routes/recettes.js`, anciennement `enrichIngredients()` avant le Sprint 11) le remplace à chaque lecture par le prix du catalogue dès que celui-ci est non nul — **comportement intentionnel (décision de Seb), pas un bug en soi**. Le prix de la ligne ne sert que si l'ingrédient est absent du catalogue ou sans prix. **Sprint 5** : une note fixe s'affiche désormais en mode édition sous le tableau des ingrédients : « Le prix d'un ingrédient du catalogue se modifie dans la page Ingrédients. ». Depuis le Sprint 14 (`ab36acd`), le champ prix est grisé (`disabled`) pour les lignes de sous-recette suivies (`ligneSuivie`), dont le prix suit la sous-recette. Il reste modifiable pour les lignes du catalogue, dont la valeur saisie est remplacée au rechargement (la note du Sprint 5 l'indique) : un blocage fiable n'est pas possible pour le catalogue tant que la recherche catalogue du client (casse seulement) et celle du serveur (accents, espaces) peuvent diverger. | Faible — comportement voulu, information désormais visible. | Modifier le prix depuis la page Ingrédients, pas depuis la fiche technique. |
| 20 | **[Corrigé partiellement — ING-FICHE-1b, commit `23ee306`] `syncIngredientsToBase()` (`recettes.js`) crée des ingrédients catalogue avec `unite: ing.unite \|\| 'g'` et prix `0`** : l'étiquette d'unité du catalogue ainsi créée peut ne pas correspondre au prix saisi plus tard par l'utilisateur (ex. ingrédient auto-créé en `g` alors que le restaurateur le tarife naturellement à la pièce). **ING-FICHE-1b** : le prix de la ligne (déjà par unité de base) est recopié dans l'ingrédient créé s'il est > 0, que la ligne n'a pas de `sousRecetteId` et que son unité a une famille connue (`familleUnite` : masse, volume, pièce) ; sinon 0. L'unité reste `ing.unite \|\| 'g'`. Un ingrédient déjà au catalogue n'est jamais modifié (prix 0 compris). Les ingrédients créés sont renvoyés au client (`ingredientsCrees`) et annoncés par un toast. | Faible à modéré — contribue en amont à la création de catalogues avec une famille d'unité potentiellement arbitraire. | Vérifier/corriger l'unité de l'ingrédient créé automatiquement avant de saisir son prix dans la page Ingrédients. |
| 21 | **Aucune confirmation visible après "Sauvegarder" dans `FicheTechnique.jsx`** : le toast « Sauvegardé » n'existe que pour le flux "Associer" (`associerIngredient()`), jamais pour le bouton "Sauvegarder" principal. **Trois comparaisons de noms différentes coexistent** : `ia.js` `normalize()` (apostrophes, `œ`/`æ`, espaces), `recettes.js` `norm()` (accents NFD, espaces, mais pas `œ` ni apostrophes), recherche catalogue côté client dans `FicheTechnique.jsx` (casse uniquement). Cela peut afficher à tort « Ingrédient absent de la base — prix saisi manuellement » pour un nom que le serveur reconnaît pourtant (ex. « Café » contre « Cafe »), et pourrait empêcher une fiche créée par IA de suivre ensuite les changements de prix du catalogue (ex. « Œufs » contre « Oeufs ») — **cette dernière conséquence est une hypothèse non vérifiée**. | Faible à modéré — confusion possible sur l'état de sauvegarde, et signaux d'unité/prix potentiellement trompeurs selon le nom. | Vérifier l'enregistrement par un rechargement manuel ; recouper le nom catalogue en cas de doute. |
| 22 | **[Corrigé pour les lignes ajoutées depuis le Sprint 8 — Sprints 6 à 15] Sous-recettes non reconnues comme ingrédients du catalogue** : une ligne de fiche issue d'une sous-recette portant un `sousRecetteId` voit désormais son prix recalculé automatiquement depuis la sous-recette et son affichage cohérent (voir « Prix des sous-recettes dans les fiches », Sprints 6 à 15). Le libellé « EUR/g » de la page Sous-recettes est **corrigé — Sprint 13** (`c8240ec`). **Reste ouvert** : les lignes ajoutées avant le Sprint 8 n'ont pas d'identifiant et gardent un prix figé (aucun lien déduit du nom) — pour les rattacher, supprimer la ligne et la rajouter depuis la liste ; envisager un bouton « Relier ». | Faible pour les lignes récentes (identifiant présent) ; modéré pour les anciennes lignes (prix figé silencieusement, sans avertissement dédié depuis le Sprint 15). | Pour une ancienne ligne : supprimer la ligne et la rajouter depuis la liste des sous-recettes. |
| 23 | **Ingrédients catalogue fantômes créés avant le Sprint 7** : avant le Sprint 7 (`3b670d0`), ajouter une ligne de sous-recette dans une fiche créait automatiquement un ingrédient catalogue fantôme (même nom, prix 0) via `syncIngredientsToBase()`. **[Corrigé pour l'avenir — Sprint 7]** : la fonction lit désormais aussi les sous-recettes de l'utilisateur et ne crée plus ces entrées. | Faible — les entrées déjà créées restent en base, sans impact sur le calcul si leur prix reste à 0. | Supprimer manuellement les entrées fantômes existantes dans la page Ingrédients. |
| 24 | **Changement de famille d'unité de production d'une sous-recette** : si une sous-recette change d'unité de production vers une autre famille (ex. `g` → `piece`), les lignes de fiche qui la référencent avec leur unité d'origine retombent sur le comportement antérieur (catalogue puis prix de la ligne) dès le prochain chargement, car `memeFamilleUnite` renvoie faux côté serveur. | Faible à modéré — le prix affiché peut redevenir un prix figé sans avertissement dédié à ce cas précis. | Vérifier les lignes concernées après tout changement d'unité de production d'une sous-recette. |
| 25 | **Infobulle du champ prix désactivé (`disabled`) potentiellement invisible** : le `title` HTML d'un `<input disabled>` peut ne pas s'afficher au survol selon le navigateur/la plateforme (comportement natif variable). | Faible — information redondante avec l'étiquette d'unité affichée en lecture. | Se fier à l'étiquette affichée en lecture plutôt qu'à l'infobulle en édition. |
| 26 | **`IngredientAutocomplete` non alimenté en sous-recettes dans `NouvelleRecette.jsx`** : la prop `sousRecettes` n'est pas passée depuis `NouvelleRecette.jsx`, donc aucune sous-recette ne peut y être choisie ni suivie lors de la création d'une fiche. | Modéré — une sous-recette ne peut être liée qu'après création, depuis `FicheTechnique.jsx`. | Créer la fiche puis ajouter les lignes de sous-recette depuis `FicheTechnique.jsx` en mode édition. |
| 27 | **Liste de suggestions `IngredientAutocomplete` à la largeur du champ nom** : les noms longs de catalogue ou de sous-recette sont coupés visuellement dans le menu déroulant. [Mis à jour le 2026-11-03 : liste de suggestions élargie dans `NouvelleRecette.jsx` (ING-FICHE-3b, `fe5fe7f`), pas dans la fiche ni dans les sous-recettes.] | Faible — cosmétique. | Élargir la fenêtre ou vérifier le nom complet dans le catalogue/la liste Sous-recettes. |
| 28 | **[Corrigé — MENU-ENG-1b, commit `0de8755`] Marge unitaire Menu Engineering mélangeant TTC et HT** (constaté dans le code le 2026-10-26) : `client/src/pages/MenuEngineering.jsx` l.704-715 calculait `coutMat = coutPortionHT(rec)` (HT), `pv = m.prixVente \|\| rec?.prixVentePratiqueTTC \|\| 0` (prix du fichier de ventes, sinon prix pratiqué TTC de la fiche), puis `margeUnitaire: pv - coutMat` et `margeTotal: (pv - coutMat) * m.quantite`, ce qui surestimait les marges de la TVA de vente quand le prix est TTC. **MENU-ENG-1b** : marge unitaire = `prixVenteHT(prixVente, parametres.tva) − coutMat`, à l'import et au recalcul à l'affichage des rapports déjà enregistrés (`recalculerLigneMargeHT`), sans modification de la base ; voir « Menu Engineering ». | N/A — corrigé (MENU-ENG-1b). | — |
| 29 | **[Corrigé — MENU-ENG-2b, commit `eac1685`, validé en production le 2026-10-28] Message « ⚠ Urgent — vous perdez de l'argent à chaque vente » pour un plat sans prix de vente** : au calcul, `pv = m.prixVente \|\| rec?.prixVentePratiqueTTC \|\| 0` (`MenuEngineering.jsx`) ; quand ni la ligne de caisse (ou la saisie) ni la fiche n'ont de prix, `pv` vaut 0, la marge vaut −coût matière, donc négative ; le plat est alors classé « Poids morts » (`computeQuadrant`) et reçoit « ⚠ Urgent — vous perdez de l'argent à chaque vente ». Constaté dans le code et en production le 2026-10-27 sur deux plats du rapport du 08/10/2026. **MENU-ENG-2b** : un prix de vente ≤ 0 donne des marges `null`, le plat n'est pas classé, il est exclu des moyennes, du classement et du total, et il est signalé comme « Prix de vente manquant » ; voir « Menu Engineering ». | N/A — corrigé (MENU-ENG-2b). | — |

---

## Ce qui reste à faire

### Priorité haute
- [x] **Mentions légales** : page `/mentions-legales`
- [x] **Emails de relance essai** : séquence J+9 / J+12 / J+14 + post-essai J+2 / J+7 / J+15 / J+40
- [x] **Emails lifecycle** : J+4 (sans fiche), J+8 (sans fiche), J+4 post-vérification (onboarding incomplet)
- [x] **CRM Admin** : tableau, filtres, tri colonnes, fiche client drawer, accès à vie
- [x] **Lazy loading React** : `React.lazy()` sur les pages > 50KB (MenuEngineering, Ingredients, FicheTechnique, Cartes)
- [x] **Index MongoDB** : vérifier/créer index sur `users.id` dans Atlas
- [ ] Import/export CSV des ingrédients
- [x] Sprint 3 : signal visuel sur les lignes incomplètes (quantité 0 ou unité inconnue).
- [x] Diagnostic puis correction du matching de prix côté serveur (`matchIngredientPrice()` dans `ia.js`).
- [x] Message ou champ non modifiable sur le prix d'une ligne associée au catalogue (texte à valider avec Seb). (message : Sprint 5 ; champ grisé pour les lignes de sous-recette suivies : Sprint 14 ; reste modifiable pour les lignes du catalogue, voir bug #19)
- [x] Vérification de la famille d'unité (masse/volume/pièce) avant d'appliquer un prix catalogue. (Sprint 4, partiel : FicheTechnique uniquement, pièce vs masse/volume)
- [ ] Vérifier que l'IA convertit bien « cuillère à soupe » en `c.s` ou `ml` (cas observé : huile d'olive sortie à `0 g` sans mention).

### Priorité moyenne
- [ ] Recherche et filtres sur la liste des fiches (par catégorie, food cost, allergène présent)
- [ ] Export PDF de la carte complète (menu imprimable client)
- [ ] Indicateurs visuels fiches incomplètes dans la liste (sans prix, sans ingrédients)
- [ ] Historique des modifications d'une fiche (versioning léger)
- [ ] Section "Plat du jour" dans les cartes (mise en avant visuelle)
- [ ] Page Aide → lier le product tour aux vraies cibles DOM de chaque section
- [ ] `NouvelleRecette.jsx` et `SousRecettes.jsx` ont été alignés sur les unités officielles (`g`, `kg`, `ml`, `L`, `pièce`, `c.s`, `c.c`) lors du sprint unités/prix (commit `7a1ee78`), mais aucune migration des données existantes n'a été faite : certaines fiches anciennes peuvent encore contenir `tranche`, `botte` ou `piece` (sans accent) en base.
- [ ] Sprint 2b : supprimer les doublons de tables de conversion côté client (`baseUnit` dans `FicheTechnique.jsx`/`Ingredients.jsx`, `CONV` dans `IngredientAutocomplete.jsx`/`SousRecettes.jsx`) en les remplaçant par un import depuis `conversions.js` ; pour la copie serveur (`server/lib/conversions.js`, imposée par Render), s'appuyer sur `node server/scripts/verifier-conversions.js` pour valider l'alignement avant toute modification.
- [ ] Import de fiche (`ImportFicheModal`) : conserver le nom d'origine à l'association au catalogue, revoir l'option par défaut "Créer sans prix".
- [ ] Aliases : empêcher la création d'alias contenant une quantité, traiter les alias déjà créés en ce sens.
- [ ] Migration des unités legacy en base, après création d'un environnement isolé.
- [ ] Étendre le signal de famille d'unité à `NouvelleRecette.jsx` si besoin.
- [x] Diagnostic puis traitement des sous-recettes comme ingrédients (reconnaissance dans les fiches, prix suivi, faux avertissements, libellé "EUR/g") — Sprints 6 à 15.
- [ ] Bouton « Relier » pour associer une ancienne ligne de sous-recette (sans identifiant) à sa sous-recette, sans supprimer/rajouter la ligne.
- [ ] Élargir la liste de suggestions d'`IngredientAutocomplete` (bug #27).
- [ ] Harmoniser la comparaison de noms client/serveur/IA (fonction de normalisation commune).
- [x] Confirmation visible après le bouton "Sauvegarder" de `FicheTechnique.jsx` (texte à valider avec Seb). (Fait : BARRE-FICHE-2, `6d154d4`, toast « Sauvegardé » de 2 s, validé en production par Seb.)
- [ ] Décider si l'adresse technique `cloveria-fichetech.vercel.app` doit être désactivée ou redirigée vers `app.cloveria-pro.fr` (bug CORS silencieux).

### Priorité basse / idées
- [ ] QR Code allergènes (lien vers Format B en ligne) — le Format B (`exportAllergenesB`, version clients) n'est appelé nulle part aujourd'hui (code mort, voir (yyyy))
- [ ] Calcul commandes fournisseurs depuis un nombre de couverts prévu
- [ ] Multi-restaurants (1 compte = N établissements)
- [ ] Application mobile (PWA)

### Modifications diverses en attente
- [ ] Landing page : corriger le bug de remplacement des href footer par `/#` (source externe probable — extension navigateur ou service worker)
- [ ] Vérifier le déclenchement correct du product tour sur mobile (scroll + highlight)
- [ ] Ajouter `rel="noopener noreferrer"` systématiquement sur tous les liens externes `target="_blank"`
- [x] CORS : confirmer que `CORS_ORIGIN` est défini sur Render

### À vérifier, non confirmé
- [x] `JWT_SECRET` réellement défini sur Render — confirmé par Seb le 2026-10-01 ; depuis SEC1 (`1176ed5`), le serveur refuse de démarrer en production sans cette variable (la valeur de repli n'existe plus qu'à un seul endroit, `server/middleware/auth.js`, hors production)
- [x] `CORS_ORIGIN` défini sur Render en production — confirmé par Seb le 2026-10-01 (ajouté)
- [ ] Exécution effective des crons quotidiens (relances/lifecycle) — le service ne dort plus depuis le 2026-10-12 ; exécution réelle non vérifiée
- [x] Limite de stockage 512 Mo de MongoDB Atlas M0 — mesurée le 2026-10-15 : ≈ 22 Mo de données / 27 Mo de stockage pour la base `cloveria`, environ 138 Mo affichés par Atlas sur 512 Mo (voir « Infrastructure et réglages hors code »)
- [x] Quotas d'usage des appels IA (Anthropic) — aucun suivi/limite applicatif identifié — traité : quota mensuel par utilisateur, Sprint S7, d1ba0fe ; coût réel par appel non mesuré
- [x] Route Stripe portal (gestion abonnement côté client) — traité : Sprint S2c, 2e85441 ; testé le 2026-10-09 (ouverture du portail, retour vers /parametres, résiliation)
- [ ] Règle de purge RGPD des comptes archivés (soft delete) — délai de conservation non vérifié

---

## Règles de travail avec Claude Code

- Toujours **lire les fichiers concernés** avant de modifier
- **Scope lock** : préciser quels fichiers peuvent être modifiés dans chaque sprint
- Un seul repo à la fois (`cloveria-fichetech` ou `cloveria-landing`)
- Commit seulement sur demande, avec `git add` de chemins explicites (jamais `git add .` ni `-A`) ; push séparé, demandé explicitement
- Ne jamais modifier le design, les textes produit ou les données sans validation explicite
- Prompt en langage naturel — un sprint = une chose bien délimitée
