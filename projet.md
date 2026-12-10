# Taxis 1000 – Application de réservation de taxis (Nouvelle-Calédonie)

Prototype d'application de réservation de taxis, sur le modèle d'Uber, pour la Nouvelle-Calédonie.
Tout tient dans un seul fichier : **`index.html`**.

**🌐 Adresse du site : https://taxis1000nc.github.io/Taxis1000/** (hébergé gratuitement sur GitHub Pages).

> **État actuel : branchée sur Supabase.** Comptes (e-mail et mot de passe), courses et chauffeurs sont enregistrés sur le serveur et partagés en temps réel entre clients, chauffeurs et dispatch. Le script de la base est dans `supabase/schema.sql`.

---

## 1. Les trois espaces

### 🧍 Client (accès libre)
- Recherche d'adresse avec suggestions pendant la frappe, à partir des adresses officielles de Nouvelle-Calédonie :
  - adresses avec **numéro de maison** ;
  - lieux : aéroport, écoles, tribus, lieux-dits… ;
  - **parcelles cadastrales**.
- Départ et destination placés au choix :
  - par la recherche ;
  - par un clic sur la carte ;
  - par un clic sur un numéro de maison ;
  - avec le bouton **◎ Ma position** (GPS).
- Sous chaque adresse s'affichent : **n° de maison, rue, quartier, commune, n° de route** (RT, RP, VE…).
- Choix du véhicule : Berline (4 pl.), SUV (4 pl.), Van (7 pl.), PMR (4 pl.). Un chauffeur en SUV ou en Van reçoit aussi les demandes « Berline ».
- Nombre de passagers et mode de paiement (espèces, carte, compte entreprise).
- Réservation **immédiate ou programmée** (date et heure).
- **Itinéraires du plus court au plus long**, jusqu'à 4. Pour chacun :
  - distance et durée ;
  - routes empruntées et numéros de routes ;
  - étapes détaillées en français.
- **Choix du chauffeur**, avec le prix calculé selon son forfait. Option « Premier chauffeur disponible ».
- Lien « Voir le trajet sur Google Maps ».
- Suivi des courses (statut, chauffeur, véhicule, plaque, téléphone) et annulation.

### 🚖 Chauffeur (réservé aux comptes nommés chauffeur par le dispatch)
- Statut Disponible / Hors ligne.
- Liste des demandes compatibles avec son véhicule. Une demande où le client l'a choisi est marquée ⭐.
- Étapes d'une course : Acceptée → En route → Client à bord → Terminée.
- Liens Google Maps : « Aller chercher le client » et « Trajet ».
- Gains du jour.
- **Choix de son forfait** (voir section 3).
- Envoi de sa position GPS (toutes les 30 s au plus) quand il est disponible.
- Changement de son mot de passe.

### 📋 Dispatch (réservé aux comptes admin)
- Statistiques : courses en attente, en cours, terminées, chiffre d'affaires.
- Liste de toutes les réservations : filtre par statut, attribution manuelle d'un chauffeur, annulation.
- Gestion des chauffeurs :
  - nomination d'un compte existant comme chauffeur (par son e-mail), retrait ;
  - blocage / déblocage, abonnement prolongé de 30 jours.
- Règles communes : forfait minimum, forfaits proposés, majoration nuit et dimanche, abonnement chauffeur obligatoire ou non, prix de l'abonnement, commission.
- Accès en lecture à l'espace de chaque chauffeur, pour la supervision.

---

## 2. Cartes et données géographiques

| Donnée | Source | Utilisation |
|---|---|---|
| Plan officiel | Georep – `carto.gouv.nc` (`fond_cartographie`) | Fond de carte par défaut |
| Photo satellite | Georep – `fond_imagerie` | Fond de carte |
| Noms de lieux | Georep – `toponymes_cache` | Couche ajoutée par-dessus le fond |
| Voirie et n° de routes | Georep – `voirie` | Couche de la carte, et n° de route d'une adresse |
| Cadastre | Georep – `plan_parcellaire_informatise` | Couche de la carte |
| Adresses (recherche et clic carte) | API Localisation – `localisation.gouv.nc/api` | Recherche, adresse la plus proche d'un point |
| Numéros de maisons sur la carte | Ville de Nouméa – `GDB_ADRESSE` (ArcGIS) | Affichés au zoom proche, cliquables |
| Quartiers de Nouméa (61) | Ville de Nouméa – `Quartier_OD` (ArcGIS) | Couche de la carte, et quartier d'une adresse |
| Itinéraires | OSRM / OpenStreetMap | Calcul des trajets, distances et durées |
| Plan de secours | OpenStreetMap | Fond de carte |

