# Introduction

Ce HUD utilise deux programmes :

- le `Master Program` ou programme maitre : C'est lui qui affiche le HUD sur l'écran.
- le `Machine Control Program` ou programme de controle des machines : il est facultatif, il permet le contrôle des machines qui lui seront reliées.

Ce HUD, en prenant en compte l'ensemble des liens possible permet de superviser jusqu'a 1368 machines.

Pour chacun des programmes, vous n'avez pas a renommer les slots ou quoi que ce soit, le script se charge de détecter lui même quoi est connecté où.

# Installation

#### Machine Control Program

*Ce Programme n'est pas obligatoire, il ne sert que pour le contrôle a distance des machines*

Pour ce programme, copiez simplement le contenu du fichier [config.json](https://raw.githubusercontent.com/Jericho1060/DU-Industry-HUD/main/Machine%20Control%20Program/config.json) qui se trouve dans le dossier `Machine Control Program` puis une fois en jeu, faites un clic droit sur le panneau de programmation (Programming Board), sélectionnez Avancé puis cliquez sur Coller la configuration LUA depuis le presse papier

Pour fonctionner, le panneau de programmation doit être connecté a une Banque de données (Databank)

Un récepteur (receiver) est utilisé pour activer le panneau de programmation automatiquement (peu importe la taille du récepteur, un XS fera l'affaire).

Il ne requiert aucun slot, vous devez le lier en partant du récepteur vers le panneau de programmation (le lien sera alors bleu et non vert).

Si vous devez activer plusieurs panneaux de programmation a un même récepteur, vous pouvez ajouter un relai (relay) entre le récepteur et les panneaux de programmation.

Faites un clic droit sur le récepteur pour définir le canal par défaut qu'il utilisera. Vous pouvez choisir ce que vous voulez.

Connectez ensuite le panneau de programmation sur les machines que vous souhaitez superviser.

#### Master Program

Comme pour le Data Collection Program, il suffit de copier le contenu du fichier [config.json](https://raw.githubusercontent.com/Jericho1060/DU-Industry-HUD/main/Master%20program/config.json) qui se trouve dans le dossier `Master Program` puis, sur le panneau de programmation, collez la configuration lua.

Ce panneau de programmation doit impérativement être relié au Core du construct sur lequel il se trouve.

Si vous souhaitez utiliser la fonction de controle des machines, il devra aussi être relié a un émetteur (emitter) et à toutes les banques de données utilisée pour les Machine Control Program. Dans ce cas, vous devez aussi configurer les cannaux de communication utilisé par les receiver dans le programme: dans les paramètres LUA (clic droit sur le panneau de programmation > avancé > Modifier les paramètres LUA), vous devez changez les différents canaux utilisés pour activer les Machine Control Program en fonction de ce que vous avez saisi sur les récepteurs. ***ATTENTION: sur ce panneau de programmation, les canaux, doivent être entre guillemets***

Si vous avez peu de machines d'un même type, et que vous les avez raccordées a un même récepteur, vous pouvez saisir la même valeur dans plusieurs champs.

Si vous n'avez pas un certain type de machine, ce n'est pas important, le canal peut contenir n'importe quelle valeur, il ne sera pas utilisé.

#### Mounting Scheme

For monitoring Only:

![Full Mounting Scheme](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/ressources/images/DU_Industry_HUD_Mounting_MONITORING.jpg?raw=true)

Full Mounting With Control:

![Full Mounting Scheme](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/ressources/images/DU_Industry_HUD_Mounting_FULL.jpg?raw=true)

#### Schema de montage

Uniquement pour la supervision :

![Monitoring Only Mounting Scheme](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/ressources/images/DU_Industry_HUD_Mounting_MONITORING.jpg?raw=true)

Montage complet avec contrôle des machines :

![Full Mounting Scheme](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/ressources/images/DU_Industry_HUD_Mounting_FULL.jpg?raw=true)

#### Options

En modifiant les paramètres LUA, vous trouverez aussi ces options:

- enableRefinerMonitoring: active ou désactive la supervision des Raffineurs
- enableAssemblyMonitoring: active ou désactive la supervision des Lignes d'assemblage
- enableSmelterMonitoring: active ou désactive la supervision des Fonderies
- enableChemicalMonitoring: active ou désactive la supervision des Industries chimiques
- enableElectronicsMonitoring: active ou désactive la supervision des Industries électroniques
- enableGlassMonitoring: active ou désactive la supervision des Fours de verrerie
- enableHoneycombMonitoring: active ou désactive la supervision desRaffineries d'alvéoles
- enableRecyclerMonitoring: active ou désactive la supervision des Recycleurs
- enableMetalworkMonitoring: active ou désactive la supervision des Industries métalurgiques
- enable3DPrinterMonitoring: active ou désactive la supervision des Imprimantes 3D
- enableTransferMonitoring: active ou désactive la supervision des unités de transfert
- enableRemoteControl: active ou pas le controle des machines (activé par défaut) (start/stop/batch/maintain)
- elementsByPage : combien d'éléments sont affichés sur chaque page du HUD (20 par defaut)
- dateFormat : le format de la date et de l'heure sur le HUD (par défaut sur "en", "fr" est possible, d'autres formats seront ajoutés plus tard)
- summertime : Si votre pays utilise l'heure d'été et applique le changement d'heure vous pouvez activer cette option (elle est désactivée par défaut)
- maxAmountOfElementsLoadedBySecond: par défaut sur 2000, indique le nombre d'élément chargé par seconde au démarrage du script, diminuez cette valeur si vous avez des erreur de CPU au démarrage du programme
- maxAmountOfRecipeLoadedBySecond: par défaut sur 10, indique le nombre de recettes chargées depuis le core par seconde chaque fois qu'une nouvelle page est affichée, si vous rencontrez des erreurs de CPU au changement de page, diminuez cette valeur
- contentFontSize: taille de la police de caractère pour le contenu des différents volets en pixels (par défaut 15)