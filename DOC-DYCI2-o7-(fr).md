DOC DYCI2/o7
==

© Victoire Siguret, Jean Bresson, Jérôme Nika — STMS lab IRCAM / CNRS / Sorbonne Université, 2018 



Dans le cadre du développement de la version 7 d'OpenMusic, nous avons intégré la librairie DYCI2 (Dynamics of Creative Improvised Interaction) à l'environnement OM : cette librairie a été conçue pour l'improvisation donc, et notamment pour une improvisation guidée. Elle travaille sur des séquences de labels abstraits (pouvant être des accords, des façons de jouer (vibrato, staccato...), des mouvements dans un morceau etc.), existant dans sa mémoire (que vous aurez chargée au préalable : un ou plusieurs morceaux segmentés avec ces mêmes labels). DYCI2 essaye alors de reproduire le style des éléments de sa mémoire en suivant un scénario - avec de nombreuses options possibles - que vous aurez défini. L'aspect novateur de cette librairie réside dans le fait que la génération d'une nouvelle séquence selon votre scénario n'est pas complètement aléatoire : elle répond aux contraintes imposées en choisissant une séquence de labels optimale (qui harmoniquement correspond bien par exemple). Vous avez donc dans cette documentation quelques précisions quant aux facultés de cette librairie (options disponibles etc.) et comment l'utiliser au sein d'OpenMusic. 








Segmenter un morceau de musique
-
Pour un fichier .wav, avec le logiciel AudioScuplt ` ? ` créez vous les marqueurs puis les labels que vous souhaitez en remplissant le champ `Label` dans les informations du marqueur (cmd + i). Ces labels peuvent être les accords correspondant à la partition du morceau par exemple. Si plusieurs marqueurs de suite ont le même label, vous pouvez ne mettre un label qu'au premier, OM comprendra que les suivants (jusqu'à un nouveau label non vide) valent le précédent. Sauvegardez les marqueurs dans un fichier sdif à la fin.  
    ![AudioScuplt example](Images/AudioSculpt.png "Marqueurs et labels")
         



Charger la mémoire dans OM
-
### Fichiers .wav
![Loading memory](Images/Chargement.png "Charger la mémoire")
On débloque les 4 boîtes bloquées (touche b) et on évalue les boîtes file chooser : on choisit dans celui connecté au sdiffile le fichier sdif contenant les marqueurs et les labels, et dans l'autre file chooser votre fichier audio .wav. Vous rebloquez ensuite ces boîtes (touche b), évaluez les suivantes et les rebloquez aussi.
                 

### Fichier midi




Créer un générateur
-
### Fichier .wav
#### Récupération des Labels 
Avec le patch GetLabels, connecté à la boîte sdiffile on formate le fichier et on récupère en première sortie les labels ordonnés de chaque marqueur ( ("nil" "nil" ... "C" "C" "A" "A" "G" "G" "G" ...) dans notre exemple), et en deuxième sortie, les segments de temps associés.
![Labels output](Images/SortieLabels.png "Sortie de GetLabels")
    	                

#### Générateur 
On utilise ici la commande `dyci2generator` : sur la borne `MEMORY`, on connecte la liste des segments associés aux labels : ils doivent être au format `("(debut1 fin1)" "(debut2 fin2)"... )`. On connecte sur la borne `LABLS` la liste des labels, au format `("lab1" "lab2"...)`. Cette boîte nous renvoie dans `self` un élément de la classe Generator de DYCI2 qui nous permettra de formuler des requêtes.
![Making a generator](Images/MakeGen.png "Making a generator")
    	        

### Fichier .midi




Faire des requêtes
-
### Requêtes
Commande `dyci2query` : on connecte sur la borne `SELF` un élément de la classe Generator et sur la borne `QUERY` une requête de labels existant sous la forme `("lab1" "lab2"...)`. Cette boîte nous renvoie une liste de segments associés aux labels de votre requête, de type `("(deb1 fin1)" "(deb2 fin2)"... )`. Il faut encore la mettre en forme et la remixer (crossfade etc.) pour qu'elle soit lue. 
![Making a query](Images/MakeQuery.png "Faire une requête")


### Paramètres
On a également nombre d'options pour les requêtes : avec la commande  `dyci2setparam` : on connecte sur la borne `SELF` un élément de la classe Generator, sur la seconde borne `TYPE` le type de vos arguments (pour l'instant il n'y a qu'"int"), sur la borne `PARAMETER` le paramètre que vous voulez changer (pour l'instant il n'y a qu'"avoid\_repetitions\_mode" et "max\_continuity") et dans la quatrième borne `VALUE` la valeur (au bon type) à laquelle vous voulez mettre le paramètre. 
![Setting parameters](Images/SetParam.png "Paramètres")  		
+ `avoid\_repetitions\_mode` : 
    - mis à 0 : empêche l'utilisation d'un même segment deux fois dans la séquence de sortie.
    - mis à 1 : lorsque plusieurs segments peuvent être utilisés pour la séquence de sortie, DYCI2 privilégie le segment le moins utilisé.
    
    - mis à 2 : permet d'utiliser un nombre infini de fois tout segement pour la séquence de sortie.

+ `max\_continuity`: prend en argument un entier naturel qui représente la taille acceptée d'une suite de segments dans la séquence de sortie qui se suivaient dans la mémoire d'origine. 0 oblige donc à sauter d'un segment à un autre non-voisin à chaque fois.



