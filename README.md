# ✨ YumeClicker

Jeu cliqueur anime de la famille Yume : clique sur l'orbe, récolte des éclats,
débloque 55 héros anime en photo (Gabimaru, Luffy, Zoro, Gojo, Kaoruko Ange,
Asta, Deku, Rengoku, Eren, Saber, Shanks, Vegeta, Sung Jinwoo, 4 héros
limités du week-end en rotation, 6 héros secrets à révéler par des
conditions cachées, 5 héros transcendants de très haut niveau et
12 héros de saison mensuels en rotation, un par mois), améliore leur production automatique et
monte de niveau.

Fonctionnalités : compte et synchro entre appareils (même compte que YumeCal
et YumeFig, jeu jouable sans compte en local), prestige avec bonus permanent,
orbes dorés bonus ×3, succès/badges, quêtes du jour, skins d'orbe (dont
skins de prestige), boss à cliquer équilibrés sur la puissance réelle du joueur
(dégâts des clics + 8 % de la production des héros par frappe, PV
proportionnés, améliorations de clic et de dégâts boss de haut niveau),
loot et temps de recharge, paliers de prestige, en-tête qui se replie au défilement, classement entre joueurs
connectés, clans Firebase avec production commune et classement de clans,
événements week-end ×1,5 avec héros limité, roue de la fortune quotidienne
avec récompense affichée clairement, collection de cartes des héros et
8 cartes spéciales à acheter avec bonus de collection, niveaux de carte
en fusionnant 3 doublons, bouton Paramètres
(notifications de niveau et de succès, animations du fond, sons et
volume, vibrations, mode nuit automatique selon l'heure), nuit étoilée animée
qui évolue avec le niveau, fusions dorées de 10 copies, saisons mensuelles
avec score, classement de saison, récompenses selon le rang et badges,
arbre de talents en 4 branches financé par les points de prestige, boutique
de prestige permanente, marché noir avec 3 offres limitées quotidiennes,
donjons de 5 boss enchaînés avec coffre final, Tour de l'infini à étages
de boss avec record personnel, équipement de l'orbe (arme, armure,
amulette), guilde de héros avec missions et butin au retour, pêche aux
éclats en mini-jeu de réflexe, événement de clan hebdomadaire avec
objectif commun, météo du monde avec bonus du jour, animaux familiers
qui cliquent tout seuls à côté de l'orbe (13 espèces dont licorne, slime,
robot, corbeau et tortue géante à pouvoirs spéciaux, évolutions en
3 stades), main automatique déblocable et améliorable en 15 niveaux
(onglet Améliorations : elle clique visiblement sur l'orbe de 0,5 à
16 clics/s, chaque clic vaut le clic du joueur plus 2 % à 25 % de la
production des héros, interrupteur pause/reprise, compteur de clics
automatiques, repart à zéro au prestige), pluies d'éclats aléatoires
à attraper, achats de héros et
familiers en ×1, ×10 ou ×100, statistiques avancées avec historique graphique,
production par héros et origine des éclats, calendrier de l'avent de décembre
(une case par jour jusqu'au 25, rattrapage des jours passés jusqu'au
31 décembre, récompenses plafonnées à quelques minutes de production,
cartes et bonus ×3 sur certaines cases), codes secrets à usage unique
(onglet Cadeaux, bonus plafonnés), images des héros en plein cadre
centrées sur le personnage, thèmes Nuit étoilée, Pastel
kawaii, Bordeaux et LEGO, sauvegarde locale, gains hors ligne, PWA installable.

Équilibrage longue durée : bonus et gain de prestige logarithmiques,
niveau logarithmique, coûts des héros qui montent fort à chaque copie,
récompenses plafonnées à quelques minutes de production, fusions et
familiers plafonnés. La progression se compte en semaines.

Navigation pensée pour le mobile : 4 grandes catégories (Jeu, Progression,
Collection, Social) avec sous-sections, barre du bas avec les accès principaux
et recherche de section. Chaque destination se trouve en 2 taps maximum.

Les clans, le classement et les saisons utilisent Firestore. Si les règles
ne sont pas encore publiées, l'application affiche le texte exact à ajouter
dans la console Firebase (collections `leaderboard`, `seasonScores`, `clans`
et `clanMembers`). La synchro de la partie et le jeu local fonctionnent sans
ces règles supplémentaires.

En ligne : https://mikey1234552525.github.io/yumeclicker/
