# VOLTIGE

Jeu 3D dans le navigateur (WebGL2, **un seul fichier HTML**, aucune dépendance) : pilote un **drone FPV**, un **oiseau**, un **vélo**, une **trottinette**, une **voiture / taxi / autocar**, un **train**… ou balade-toi **à pied**.

## Jouer

- En ligne (GitHub Pages) : active Pages dans *Settings → Pages → Source : GitHub Actions* (le workflow est déjà fourni), puis ouvre `https://shawwnyy.github.io/voltige-shawwn/`.
- Hors ligne : ouvre simplement `index.html` dans Chrome, Edge ou Firefox récent.

Manette Xbox recommandée (clavier possible). Les touches sont rappelées dans le menu.

## Ce qu'il y a dedans

- **9 cartes intégrées** : gare, triage fret, viaduc, ville, parc, autoroute 8 voies, arène FPV, port, **aéroport** (pistes, terminal, tour, avions, navette ferroviaire) — plus des **lieux réels** (OpenStreetMap + altitudes) choisis sur une carte du monde.
- **Au sol** : code de la route (feux, vitesse, sens, **clignotants**, priorités), quêtes (taxi, livraison, conduite parfaite…), permis à points, amendes.
- **Conduire tout** : à pied, demande à conduire un vélo, une trottinette, une voiture, un taxi, un bus ou un train — une IA répond oui ou non (pas de vol !), tu peux proposer de l'argent.
- **Clignotants** : `Z` gauche, `X` droite, `G` warning, `L` phares ; virage sans clignotant = amende.
- **Musiques et bruitages 100 % synthétisés** (WebAudio) : 32 ambiances chill / slowed / trap / ciné, aucun échantillon, aucun droit d'auteur.
- **Engins de chantier aux flèches** : camion benne, pelleteuse, camion-grue — arrêté, les **flèches** commandent directement les bras, **W A S D** pour rouler. Tram / TER : ↑ traction, ↓ frein, ← → portes.
- **Vie de la rue** : personnages loufoques à dialogues à choix (pigeons, trams, baguette scientifique, pirate à la retraite…), **SDF qui viennent te demander de l'argent**, 1 000 € en poche à chaque ouverture du jeu (réglable).
- **Travaux sur les voies** (cônes, barrières, ouvriers, pelleteuse, 30 km/h, trafic ralenti) et **contrôles de gendarmerie** (papiers, alcootest, refus d'obtempérer, croissants offerts) dans les villes.
- **Métiers** : 12 services jouables (coiffeur, libraire, boulanger, pompier, gendarme, médecin, livreur…) via la touche **F4** ou les boutiques de rue (salon, librairie, boulangerie) ; **personnage modifiable** (touche **F2** ou chez le coiffeur) ; les gendarmes arrêtent des conducteurs IA qui commettent des infractions.
- Vibrations de manette, figures (looping, tonneau, inversé), boost, atterrissage auto, caméra 1re / 3e personne.

## Développement

Le jeu est un seul `index.html` autonome. Aucune étape de build n'est nécessaire.

## Crédits & licences

Code : MIT (voir `LICENSE`). Cartes réelles : © contributeurs OpenStreetMap (ODbL) ; altitudes : Open-Meteo / Open-Elevation selon disponibilité. Tous les sons et musiques sont générés dans le navigateur.
