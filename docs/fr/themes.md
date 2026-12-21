# Thèmes et apparence

**Réglages → Apparence** regroupe le thème, les palettes, la densité, les polices et les animations.

## Thème : clair, sombre ou automatique

Trois choix exclusifs, affichés en contrôle segmenté avec l'état courant (« Thème affiché actuellement : clair/sombre ») :

- **Clair** : force le thème clair.
- **Sombre** : force le thème sombre.
- **Automatique** : suit le thème clair/sombre de Windows, en direct (événement `prefers-color-scheme`) et sans redémarrage.

Cliquer sur un choix manuel désactive toujours la planification horaire et s'applique réellement. Correctif associé : dans la version 3.0.2, un réglage hérité `autoTheme = "system"` pouvait masquer le choix « Clair » (le thème restait sombre quand Windows était sombre). Les réglages enregistrés sont désormais migrés au chargement (`AppSettings::normalize`) : `autoTheme = system` est converti en `off`, le thème explicite reprend la main.

## Planification horaire (option)

Sous le thème, un interrupteur **Planification horaire** active une plage où le mode sombre s'applique automatiquement :

- début et fin en heures pleines (0–23), avec gestion du passage de minuit (ex. 19 h → 7 h) ;
- une seule planification à la fois ; le contrôle est un vrai interrupteur avec état visible, sans menu déroulant ;
- quand elle est active, un choix manuel dans le thème la désactive ;
- l'interface réévalue le thème chaque minute.

## Palettes

- **12 palettes Confluo** et **14 palettes classiques** (Catppuccin Mocha/Macchiato/Frappe/Latte, Nord, Dracula, Tokyo Night, Gruvbox sombre/clair, Solarized, One Dark, Rosé Pine, Ayu Dark), présentées en cartes avec aperçu.
- **32 pastilles d'accent** + sélecteur de couleur personnalisé (hex `#rrggbb`).
- **Créer ma palette** : 1 à 3 couleurs de base génèrent une palette dérivée complète (`custom-<slug>`), jusqu'à 24 palettes personnalisées.
- Contrastes vérifiés AA par les tests d'apparence ; les couleurs de l'interface passent uniquement par des jetons de thème.

## Typographie, densité et animations

- Polices UI et mono (polices intégrées ou polices importées en `.woff2/.woff/.ttf/.otf`), taille 10–24 px.
- Densité compacte ou confortable.
- Interrupteur **Animations** : désactive les transitions via `data-motion="off"` ; `prefers-reduced-motion` est toujours respecté.
- Les animations de menus, dialogues et panneaux utilisent les jetons `--dur`, `--dur-fast`, `--dur-slow` et `--ease-out`.

## Menus déroulants

Les menus (actions d'historique, effort de réflexion, pièces jointes…) partagent le même composant Radix stylé :

- ouverture/fermeture animées (fondu + échelle, origine ancrée sur le déclencheur) ;
- survol et focus clavier unifiés (fond `accent-soft`, texte accent), navigation aux flèches, Entrée, Échap ;
- état sélectionné explicite pour les menus de choix (`MenuRadioGroup`/`MenuRadioItem` et coche alignée) ;
- séparateurs et libellés de groupe cohérents.
