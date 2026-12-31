# Webpulse — Espace admin de contrôle de sécurité (Cloudflare Access + Pages Functions)

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

> Ce dépôt présente le travail réalisé, **sans le code source** (le site Webpulse reste privé).
> This repository documents the work done, **without the source code** (the Webpulse site stays private).

---

## 🇫🇷 Français

### En résumé : 7 protections construites moi-même
En plus d'une dizaine d'outils Cloudflare que j'ai activés et réglés (HTTPS forcé, HSTS, DNSSEC, SPF/DMARC, connexion par code, coffre à secrets), j'ai **construit moi-même** 7 protections :

1. **VigieSécurity, un robot de surveillance** (Cloudflare Worker) : pièges (`/.env`, `/wp-login.php`…), leurres, détection des robots qui testent des mots de passe ou passent le site au crible. Il est en mode observation avant de passer en blocage réel.
2. **Un scan de sécurité en un clic** : 14 contrôles, avec un rapport vert / orange / rouge qui explique chaque point (problème, risque, correction).
3. **Une alerte « page modifiée »** : une empreinte SHA-256 de chaque page validée, et une alerte si une page change sans mon accord.
4. **Un rapport de scan par e-mail** (Resend), limité à 5 scans par heure (Cloudflare KV).
5. **Un gardien pour le formulaire de devis** (fonction côté serveur) : champ piège, refus des envois trop rapides, limite par personne (empreinte chiffrée, sans stocker d'adresse IP), refus des requêtes venant d'un autre site.
6. **La vérification d'identité de l'admin** à chaque requête : signature, audience, émetteur, expiration et adresse e-mail du jeton.
7. **Une politique de contenu (CSP) stricte** : scripts sortis des 11 pages pour interdire tout script inconnu.

Contact : contact.webpulselocal@gmail.com

### Le problème
Le site de mon agence web, Webpulse, était en ligne sans aucun moyen simple de :
- vérifier sa sécurité (en-têtes HTTP, fichiers sensibles exposés, clés oubliées dans le code…) ;
- voir si une page avait été modifiée sans mon accord ;
- suivre les visites, sans cookie et sans bandeau de consentement.

### Ce que j'ai construit
Un **espace admin privé** sur le site (`/admin`), invisible pour les visiteurs (seul un petit lien « Admin » discret a été ajouté en bas de page, le reste du site est resté identique).

**1. Accès protégé (Zero Trust)**
- **Cloudflare Access** avec connexion par code envoyé par e-mail (One-time PIN) : une seule adresse autorisée.
- Protection sur le domaine principal, sur le domaine `pages.dev` **et** sur toutes les versions d'aperçu.
- **Vérification du jeton côté serveur** à chaque requête (JWT RS256 vérifié avec les clés publiques Cloudflare : signature, audience, émetteur, expiration, e-mail). Sans jeton valide → refus 403.
- Pages admin en `noindex`, `no-store`, `X-Frame-Options: DENY`.
- **Aucun mot de passe, clé ou e-mail dans le code** : tout est dans les variables secrètes Cloudflare.

**2. Bouton « Scanner le site » (lecture seule)**
L'adresse scannée est fixée côté serveur (impossible de scanner un autre site). Le scan contrôle :
- disponibilité, temps de réponse, HTTPS et redirection HTTP → HTTPS ;
- en-têtes de sécurité : CSP, HSTS, X-Content-Type-Options, Referrer-Policy, protection iframe ;
- 18 fichiers sensibles (`.env`, `.git`, sauvegardes, configs), en évitant les fausses alertes des pages 404 qui répondent 200 ;
- clés ou secrets visibles dans le HTML/JS (affichés masqués, jamais en entier) ;
- scripts externes inconnus et contenu chargé en HTTP ;
- pages modifiées depuis la dernière version validée (empreintes SHA-256 + bouton « Valider cette version »).

**3. Résultat clair**
Note **verte / orange / rouge**, puis chaque point expliqué simplement : *problème, risque, comment corriger*. Ce qui ne peut pas être vérifié est marqué « non vérifié », jamais « OK ».

**4. Rapport par e-mail**
Envoyé automatiquement à la fin de chaque scan (API Resend), destinataire fixé côté serveur, **limite de 5 scans par heure** (Cloudflare KV).

**5. Visites du site**
**Cloudflare Web Analytics** (sans cookie), lu côté serveur via l'API GraphQL avec un jeton en lecture seule : aujourd'hui / 7 jours / 30 jours, courbe, pages les plus vues, provenance (Google, TikTok, direct…), pays, mobile/ordinateur. Pas de chiffres inventés : « pas encore de données » tant qu'il n'y en a pas. La CSP n'autorise que le script de mesure, et la politique de confidentialité a été mise à jour.

### Tests réalisés avant la mise en ligne
- Visiteur non connecté refusé sur `/admin` et sur l'API, sur les deux domaines.
- 11 tests du contrôle de jeton (jeton absent, falsifié, expiré, mauvaise audience, autre e-mail, algorithme « none »…) : tous refusés comme prévu.
- Faux problème volontaire (fausse clé + script externe) → scan **rouge** ; problème retiré → **vert**.
- E-mail de rapport reçu ; formulaire de devis toujours fonctionnel ; site identique sur mobile et ordinateur.
- Premier scan en production : il a trouvé un vrai problème (pas de redirection HTTP → HTTPS), **corrigé** en activant « Always Use HTTPS ».

### Captures
| Accès refusé sans connexion | Faux problème détecté | Corrigé |
|---|---|---|
| ![](captures/1-acces-refuse-code-email.jpg) | ![](captures/2-faux-probleme-detecte-rouge.jpg) | ![](captures/3-corrige-vert.jpg) |

| Rapport envoyé par e-mail | Tableau de bord complet (**données de test**, pas de vraies visites) |
|---|---|
| ![](captures/4-rapport-email-envoye.jpg) | ![](captures/5-tableau-de-bord-donnees-de-test.jpg) |

### Mise à jour du 29/12/2026 — en production
- **Scan vert sur webpulse3d.com** : 14 points OK, 0 problème. Le rapport arrive par e-mail (Resend).
- **Faux positif corrigé** : depuis le site lui-même, Cloudflare ne montre pas sa propre redirection HTTP → HTTPS (requête interne à la zone). Le scan la vérifie maintenant depuis l'extérieur, comme un vrai visiteur. Si ce contrôle ne répond pas, le point est marqué « non vérifié », jamais « OK ».
- **Envoi e-mail plus robuste** : nettoyage automatique de la clé (espaces ou retour à la ligne collés par erreur) et message d'erreur détaillé.
- **Netteté mobile (audit graphique)** :
  - backing store des canvas WebGL adapté au `devicePixelRatio` : jusqu'à 3 sur la page d'accueil, avec un garde-fou qui redescend à 2 si le téléphone peine (temps d'image > 24 ms) ;
  - les scènes 3D des sites d'exemple passent de 1,25–1,5 à 2 ;
  - mot en particules : dispersion proportionnelle à la taille du mot, grains plus fins et plus denses, bord des grains plus net (*coverage alpha*) ;
  - rendu ordinateur inchangé.

| Production : vert + e-mail envoyé | Netteté du mot en particules (iPhone, DPR 3) |
|---|---|
| ![](captures/6-production-vert-email-envoye.jpg) | ![](captures/7-nettete-mobile-mot-particules-avant-apres.jpg) |

![Scènes 3D avant / après](captures/8-nettete-mobile-scenes-3d-avant-apres.jpg)

### Mise à jour du 30/12/2026 — scripts sécurisés
- **Plus aucun script écrit directement dans les pages** : les 11 pages du site (accueil, 9 sites d'exemple, VigieSécurity) chargent maintenant leurs scripts depuis des fichiers `.js` séparés, nommés d'après leur empreinte (cache toujours à jour).
- **CSP renforcée** : `'unsafe-inline'` retiré de `script-src`. Un script injecté dans une page par un pirate ne peut plus s'exécuter. Le seul bloc encore intégré (l'*import map* de three.js) est autorisé par son empreinte SHA-256.
- Les deux attributs `onclick` / `onerror` restants ont été remplacés par des écouteurs d'événements.
- **Tests avant mise en ligne**, avec la CSP réellement appliquée : 0 violation, 0 erreur JavaScript, sur ordinateur et 3 tailles de téléphone (360, 390, 430 px, DPR 3), affichage identique à avant.
- **Résultat** : le scan ne donne plus aucun conseil sur les en-têtes de sécurité.

| Scan après la sécurisation des scripts |
|---|
| ![](captures/9-scripts-securises-scan-vert.jpg) |

### Mise à jour du 31/12/2026 — protection des e-mails et du domaine
- **SPF** : ajout de `v=spf1 -all` sur webpulse3d.com. Le domaine n'envoie aucun e-mail depuis sa racine : se faire passer pour lui devient beaucoup plus difficile.
- **DMARC** : passage de `p=none` à `p=quarantine`. Un faux e-mail au nom du domaine part en spam. Les vrais e-mails (devis, rapports) restent valides grâce à la signature DKIM de Resend.
- **DNSSEC** : activé. Les réponses DNS sont signées, ce qui empêche de rediriger les visiteurs vers un faux site.
- **Robot de sécurité (Worker)** : vérifié en mode « Fail open » (si sa limite est atteinte, le site reste ouvert) et images exclues de sa route.
- **Test** : faux devis envoyé depuis le formulaire en ligne, confirmation d'envoi affichée.

Captures : `captures/10-dns-avant.jpg`, `captures/11-dns-apres.jpg`, `captures/12-dnssec.jpg`, `captures/13-vigie-fail-open.jpg`.

### Technologies
Cloudflare Pages Functions · Cloudflare Access (Zero Trust) · JWT / Web Crypto API · Cloudflare KV · Cloudflare Web Analytics (GraphQL) · Resend · Content-Security-Policy · Wrangler

> Ce contrôle est automatique et en lecture seule. Il ne remplace pas un audit de sécurité complet.

---

## 🇬🇧 English

### Summary: 7 protections I built myself
On top of about ten Cloudflare features I enabled and configured, I **built** 7 protections:
1. **VigieSécurity**, a monitoring Worker (traps, decoys, password-spraying and scan detection), currently in observation mode.
2. **One-click security scan**: 14 checks, plain-language report.
3. **Page-change alert** using SHA-256 fingerprints.
4. **E-mail scan report** (Resend), rate-limited to 5 scans/hour (KV).
5. **Server-side quote-form guard**: honeypot, timing check, per-visitor rate limit (hashed, no IP stored), origin check.
6. **Server-side JWT verification** on every admin request.
7. **Strict CSP**: inline scripts removed from all 11 pages.

Contact: contact.webpulselocal@gmail.com

### The problem
My web agency's site, Webpulse, was live with no simple way to check its security, detect unapproved page changes, or follow visits without cookies.

### What I built
A **private admin area** (`/admin`) added without changing the public site (only a discreet "Admin" footer link).

- **Access control (Zero Trust):** Cloudflare Access with e-mailed one-time PIN, one allowed address, on the main domain, `pages.dev` and every preview deployment. **Server-side JWT verification** on every request (RS256, audience, issuer, expiry, e-mail). Admin pages are `noindex` / `no-store`. **No password, key or e-mail in the code**: everything lives in Cloudflare secrets.
- **"Scan the site" button (read-only):** target fixed server-side; checks uptime, response time, HTTPS and HTTP→HTTPS redirect, security headers (CSP, HSTS, nosniff, Referrer-Policy, frame protection), 18 sensitive files with soft-404 detection, exposed secrets (masked), unknown external scripts, mixed content, and page changes since the last approved version (SHA-256 fingerprints).
- **Clear report:** green / orange / red grade, each item explained as *problem, risk, fix*; unverifiable checks shown as "not verified", never "OK".
- **E-mail report** after each scan (Resend API), fixed recipient, **rate limit of 5 scans per hour** (Cloudflare KV).
- **Visits:** cookie-less Cloudflare Web Analytics read server-side through the GraphQL API with a read-only token (today / 7 / 30 days, chart, top pages, referrers, countries, devices). No invented numbers. CSP updated for the beacon only; privacy policy updated.

### Tests before going live
Unauthenticated access refused on both domains · 11 JWT tests (missing, forged, expired, wrong audience, other e-mail, `alg: none`…) all rejected · deliberate fake issue → red, fixed → green · e-mail received · quote form still working · site identical on mobile and desktop · first production scan found a real issue (no HTTP→HTTPS redirect), **fixed**.

### Update — 29 Dec 2026 (production)
- **Green scan on webpulse3d.com** (14 OK, 0 issues), e-mail report delivered through Resend.
- **False positive fixed**: Cloudflare hides its own HTTP→HTTPS redirect from same-zone subrequests, so the scan now checks it from outside, like a real visitor. If that check fails, the item is reported as "not verified", never "OK".
- **Mobile sharpness audit**:
  - WebGL backing store matched to `devicePixelRatio` (up to 3 on the home page, with a frame-time guard that drops to 2);
  - example-site 3D scenes raised from 1.25–1.5 to 2;
  - particle text: dispersion scaled to the word size, finer and denser sprites, sharper alpha coverage;
  - desktop rendering unchanged.

### Update — 30 Dec 2026 (scripts hardened)
- **No more inline scripts**: all 11 pages now load their scripts from separate, content-hashed `.js` files.
- **Stricter CSP**: `'unsafe-inline'` removed from `script-src`; the only remaining inline block (the three.js import map) is allowed by its SHA-256 hash. The last inline `onclick` / `onerror` handlers became event listeners.
- **Tested with the CSP enforced**: 0 violations, 0 JavaScript errors on desktop and 3 phone sizes, rendering unchanged. The scan no longer reports any security-header advice.

### Update — 31 Dec 2026 (e-mail and domain protection)
- **SPF** `v=spf1 -all` added: the root domain sends no mail, so it is much harder to spoof.
- **DMARC** raised from `p=none` to `p=quarantine`; real mail still passes through Resend's DKIM signature.
- **DNSSEC** enabled: signed DNS answers.
- **Security Worker** confirmed in *fail open* mode, with images excluded from its route.
- **Test**: fake quote sent from the live form, success confirmation shown.

### Stack
Cloudflare Pages Functions · Cloudflare Access · JWT / Web Crypto API · Cloudflare KV · Cloudflare Web Analytics (GraphQL) · Resend · CSP · Wrangler

> Automated, read-only check. It does not replace a full security audit.
