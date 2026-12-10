# Taxis 1000 – Application de réservation de taxis (Nouvelle-Calédonie)

Prototype d'application de réservation de taxis, sur le modèle d'Uber, pour la Nouvelle-Calédonie.
Tout tient dans un seul fichier : **`index.html`**. Pour l'utiliser, il suffit de l'ouvrir dans un navigateur, sans installation.

> **État actuel : prototype de démonstration.** Les données sont enregistrées dans le navigateur (localStorage). Elles ne sont donc pas partagées entre les téléphones des clients et ceux des chauffeurs. Voir la section « Prochaines étapes ».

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
- Choix du véhicule : Berline (4 pl.), Van (7 pl.), PMR (4 pl.).
- Nombre de passagers et mode de paiement (espèces, carte, compte entreprise).
- Réservation **immédiate ou programmée** (date et heure).
- **Itinéraires du plus court au plus long**, jusqu'à 4. Pour chacun :
  - distance et durée ;
  - routes empruntées et numéros de routes ;
  - étapes détaillées en français.
- **Choix du chauffeur**, avec le prix calculé selon son forfait. Option « Premier chauffeur disponible ».
- Lien « Voir le trajet sur Google Maps ».
- Suivi des courses (statut, chauffeur, véhicule, plaque, téléphone) et annulation.

### 🚖 Chauffeur (réservé aux chauffeurs, connexion par téléphone et code)
- Statut Disponible / Hors ligne.
- Liste des demandes compatibles avec son véhicule. Une demande où le client l'a choisi est marquée ⭐.
- Étapes d'une course : Acceptée → En route → Client à bord → Terminée.
- Liens Google Maps : « Aller chercher le client » et « Trajet ».
- Gains du jour.
- **Choix de son forfait** (voir section 3).
- Changement de son code d'accès.

### 📋 Dispatch (réservé au gestionnaire, code dispatch)
- Statistiques : courses en attente, en cours, terminées, chiffre d'affaires.
- Liste de toutes les réservations : filtre par statut, attribution manuelle d'un chauffeur, annulation.
- Gestion des chauffeurs :
  - ajout (le téléphone et le code d'accès sont obligatoires) et suppression ;
  - nouveau code d'accès et blocage de l'accès.
- Règles de tarification communes : forfait minimum, forfaits proposés, majoration nuit et dimanche.
- Changement du code dispatch.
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

- Le client ne voit que l'onglet **Client** et un bouton « 🔒 Espace pro ».
- Connexion chauffeur : **téléphone et code** de 4 à 6 chiffres. Connexion dispatch : **code dispatch**.
- Les codes sont stockés chiffrés (SHA-256).
- Après 5 erreurs, la connexion est bloquée 5 minutes.
- Un chauffeur ne voit que son propre espace.

### Codes de démonstration (à changer)

| Accès | Téléphone | Code |
|---|---|---|
| Dispatch | — | 1000 |
| Jean-Marc T. | 77 11 22 | 1111 |
| Sylvie W. | 78 33 44 | 2222 |
| Kevin N. | 79 55 66 | 3333 |
| Marie-Claire K. | 76 77 88 | 4444 |

> ⚠️ Cette protection évite les erreurs d'accès, mais une personne qui s'y connaît peut la contourner : toutes les données sont dans le navigateur. Une vraie sécurité demande un serveur (voir section 6).

---

## 5. Fichiers

```
Taxi 1000/
├── index.html   ← l'application complète (HTML, CSS, JavaScript)
└── projet.md    ← ce document
```

Bibliothèque utilisée : [Leaflet 1.9.4](https://leafletjs.com), chargée depuis unpkg.com.

---

## 6. Limites actuelles et prochaines étapes

| # | Étape | Pourquoi |
|---|---|---|
| 1 | **Serveur et base de données partagée** (par ex. Supabase ou Firebase) | Partager les courses en temps réel entre clients, chauffeurs et dispatch |
| 2 | **Comptes et connexion sécurisée côté serveur** | Vraie protection des espaces chauffeur et dispatch |
| 3 | **Position GPS des chauffeurs en temps réel** et notifications | Suivi du taxi par le client, alerte de nouvelle course pour le chauffeur |
| 4 | **Serveur d'itinéraires à nous** (OSRM avec les données OpenStreetMap de la Nouvelle-Calédonie) | Le serveur OSRM de démonstration n'est pas autorisé pour un usage commercial |
| 5 | **Paiement en ligne** en XPF | Paiement par carte dans l'application |
| 6 | **Application mobile** (PWA, puis Android/iOS) | Installation sur téléphone |
| 7 | Historique, factures, notes et avis | Suivi de l'activité et de la qualité |

---

## 7. Sources

- Georep – Géocodage / API localisation : https://georep.nc/donnees-informations/geocodage-api-localisation
- API Localisation Nouvelle-Calédonie : https://localisation.gouv.nc/
- Services cartographiques du Gouvernement : https://carto.gouv.nc/arcgis/rest/services
- Adresses de la Nouvelle-Calédonie : https://data.gouv.nc/explore/dataset/adresses_nouvelle_caledonie/
- Quartiers de Nouméa : https://data.noumea.nc/datasets/33f91ef1da014808b5375c0be0b92141_0/about
- Adresses de Nouméa : https://data.noumea.nc/datasets/0d8d6931e5bb4e08838072bf3954a938_0
- Itinéraires : OSRM (https://project-osrm.org), données © OpenStreetMap

Données publiques sous Licence Ouverte Etalab 2.0 (Ville de Nouméa) et conditions du Gouvernement de la Nouvelle-Calédonie (Georep).
