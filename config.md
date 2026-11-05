# Configuration — Arrière-plan HD Spotlight (Windows à la une)

Ce module offre une expérience inspirée de Windows Spotlight ("À la une"), avec des banques d'images d'art, de sciences, de nature et d'histoire en haute définition, adaptées à la résolution de votre moniteur.

## Paramètres de configuration (`config.json`)

- `enabled` (booléen) : active ou désactive globalement l'affichage des arrière-plans Spotlight.
- `enabled_themes` (liste de chaînes) : identifiants des thèmes d'images actifs dans le roulement :
  - `"nasa_hubble"` : télescopes spatiaux Hubble et James Webb.
  - `"deep_sky"` : nébuleuses, galaxies et observatoires mondiaux.
  - `"maps"` : cartographie ancienne, globes et cartes géographiques historiques.
  - `"geography"` : grands paysages naturels, fjords, montagnes et littoraux.
  - `"marine_animals"` : faune sous-marine, cétacés et récifs coralliens.
  - `"land_animals"` : mammifères sauvages et grande faune terrestre.
  - `"architecture"` : monuments du patrimoine mondial et ouvrages d'art.
  - `"fine_arts"` : chefs-d'œuvre de peinture classique des musées internationaux.
  - `"social_movements"` : histoire des luttes civiques et rassemblements citoyens.
  - `"botany"` : flore remarquable, orchidées et macrophotographie végétale.
  - `"microscopy"` : cristallographie, structures cellulaires et microscopie électronique.
- `session_mode` (chaîne) : fréquence de renouvellement visuel :
  - `"launch"` : une nouvelle image est sélectionnée à chaque démarrage d'Anki.
  - `"deck_change"` : changement d'image à chaque sélection d'un paquet.
- `favorites_ratio` (nombre) : proportion d'apparition des photos favorites enregistrées localement (de `0.0` à `1.0`, par défaut `0.5` pour une alternance équilibrée).
- `opacity_main` (nombre) : niveau d'opacité de l'image sur l'écran d'accueil principal (valeur entre `0.0` et `1.0`).
- `opacity_reviewer` (nombre) : niveau d'opacité de l'image lors des révisions (valeur entre `0.0` et `1.0`).
- `reviewer_image` (booléen) : affiche l'image d'arrière-plan pendant la révision des cartes.
- `toolbar_image` (booléen) : prolonge l'arrière-plan sous la barre de navigation supérieure d'Anki.
- `blur_radius` (entier) : rayon du flou artistique appliqué à l'image (`0` pour désactiver).
- `background_position` (chaîne) : positionnement de l'image (ex: `"center"`, `"top"`, `"bottom"`).
- `background_size` (chaîne) : mode de couverture de l'écran (`"cover"` pour remplir tout l'espace, `"contain"` pour conserver le ratio sans découpe).
- `show_deckbrowser_bar` (booléen) : affiche le bandeau de contrôle discret au bas de la liste des paquets.
- `max_cached_images` (entier) : nombre maximum de photos téléchargées conservées simultanément dans le cache local.
- `adapt_screen_resolution` (booléen) : détecte la résolution physique du moniteur (Full HD, 2K/QHD, 4K/UHD, Retina) pour charger l'image au format optimal.
- `custom_flickr_sources` (liste) : sources personnalisées ajoutées par l'utilisateur (URL de profils Flickr, identifiants ou requêtes de mots-clés).

## Raccourcis de contrôle en révision

- **J'aime cette photo** (`Ctrl+J`) : enregistre la photo définitivement dans vos favoris locaux.
- **Je n'aime pas cette photo** (`Ctrl+K`) : retire la photo du roulement et l'inscrit sur liste noire.
- **Photo suivante** (`Ctrl+;`) : passe immédiatement à une autre image.