**Remarques**
- Les fonds Georep utilisent la projection Lambert NC (EPSG:3163). Le serveur Georep les reprojette à la volée pour la carte web (opération `export`).
- Seules 6 communes ont des adresses complètes : Nouméa, Dumbéa, Mont-Dore, Koné, Kaala-Gomen et Pouembout. Ailleurs, on trouve les lieux-dits, les tribus et les parcelles cadastrales.
- Hors de Nouméa, l'application indique le lieu-dit, la tribu ou le lotissement le plus proche à la place du quartier.
- Google Maps n'est utilisé que par des **liens d'itinéraire**. Intégrer la carte Google demanderait une clé Google Maps Platform, qui est payante.

---

## 3. Tarification (forfaits choisis par les chauffeurs)

Prix d'une course :

```
prix = max(forfait minimum, forfait du chauffeur)
     + max(0, km – km inclus) × prix du km supplémentaire
     × (1 + majoration nuit/dimanche)        ← si la course est entre 19 h et 6 h, ou un dimanche
```
Le prix est arrondi à 10 XPF.

- Le **forfait minimum est de 1 000 XPF**. Le dispatch peut le relever, jamais le baisser sous 1 000.
- Forfaits proposés aux chauffeurs : 1 000, 1 500, 2 000, 2 500, 3 000, 4 000 et 5 000 XPF. Un montant libre est aussi possible.
- Avec 0 XPF par km supplémentaire, le prix est fixe, quelle que soit la distance.
- La distance utilisée est celle de **l'itinéraire choisi par le client**.
- Le prix est fixé au moment de la réservation, si le client a choisi un chauffeur, ou au moment de l'acceptation sinon.

---

## 4. Accès et sécurité

- Comptes Supabase : e-mail et mot de passe, mot de passe oublié par e-mail, suppression de son compte.
- Trois rôles enregistrés sur le serveur : **client** (par défaut), **driver**, **admin**.
- Les règles d'accès (RLS) sont appliquées **par la base de données**, pas seulement par l'écran :
  - un client ne voit que ses propres courses ;
  - un chauffeur ne voit que les demandes compatibles et ses courses ; il ne peut pas changer son statut actif ni son abonnement ;
  - le prix est recalculé par le serveur (forfait du chauffeur, majoration nuit/dimanche à l'heure de Nouméa) ;
  - accepter, avancer, annuler et attribuer une course passent par des fonctions serveur contrôlées.
- La clé « publishable » est dans l'application (c'est prévu pour). La clé secrète (`service_role`) ne doit **jamais** y figurer.

### Mise en route

0. Dans Supabase → Authentication → URL Configuration :
   - **Site URL** : `https://taxis1000nc.github.io/Taxis1000/`
   - **Redirect URLs** : `https://taxis1000nc.github.io/Taxis1000/**`

   Sans ce réglage, les liens des e-mails (confirmation, mot de passe oublié) ne ramènent pas vers le site.
1. Créer son compte dans l'application (onglet Client → Créer un compte).
2. Dans Supabase → SQL Editor, se nommer admin :
   ```sql
   update public.profiles set role='admin'
   where id=(select id from auth.users where email='VOTRE-EMAIL');
   ```
