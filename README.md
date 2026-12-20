# Chronicles of Eldoria 3D (Chroniques d'Eldoria)

RPG en 3D à la première personne, jouable dans le navigateur (PC et mobile), en un seul fichier `index.html` (three.js r128 chargé depuis cdnjs).

Le sorcier Malgor a volé l'Œil de Braise, la pierre de feu du volcan, et veut réveiller le Titan des montagnes. On explore une île médiévale, on combat des monstres (jusqu'à des géants de 90 m), on récolte bois et fer, on forge des armes, on construit murailles, maisons, portes, tours, villages et châteaux, et on recrute une armée et des ouvriers. Volcan, forêts de séquoias, portails, cycle jour-nuit et météo.

## Jouer

Ouvrir `index.html` dans un navigateur récent, ou activer GitHub Pages (branche `main`, dossier racine).

Sur PC, la plupart des actions passent par le clavier (liste complète dans le menu « Commandes ») ; Tab ouvre la carte (avec sa légende), J le journal des quêtes, E sert à parler, commercer, ouvrir ou dormir. Les commandes sont détaillées dans le menu du jeu (« Commandes »). Sur mobile : stick à gauche, glisser à droite pour regarder, toucher pour frapper.

## Progression

L'île est découpée en zones : autour du village, seulement des loups et des gobelins ; plus on s'éloigne, plus les monstres sont forts. Une flèche dorée (en haut à gauche), une colonne de lumière et un cercle sur la carte indiquent toujours la prochaine quête.

Une cinématique d'introduction présente l'histoire (Entrée ou bouton « Passer » pour la sauter). Les grands moments (fresque de la ruine, chaque château libéré, chute de Malgor, Titan, épilogue) ont leur scène, et les personnages parlent dans des boîtes de dialogue.

1. Parler à Maël, puis ouvrir son coffre : épée de fer et bouclier en bois.
2. Chasser 5 loups, revenir voir Maël : arc long, potions, or.
3. Trouver le trésor de la vieille ruine gardée par des gobelins : lance et réceptacle de cœur.
4. Libérer les châteaux un par un (Fort des gobelins, Fort des ossements, Citadelle des ogres, Forteresse noire) : le chef de chaque château laisse tomber une arme, un bouclier ou un cœur.
5. Terrasser le Titan des montagnes, puis rapporter l'Œil de Braise à Maël : épilogue, le volcan s'apaise (éruptions bien plus rares).
6. Chapitre II, les Seigneurs de l'Abîme : trois boss finaux ultra forts. Vorgath, le Roi-Démon des cendres (16 000 PV, près du volcan), Nyxara, la Reine de l'Abîme (22 000 PV, se téléporte derrière le joueur) et Kor'Thal, le Dévoreur de mondes (34 000 PV, ondes de choc par trois). Ils sont présents dès le début du jeu dans leur repaire d'obélisques, avec trois phases chacun, pluie de météores (sortir des cercles), ondes de choc (sauter par-dessus), salves de boules de feu et invocations. Chaque victoire rend les coups du joueur 25 % plus puissants.

Chaque château libéré délivre un allié (capitaine Elric, sœur Ysolde qui soigne, Brann le forgeron). Quatre marchands (Clairval, Pierrefeu, Bourg-aux-Saules, Havre-Brume) vendent potions, armes, boucliers et réceptacles de cœur, et rachètent bois, fer et viande. On peut entrer dans toutes les maisons : lit (dormir jusqu'à l'aube), cheminée, table, étagères.

Des coffres sont cachés dans chaque zone (visibles sur la carte), et les monstres puissants peuvent laisser tomber du butin. Le bouclier réduit les dégâts reçus (de 20 % à 65 %).

## Qualité graphique

Bouton « Qualité » sur le menu : basse, moyenne ou élevée. La résolution s'ajuste aussi automatiquement si le jeu passe sous 40 images/s.

## Historique

- v16 : on ne passe plus à travers le plancher des maisons (la hauteur du joueur suit le plancher), et les maisons surélevées ont un escalier de pierre jusqu'au sol, sur lequel on monte vraiment.
- v15 : l'or est plus dur à gagner (monstres 1 à 4 or, artisans 1 or toutes les 5 s, impôt des villageois divisé par 4, prix de revente et récompenses en or divisés par 2, château conquis +120 or) ; les maisons sur une pente ne flottent plus (soubassement en pierre jusqu'au sol, marches prolongées, étals des marchands posés au point le plus bas).
- v14 : quatre saisons d'environ 8 minutes chacune (3 jours) : feuillage et herbes orangés en automne, neige au sol, sur les arbres et les toits en hiver, chutes de neige, pluie plus fréquente en automne. Froid et chaleur : en hiver (et les nuits d'automne, ou en montagne) il faut un vêtement assez chaud, sinon on perd de la vie ; en été, un manteau de fourrure donne trop chaud et le soleil de midi tape sans chapeau. Les feux, les maisons et les châteaux libérés réchauffent. Touche K (ou 🧥) pour changer de vêtement. Neuf nouveaux étals : Margot la tailleuse (capes, manteaux, chapeau de paille), Aldric l'alchimiste (potion de chaleur, élixirs de force et de vitesse), Rosalie la boulangère (pain, soupe chaude, tarte), Ilse la bijoutière (anneau de vigueur, amulette de régénération, bague de l'or).
- v13 : sauvegarde automatique (toutes les 15 s et en quittant la page) : niveau, inventaire, quêtes, châteaux libérés, coffres ouverts, boss vaincus, armée. Le menu propose « Continuer la partie » et « Nouvelle partie ». Le monde est regénéré à l'identique grâce à une graine enregistrée ; la qualité graphique est fixée par la sauvegarde. Les constructions ne sont pas encore sauvegardées.
- v12 : chapitre II avec trois boss finaux ultra forts (Vorgath, Nyxara, Kor'Thal), cinématiques et dialogues, attaques spéciales (météores, ondes de choc à sauter, téléportation, salves, invocations), trois phases par boss, repaires d'obélisques, bonus de force après chaque victoire.
- v11 : histoire complète (Malgor, l'Œil de Braise, le Titan) avec cinématiques et dialogues ; maisons dans lesquelles on entre (meubles, cheminée éclairée, lit pour dormir) ; trois hameaux et quatre marchands ; alliés libérés dans les châteaux ; journal des quêtes (J) ; légende de la carte et noms des villages ; île réduite d'environ 30 % (moins de marche, monstres et châteaux recalculés) ; nouvelle mer (vagues, reflets du ciel, éclats du soleil). La v10 est conservée sur la branche `v10-avant-histoire`.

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
