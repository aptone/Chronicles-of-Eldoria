# Chronicles of Eldoria 3D (Chroniques d'Eldoria)

RPG en 3D à la première personne, jouable dans le navigateur (PC et mobile), en un seul fichier `index.html` (three.js r128 chargé depuis cdnjs).

On explore une île médiévale, on combat des monstres (jusqu'à des géants de 90 m), on récolte bois et fer, on forge des armes, on construit murailles, maisons, portes, tours, villages et châteaux, et on recrute une armée et des ouvriers. Volcan, forêts de séquoias, portails, cycle jour-nuit et météo.

## Jouer

Ouvrir `index.html` dans un navigateur récent, ou activer GitHub Pages (branche `main`, dossier racine).

Sur PC, la plupart des actions passent par le clavier (liste complète dans le menu « Commandes ») ; Tab ouvre la carte. Les commandes sont détaillées dans le menu du jeu (« Commandes »). Sur mobile : stick à gauche, glisser à droite pour regarder, toucher pour frapper.

## Progression

L'île est découpée en zones : autour du village, seulement des loups et des gobelins ; plus on s'éloigne, plus les monstres sont forts. Une flèche dorée (en haut à gauche), une colonne de lumière et un cercle sur la carte indiquent toujours la prochaine quête.

1. Parler à Maël, puis ouvrir son coffre : épée de fer et bouclier en bois.
2. Chasser 5 loups, revenir voir Maël : arc long, potions, or.
3. Trouver le trésor de la vieille ruine gardée par des gobelins : lance et réceptacle de cœur.
4. Libérer les châteaux un par un (Fort des gobelins, Fort des ossements, Citadelle des ogres, Forteresse noire) : le chef de chaque château laisse tomber une arme, un bouclier ou un cœur.
5. Terrasser le Titan des montagnes : bouclier sacré.

Des coffres sont cachés dans chaque zone (visibles sur la carte), et les monstres puissants peuvent laisser tomber du butin. Le bouclier réduit les dégâts reçus (de 20 % à 65 %).

## Qualité graphique

Bouton « Qualité » sur le menu : basse, moyenne ou élevée. La résolution s'ajuste aussi automatiquement si le jeu passe sous 40 images/s.

## Historique

- v1 : jeu complet (armée, construction, monstres géants, volcan, séquoias, portes, maisons).
- v10.1 : l'armée attaque enfin les géants (distances mesurées jusqu'au bord de leur corps : les soldats encerclent leurs jambes, les archers les visent à portée, dégâts ×1,5 contre les géants).
- v10 : cinq grandes montagnes escarpées (plusieurs sommets, neige, forêt au pied), visibles de loin grâce à une brume allégée en altitude ; cascades refaites : l'eau jaillit d'une source rocheuse au sommet, dévale le flanc et finit dans un bassin au pied ; coulées de lave sur le volcan (deux permanentes, une nouvelle à chaque éruption) qui brûlent, détruisent les constructions, embrasent les arbres puis refroidissent.
- v9 : panneau des touches affiché pendant le jeu sur PC (F1 ou bouton ⌨️ pour le masquer), indications contextuelles sous le viseur (parler, ouvrir un coffre, une porte, couper du bois, miner, forger, portail).
- v8 : éruptions du volcan environ toutes les 3 minutes (grondement d'alerte, colonne de feu, bombes de lave annoncées par des cercles rouges, dégâts aux personnages, monstres et constructions, arbres incendiés, cendres), cascades refaites (rideau d'eau animé, écume, bruine, bassin animé).
- v7 : combat repensé (les monstres tournent autour du joueur, annoncent leurs attaques par un flash orange, 2 attaquants à la fois au plus, les faibles fuient, les mages gardent leurs distances), retours de frappe (flash blanc, chiffres de dégâts, coups critiques, étincelles, recul, secousse), boss mis en scène (intro cinématique, nom et barre de vie, musique de combat, rage à 50 % avec renforts, attaque au sol annoncée par un cercle rouge, écran de victoire), forêts moins denses et arbres qui bougent beaucoup moins.
- v6 : tous les monstres redessinés en volumes arrondis (squelette articulé, araignée, sorcier, golem de pierre moussue, troll, ogre, démon ailé, titan), jambes rondes animées.
- v5 : marche animée (jambes et bras) des villageois, soldats et ouvriers, loups et gobelins plus réalistes, collision avec les pierres, dialogues plus gros, Maël prioritaire et tourné vers le joueur.
- v4 : personnages humains détaillés (bras, mains, visage, cheveux, casques, boucliers, arcs, outils), Maël en vieux sage, nouvelle texture du sol, mini-carte ronde centrée sur le joueur, vraie carte avec Tab (molette pour zoomer, noms des châteaux, ennemis visibles), interface PC allégée (actions au clavier). La v3 est conservée sur la branche `v3-avant-refonte`.
- v3 : progression façon Zelda en 30 minutes environ (zones de difficulté, quêtes guidées, coffres, butin des chefs, boucliers, réceptacles de cœur, nuit moins punitive).
- v2 : optimisation (arbres et rochers regroupés par zones et masqués hors champ, bâtiments et personnages fusionnés, environ 4 fois moins d'objets dessinés par image) et corrections d'affichage (sol, messages, HUD mobile, flammes, personnages qui traversaient la caméra).
