# OMNIA Télémétrie

Canal officiel de distribution Windows et Android. Aucun compte GitHub nécessaire.

## Version 2.3.32
- [Installateur Windows x64](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.32/OMNIA_TELEMETRY_Mise_a_jour_2.3.32.exe)
- [Application Android](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.32/OMNIA_TELEMETRY_Tablette_2.3.32.apk)
- [Notes et limites](releases/v2.3.32/NOTES.txt)

Suivi des petits mouvements visibles sur le HUD du jeu. Dans Touches de vol sur le PC, activer « Suivre la rotation via le HUD du jeu » et enregistrer. Star Citizen doit être au premier plan en 16/9. Voir le diagnostic HUD dans les réglages de la tablette. La première silhouette reconnue sert de référence. Le modèle suit les décalages et la rotation observés dans le plan de l’écran, avec lissage et amplitude limitée. Les commandes et les boucliers restent fixes. Le cap seul ne déclenche plus de rotation artificielle. Les axes 3D réels de roulis et de tangage ne sont pas fournis.

Le PC calcule les décalages. Quand le modèle ou l’image du catalogue est chargé, la tablette reçoit les mesures sans flux PNG. Le mode léger reconnaît aussi les clients Android OMNIA sans numéro de système. Le suivi se suspend lorsque la page est masquée ou lorsque les PIPS sont affichés.

Le bandeau Quantum s’affiche dès le passage en NAV. Les réglages de la tablette indiquent les données reçues. Le suivi facultatif du HUD peut fournir une silhouette de secours si le catalogue est indisponible.

Sur le PC, ouvrir OMNIA, vérifier les mises à jour puis installer. Attendre le redémarrage du relais avant de reconnecter la tablette. L'APK signé 2.3.9 est conservé à l'identique ; l'interface se met à jour depuis le PC.

PIPS : activer les touches de vol, garder Star Citizen au premier plan. Alt gauche + F5/F6/F7 augmente, F5/F6/F7 diminue ; F8 rééquilibre. Les touches des systèmes auxiliaires doivent correspondre à leurs assignations dans le jeu. Les quantités PIPS affichées sont estimées, la calibration est manuelle.

Le lancement Quantum est proposé seulement lorsque la télémétrie confirme la charge, calibration et action disponible. Les mouvements se limitent aux données effectivement reçues ; ni l'attitude 3D complète ni les dégâts localisés sur la coque ne sont transmis par cette API.

En cas de problème, [version 2.3.26 précédente](https://raw.githubusercontent.com/madoredylan01-debug/omnia-telemetry-/main/releases/v2.3.26/OMNIA_TELEMETRY_Mise_a_jour_2.3.26.exe). Les tests automatisés simulent le jeu et les opérations Windows ; les essais réels en jeu restent nécessaires. Le journal d'installation est dans le dossier local OMNIA, update-status.txt.

**Ce dépôt contient uniquement les paquets distribuables et leurs informations de version.** Le code original OMNIA et les éléments de marque OMNIA restent réservés à leur titulaire. La distribution des installateurs ne constitue pas une licence open source. Les composants tiers restent soumis à leurs propres licences. OMNIA Télémétrie est une application communautaire indépendante de CIG.

Les annonces sont signées par OMNIA, les paquets vérifiés avec SHA-256. L'installateur Windows n'est pas signé Authenticode. Ne téléchargez pas d'installateur issu d'une autre source.
