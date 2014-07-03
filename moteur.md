[page d'accueil](Home)

[brainstorming](brainstorming)

* **Moteur :**
 * Moteur Graphique utilisé : Ogre 3d
 * Moteur Physique : ?
 * divisions des calculs en multi-joueurs et envoi des données ;
 * système de sandbox/collision, la sandbox influant sur les chances de touchers de l'adversaire ; 
 * possibiltés des dégâts : raté, réussi, critique (avec différents critiques : bonus dégâts, ralentissement,         abaissement des jauges, destructions des armes, contrôle) ;  
 * raccourcis libres (options) ;
 * boutons de positions unités avancés (triangle, ligne, cercle, tortue, charge, etc.) ;
 * pathfinding ;
 * multi-joueurs ;
 * sauvegarde ;
 * en multi-joueurs : possibilité de déconnection avec listing des choses à faire + ralentissement léger du jeu ;

***

###Plus en détail  

***divisions des calculs en multi-joueurs et envoi des données ;***  
En multi-joueurs, il y a l'hôte et les autres, et l'hôte fait en général tous les calculs, le but ici est d'alléger le rôle de l'hôte en donnant une partie des calculs à faire aux autres. Chaque PC s'occupe de la race qu'il gère (au moins).  
*à voir :*  
Gestion des IA, évènements, interractions (JE te tape, mais TU reçois : donc qui calcul ?), autre ?

***système de sandbox/collision, la sandbox influant sur les chances de touchers de l'adversaire ;***  
Quelle forme prend la sandbox, sandbox unique ou multiple (sandbox de formation, sandbox de collision, etc.) ?  

***raccourcis libres (options) ;***  
configuration manuelle ajustable, sans touche bloquée.

***boutons de positions unités avancés (triangle, ligne, cercle, tortue, charge, etc.) ;***  
formations des unités, comment gérer les collisions/déplacements groupés/ etc.

***pathfinding ;***  
adapter la map pour simplifier le pathfinding.


