# TamagoChoupie — version jouable en ligne

Jeu 3D d'aventure et de survie : Choupie, un bébé dragon né seul sur une île sauvage. Fait avec Godot 4.7. Gratuit, sans compte et sans publicité.

**Jouer : https://tuzilucas.github.io/Tamachoupie/**

Fonctionne dans le navigateur de l'ordinateur et du téléphone (Chrome, Edge, Firefox, Safari récents). La partie est
sauvegardée dans le navigateur de l'appareil.

**Pour qui.** Pour tous ceux qui veulent jouer, petits et grands. Une [notice illustrée](https://tuzilucas.github.io/Tamachoupie/notice/)
explique l'histoire et les commandes.

## État au 30/12/2026

| Façon de jouer | Version | Où |
|---|---|---|
| **Navigateur** (conseillé) | 2.0.0.29940941, du 05/12/2026, vérifiée en ligne | [Jouer](https://tuzilucas.github.io/Tamachoupie/) |
| Android et Windows | 2.0.0.29920377, **plus ancienne**, mise en téléchargement le 23/11/2026 | [Page de téléchargement](https://tuzilucas.github.io/Tamachoupie/telecharger.html) |

Détail : [docs/ETAT.md](docs/ETAT.md). Versions : [CHANGELOG.md](CHANGELOG.md).

## État réel / écarts connus

- **La page de téléchargement affiche le numéro de la version en ligne**, mais donne les fichiers plus anciens du 23/11/2026.
- **L'application Android porte une ancienne signature** : la prochaine ne pourra pas s'installer par-dessus. Pour ne pas
  perdre sa partie, mieux vaut jouer dans le navigateur.
- Le fichier Windows à la racine du dépôt est plus récent que celui de la page, mais aucune page n'y mène.
- La liste « Nouveautés » s'arrête au 28/11/2026, alors que quatre versions sont sorties ensuite.
- `CREDITS.md` indique une licence MIT pour des créations du jeu, alors que `LICENSE` réserve tous les droits. À clarifier ;
  d'ici là, `LICENSE` explique ce qui s'applique selon la date.

## Commandes

- **Téléphone** : pouce gauche = joystick ; glisser à droite = caméra ; le bouton rond fait l'action proposée
  (caresser, cueillir, manger, dormir…) ou **sauter** ; en l'air il fait **battre des ailes**, maintenu il **plane**.
  Toucher deux fois l'écran pour passer la cinématique.
- **Ordinateur** : ZQSD / WASD ou flèches pour marcher, **Espace** pour sauter / voler / planer (maintenu),
  **F** pour souffler (fumée du bébé, flammes plus tard), **clic droit glissé** pour tourner la caméra, **molette**
  pour zoomer, double clic pour passer la cinématique.

Si le jeu rame sur un ordinateur ou un téléphone peu puissant, il passe tout seul en qualité légère ; on peut aussi
la forcer en ouvrant **https://tuzilucas.github.io/Tamachoupie/?qualite=basse**.

## Ce dépôt

Il ne contient que la version exportée du jeu, fabriquée par un programme à partir du projet Godot, qui n'est pas ici.

| Élément | Rôle |
|---|---|
| `index.*` | Le jeu pour navigateur. **Ne pas modifier à la main** : chaque version remplace tout |
| `telecharger.html`, `version.json`, `nouveautes.json` | Page de téléchargement, numéro et nouveautés |
| `notice/` | La notice illustrée |
| `CREDITS.md` | Origine des modèles et des sons, recopiée à chaque version |
| `docs/`, `POCKY.md` | État du dépôt, résumé court, anciens textes |

## Prochaines étapes

Mettre à jour les versions Android et Windows. Aucune date annoncée.

## Licence

Le jeu se télécharge et se joue librement, à titre personnel. Son code et ses créations originales restent la propriété de
leur auteur (tous droits réservés) ; les ressources tierces gardent leurs licences. Voir [`LICENSE`](LICENSE) et
[`CREDITS.md`](CREDITS.md).
