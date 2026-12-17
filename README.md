# Décollage, prototype de préparation parapente

Ouvrir `index.html` dans un navigateur. Aucune installation requise. Compatible hébergement statique GitHub Pages.

## Limites explicites
- Les trois secteurs initiaux sont des **placeholders**, pas des décollages géolocalisés validés.
- Aucune API météo n’est connectée; aucune couleur vert/orange/rouge n’est calculée.
- Les filtres jour, trajet et départ sont des éléments UI sans calcul météo ou routier.
- Ajouts non persistants, aucune authentification.

## Architecture cible
Frontend TypeScript + React/PWA, carte MapLibre + OpenStreetMap; backend FastAPI ou Node.js; PostgreSQL/PostGIS; cache Redis et tâches planifiées; adaptateurs indépendants par fournisseur météo, avec statut de fraîcheur, licences et provenance. Routing OpenRouteService ou OSRM; géocodage swisstopo / Nominatim selon conditions d’usage.

## Données principales
LaunchSite(id, nom, canton, lat, lon, altitude, orientations, accès, restrictions, dangers, sources, vérification); Forecast(site, heure, altitude, vent_moyen, rafales, direction, thermique, couverture, précipitation, fournisseur, horodatage); Observation(station, heure, vent, rafales); Assessment(site, jour, statut, motifs, confiance, fraîcheur); UserSubmission(site, auteur, état_modération); RouteXC(site, trace, distance, niveau, provenance).

## Règles de prudence
Statut inconnu par défaut. Ne calculer un feu vert qu’après données fraîches, validées et seuils configurables selon site et pilote. Bloquer ou dégrader le statut si foehn/bise, gradient de pression, rafales, cisaillement, front, orage, restrictions ou données manquantes. Toujours présenter les sources et la date de mise à jour. Ne jamais garantir la sécurité du vol.

## Feuille de route
1. Importer les fiches officielles FSVL avec vérification manuelle des coordonnées, restrictions et licences.
2. Construire des connecteurs autorisés, valider disponibilité et conditions d’utilisation des API.
3. Ajouter profils verticaux 500 à 4000 m, observations et évolution horaire J à J+2.
4. Tester les seuils sur historiques et retours pilotes locaux avant d’activer les couleurs.
5. Ajouter routing, webcams, DABS/espaces aériens, XC et modération des contributions.
6. Étendre par canton, gérer comptes, quotas et éventuelle offre premium sans verrouiller les alertes de sécurité.

## GitHub
Créer un dépôt, déposer `index.html` et `README.md`, activer Pages sur la branche principale. Ne jamais mettre de clés API dans le frontend.

## Import FSVL initial
11 décollages distincts importés des fiches Monthey et Ollon-Villars-Gryon, avec dédoublonnage de Chanso, Des Giettes et Les Verneys. Coordonnées converties en degrés décimaux depuis les coordonnées DMS imprimées. Altitudes non indiquées dans la fiche Monthey et laissées vides pour éviter les suppositions. Les documents peuvent être anciens : validation terrain et contrôle des restrictions obligatoires.

## Nouvelle interface
Version design sombre premium, responsive, liste et carte schématique interactive. Les marqueurs sont projetés schématiquement à partir des coordonnées des fiches, et non sur un fond cartographique exact. Les filtres de trajet et les couleurs météo ne sont pas actifs.

## V3 : connexion Open-Meteo
Le navigateur appelle l'API Open-Meteo à la sélection d'un décollage, avec ses coordonnées FSVL. Les onglets J/J+1/J+2 et les heures 08 h à 20 h affichent les prévisions horaires : vent, direction, rafales, pluie, nuages, température et vents à 850/700/600 hPa. Le code ne nécessite pas de clé API pour cet essai, sous réserve des conditions d'utilisation en vigueur. Le résultat nécessite Internet et un accès API autorisé depuis le navigateur (CORS). Aucun classement de sécurité n'est calculé. Ne pas confondre les niveaux de pression et les altitudes en mètres.

### Mise à jour GitHub Pages
Dans le dépôt, remplacer `index.html` par celui de cette archive et conserver `decollages_fsvl.json` et `README.md`. GitHub Pages republiera le site après le commit.

## V3.1 : design enrichi
- Carte interactive OpenStreetMap via Leaflet (connexion Internet nécessaire, tuiles sujettes à la politique d'utilisation OpenStreetMap). Si la bibliothèque externe est indisponible, la carte schématique reste visible. Les coordonnées FSVL doivent être vérifiées.
- Graphique des vitesses du vent 10 m / 850 / 700 / 600 hPa avec échelle 0-100 km/h; les niveaux de pression ne sont pas des altitudes fixes.
- Interface mobile, cartes et lisibilité améliorées. Frise thermique et emplacement photo préparés, sans inventer de données ou d'images.
- Pour déployer sur le même GitHub Pages, remplacer `index.html` et `README.md` dans le dépôt existant.
- Visuel conceptuel envisagé mais non généré : aucune image synthétique incluse.
