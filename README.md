# OMNIA Télémétrie

Canal officiel de distribution des versions compilées pour Windows et Android. Aucune inscription à GitHub n'est nécessaire pour installer les mises à jour.

## Essai public 2.3.29

[Télécharger l’installateur Windows x64](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.29/OMNIA_TELEMETRY_Mise_a_jour_2.3.29.exe) · [Notes et limites](releases/v2.3.29/NOTES.txt)

Affichage du vaisseau stabilisé, rotation limitée et intitulés des sièges simplifiés. Conservez l’application Android actuelle. Installateur non signé, à tester sur votre matériel. Cette version ne remplace pas la version automatique.

SHA-256 Windows `84fd878c3001a8c3e7e25198545fe28764b7ab16e25eda35aee5329800d1083c`

## Version stable 2.3.26

- [Installation Windows](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.26/OMNIA_TELEMETRY_Mise_a_jour_2.3.26.exe)
- [Application Android](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.9/OMNIA_TELEMETRY_Tablette_2.3.9.apk)

Installez la mise à jour sur le PC en premier, puis reconnectez la tablette. Le lot 2.3.26 conserve le lanceur Android signé 2.3.9 à l’identique. Le PC sert la nouvelle interface à la tablette. Si une proposition Android apparaît pendant la mise à jour du PC, attendez son redémarrage avant de reconnecter la tablette.

### Version 2.3.26

- Filtrage des points colorés isolés du HUD en mouvement. Les plus petites marques de dégâts peuvent aussi être filtrées.

- Bouclier arrière réaligné. La face sélectionnée indique les points estimés (≈) et la santé mesurée (%). Chaque sélection repart de 100 points, avec +60 ou −60 par commande envoyée. Le pas négatif reste à vérifier. La redistribution et les limites du jeu ne sont pas connues. ÉQUIL. efface l’estimation.

- Suivi expérimental de la rotation visible dans le HUD en l’absence de cap. Si la silhouette reste fixe et que le cap manque, la tablette ne peut pas mesurer le virage.

- Liberator 3D retravaillé et filtrage du décor. Les couleurs de dégâts projetées depuis le HUD sont indicatives. Leur position reste à valider en vol.

- Correction de l’effacement du HUD après réception et ajout du diagnostic de capture.

- Dans Touches de vol sur le PC, cochez « Partager la zone HUD du jeu avec la tablette » et enregistrez. Option désactivée par défaut, réservée au format 16/9 avec Star Citizen au premier plan. La mention HUD · 3D apparaît avec un modèle chargé et un cadrage reconnu. HUD DIRECT indique la vue filtrée de secours. Sinon le modèle habituel reste disponible.
- La zone de l’hologramme en haut à gauche est transmise sur le réseau local aux tablettes connectées. Les superpositions visibles dans cette zone peuvent aussi apparaître. Utilisez un réseau de confiance. Aucune capture enregistrée sur disque. Décochez cette option pour arrêter le partage.
- Indicateurs du pilote sans fond carré, couleurs selon les niveaux.

- Voyants corrigés, constantes du pilote et rotation relative au premier cap reçu.
- PIPS → Systèmes pour le quantum, le radar, la survie et le refroidissement. Les touches sont facultatives et les valeurs estimées.

- Affichage 3D des vaisseaux compatibles et du personnage avec WebGL. La validation en jeu sur tablette reste en cours.

### Cockpit

- Bandeau d’alerte stabilisé, priorité aux alertes majeures et conservation du visuel pendant les interruptions d’image du même vaisseau.
- Jauges horizontales et boutons + près des faces configurées.

- En pilotage, le bouton PIPS remplace la vue centrale par la gestion de puissance. COCKPIT ramène au vaisseau. Dans CALER, recopiez les trois nombres du jeu. La tablette mémorise cette base par modèle et estime ensuite les variations à partir des touches envoyées. La télémétrie ne donne pas les points réels. Recalez après une redistribution automatique, un changement extérieur ou un appui sans effet.
- Sur PC, ouvrez Touches de vol. Vérifiez le profil avant de l’activer et enregistrez. H et J commandent les leurres et le brouillage. F5, F6 et F7 augmentent la puissance des armes, des moteurs et des boucliers. Alt gauche avec ces touches la diminue. Décochez l’option PIPS pour inverser ce sens. F8 rééquilibre. Les touches sont envoyées uniquement en vol, dans les modes pris en charge, jeu au premier plan. Évitez les commandes pendant une saisie.
- Vérifiez les raccourcis du pavé numérique dans le jeu avant de choisir le profil. Le 8, le 2, le 4 et le 6 visent les renforts avant, arrière, gauche et droite. Le 5 rééquilibre les faces. Une diminution directe par face reste à confirmer. OMNIA ne change pas les réglages du jeu.
- Hangar rejoint les commandes fixes. Compteur central, jauges H₂ et QT, boucliers indépendants des moteurs, voyants mineurs de proximité et armement discrets.
- Bioscan sans doublons, pictogrammes CIG, animation guidée par la fréquence cardiaque. En tourelle, le modèle du vaisseau accompagne les armes lorsque disponible. Les vues des tourelles individuelles et les stocks par canon restent indisponibles.
- Les essais utilisent des données et des frappes simulées. Le rendu Android et les commandes en jeu restent à vérifier.

En pilotage, Moteurs et Électricité occupent toute la largeur de la colonne au-dessus de Coque. NAV, SCM et Train sont espacés au-dessus de Boost. Les commandes indisponibles sont grisées. Utilisez Personnaliser pour choisir un côté, ajuster la position avec le numéro ou les flèches et enregistrer par mode.

Le téléchargement et la préparation laissent l'ancienne fenêtre ouverte. L'installation affiche son avancement, vérifie le nouveau démarrage et tente de récupérer l'ancienne version si nécessaire. Le journal de l'installation est disponible dans le dossier local OMNIA, sous update-status.txt.

La recherche des mises à jour est automatique. Le panneau permet de les installer en un clic et conserve la clé de télémétrie protégée sur le PC du joueur. Si une ancienne version ne s'ouvre plus, lancer directement l'installateur Windows ci-dessus.

Le cockpit suit le cap réellement transmis par le jeu, avec interpolation fluide et sans inventer une orientation absente. Le SDK ne fournit pas l'attitude 3D complète en espace.

**Ce dépôt contient uniquement les paquets distribuables et leurs informations de version.** Le code original OMNIA et les éléments de marque OMNIA restent réservés à leur titulaire. La distribution des installateurs permet leur utilisation par les joueurs et ne constitue pas une licence open source. Les éléments et composants tiers restent soumis à leurs propres licences ; Star Citizen et ses marques appartiennent à leurs titulaires. OMNIA Télémétrie est une application communautaire indépendante de CIG.

Les annonces sont signées par OMNIA et les paquets vérifiés avec SHA-256. Ne téléchargez pas d'installateur issu d'une autre source.