3. Chaque chauffeur crée son compte, puis le dispatch le nomme chauffeur (onglet Dispatch → Chauffeurs, avec son e-mail).
4. Pour les tests : Supabase → Authentication → Sign In / Providers → Email → désactiver « Confirm email ». En production : le réactiver et configurer un SMTP (le service d'e-mail intégré de Supabase est limité à quelques messages par heure).

### Connexion d'un chauffeur

Un chauffeur se connecte comme un client (e-mail et mot de passe). La différence : le Dispatch doit d'abord le **nommer chauffeur**. Ensuite, l'onglet **🚖 Chauffeur** apparaît.

**Étape 1 : le chauffeur crée son compte (une seule fois)**
1. Il ouvre https://taxis1000nc.github.io/Taxis1000/ sur son téléphone.
2. Il touche **👤 Se connecter**, puis l'onglet **Créer un compte**.
3. Il saisit son nom, son téléphone, son e-mail et un mot de passe. Si « Confirm email » est activé, il clique sur le lien reçu par e-mail.
4. Il communique au Dispatch **l'e-mail utilisé**. À ce stade, c'est un simple compte client.

**Étape 2 : le Dispatch le nomme chauffeur**
1. Avec le compte admin, ouvrir **📋 Dispatch**, puis la partie **Chauffeurs**, rubrique **Ajouter un chauffeur**.
2. Remplir l'e-mail du compte du chauffeur, son nom, son téléphone, son véhicule, sa plaque et son type de véhicule.
3. Cliquer sur **Nommer chauffeur**. Il apparaît dans la liste des chauffeurs.

**Étape 3 : le chauffeur se connecte**
1. Il se déconnecte puis se reconnecte, ou recharge la page.
2. L'onglet **🚖 Chauffeur** apparaît. Il peut :
   - passer **Disponible** et autoriser la localisation ;
   - choisir son **forfait**, à partir de 1 000 XPF ;
   - accepter les demandes et suivre les étapes jusqu'à « Terminée ».

**Au quotidien**
- Il reste connecté : il ouvre le site et passe **Disponible**.
- **Mot de passe oublié :** **Se connecter**, puis **Mot de passe oublié ?**, et il reçoit un lien par e-mail.
- **Changer son mot de passe :** dans l'espace chauffeur, **Changer mon mot de passe**.
- **L'installer comme une application :** menu du navigateur, puis **Ajouter à l'écran d'accueil**.

**En cas de problème**
- **« Aucun compte avec cet e-mail »** au moment de le nommer : le compte n'est pas encore créé, ou l'e-mail contient une faute de frappe.
- **Le chauffeur a été bloqué** dans le Dispatch : le débloquer dans la liste des chauffeurs.
- **L'onglet Chauffeur n'apparaît pas :** se déconnecter puis se reconnecter.

---

## 5. Hébergement (GitHub Pages)

| Élément | Valeur |
|---|---|
| Compte GitHub | `taxis1000nc` (pseudo choisi pour ne pas afficher de nom personnel) |
| Dépôt | https://github.com/taxis1000nc/Taxis1000 (public, obligatoire pour GitHub Pages gratuit) |
| Site | https://taxis1000nc.github.io/Taxis1000/ |
| Publication | Settings → Pages → *Deploy from a branch*, branche `main`, dossier `/ (root)` |

**Mettre le site à jour :** dans le dépôt, *Add file → Upload files*, déposer le nouveau `index.html`, puis *Commit changes*. Le site est republié en 1 à 2 minutes (suivi dans l'onglet *Actions*).

À savoir :
- L'adresse **tient compte des majuscules** : `/Taxis1000/` et non `/taxis1000/`.
- Le fichier doit s'appeler exactement **`index.html`** (pas `index(5).html` après un téléchargement).
- Si le pseudo ou le nom du dépôt change, l'adresse change : penser à mettre à jour l'URL Configuration de Supabase.
- Le dépôt est public : la clé « publishable » peut y être, la clé `service_role` jamais.
- Plus tard : un nom de domaine (ex. `taxis1000.nc`) peut être relié au site (Settings → Pages → Custom domain).

---

## 6. Fichiers

```
Taxi 1000/
├── index.html   ← l'application complète (HTML, CSS, JavaScript)
├── supabase/schema.sql ← le script de la base (tables, règles, fonctions)
├── supabase/migration-suv.sql ← ajout du type SUV (à lancer une fois sur une base déjà installée)
└── projet.md    ← ce document
```

Bibliothèques : [Leaflet 1.9.4](https://leafletjs.com) (unpkg.com) et [supabase-js 2.119.2](https://supabase.com/docs/reference/javascript) (jsdelivr).

---

## 7. Limites actuelles et prochaines étapes

| # | Étape | Pourquoi |
|---|---|---|
| 1 | ✅ Base partagée Supabase, comptes, règles côté serveur, temps réel | Fait |
| 2 | ✅ Hébergement GitHub Pages : https://taxis1000nc.github.io/Taxis1000/ | Fait |
| 3 | **Suivi du taxi sur la carte du client** et notifications push | La position GPS est déjà envoyée ; reste à l'afficher et à alerter le chauffeur |
| 4 | **Serveur d'itinéraires à nous** (OSRM avec les données OpenStreetMap de la Nouvelle-Calédonie) | Le serveur OSRM de démonstration n'est pas autorisé pour un usage commercial |
| 5 | **Paiement en ligne** en XPF | Paiement par carte dans l'application |
| 6 | **Application mobile** (PWA, puis Android/iOS) | Installation sur téléphone |
| 7 | Historique, factures, notes et avis | Suivi de l'activité et de la qualité |

---

## 8. Sources

- Georep – Géocodage / API localisation : https://georep.nc/donnees-informations/geocodage-api-localisation
- API Localisation Nouvelle-Calédonie : https://localisation.gouv.nc/
- Services cartographiques du Gouvernement : https://carto.gouv.nc/arcgis/rest/services
- Adresses de la Nouvelle-Calédonie : https://data.gouv.nc/explore/dataset/adresses_nouvelle_caledonie/
- Quartiers de Nouméa : https://data.noumea.nc/datasets/33f91ef1da014808b5375c0be0b92141_0/about
- Adresses de Nouméa : https://data.noumea.nc/datasets/0d8d6931e5bb4e08838072bf3954a938_0
- Itinéraires : OSRM (https://project-osrm.org), données © OpenStreetMap

Données publiques sous Licence Ouverte Etalab 2.0 (Ville de Nouméa) et conditions du Gouvernement de la Nouvelle-Calédonie (Georep).
