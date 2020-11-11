# Introduction

Ce HUD utilise deux programmes :

- le `Master Program` ou programme maitre : C'est lui qui affiche le HUD sur l'écran
- le `Data Collection Program` ou programme de collecte des données : C'est lui qui va chercher les informations sur les machines

Ce HUD, en prenant en compte l'ensemble des liens possible permet de superviser jusqu'a 1368 machines sans compter les conteneurs qui n'ont pas besoin d'être liés pour être visible

Pour chacun des programmes, vous n'avez pas a renommer les slots ou quoi que ce soit, le script se charge de détecter lui même quoi est connecté où.

# Installation

#### Data Collection Program

Pour ce programme, copiez simplement le contenu du fichier [config.json](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/Data%20Collection%20Program/config.json) qui se trouve dans le dossier `Data Collection Program` puis une fois en jeu, faites un clic droit sur le panneau de programmation (Programming Board), sélectionnez Avancé puis cliquez sur Coller la configuration LUA depuis le presse papier

Pour fonctionner, le panneau de programmation doit être connecté a une Banque de données (Databank)

Un récepteur (receiver) est utilisé pour activer le panneau de programmation automatiquement (peu importe la taille du récepteur, un XS fera l'affaire)

Il ne requiert aucun slot, vous devez le lier en partant du récepteur vers le panneau de programmation (le lien sera alors bleu et non vert).

Si vous devez activer plusieurs panneaux de programmation a un même récepteur, vous pouvez ajouter un relai (relay) entre le récepteur et les panneaux de programmation.

Faites un clic droit sur le récepteur pour définir le canal par défaut qu'il utilisera. Vous pouvez choisir ce que vous voulez.

Connectez ensuite le panneau de programmation sur les machines que vous souhaitez superviser.

Pour plus de détails, vous pouvez vous référer au schéma de montage plus bas.

#### Master Program

Comme pour le Data Collection Program, il suffit de copier le contenu du fichier [config.json](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/Master%20program/config.json) qui se trouve dans le dossier `Master Program` puis, sur le panneau de programmation, collez la configuration lua.

Ce panneau de programmation doit être relié a un émetteur (emitter), a l'unité centrale (core) du construct et à toutes les banques de données utilisée pour les Data Collection Program.

**Modifications requises :**

Dans les paramètres LUA (clic droit sur le panneau de programmation > avancé > Modifier les paramètres LUA), vous devez changez les différents canaux utilisés pour activer les Data Collection Program en fonction de ce que vous avez saisi sur les récepteurs. ***ATTENTION: sur ce panneau de programmation, les canaux, doivent être entre guillemets***

Si vous avez peu de machines d'un même type, et que vous les avez raccordées a un même récepteur, vous pouvez saisir la même valeur dans plusieurs champs.

Si vous n'avez pas un certain type de machine, ce n'est pas important, le canal peut contenir n'importe quelle valeur, il ne sera pas utilisé.

Chacun de ses canaux sera utilisé pour rafraichir les données du type de machine sélectionné.

#### Conteneurs et Pôles de conteneurs

Par défaut la supervision du stockage est activé dans les paramètres LUA.
Vous pouvez la désactiver si vous ne l'utilisez pas.

Pour qu'un conteneur ou un pôle de conteneur (hub) apparaisse dans la liste, vous devez d'abord le renommer.

Le nom doit commencer par `MONIT_` suivi du nom de l'objet qu'il contient (en anglais).
Le préfixe `MONIT_` peut être modifié dans les paramètres LUA en changeant la valeur de `containerMonitoringPrefix`

Il n'est pas possible de déterminer les différents objets dans un conteneur, il faut donc que ce conteneur ne contienne qu'un seul type d'objet pour que ça fonctionne.

Si le nom d'objet est invalide, le type affiché sera "Error", la masse totale du contenu sera quand même comptabilisée mais pas le remplissage du conteneur ou le volume occupé.


Paramètres important pour la supervision du stockage (dans les paramètres lua):
- container_proficiency_lvl: Le niveau du talent de celui qui a posé le conteneur (permet de déterminer la contenance max)
- container_fill_red_level: le niveau de remplissage en dessous duquel la jauge de remplissage sera rouge
- container_fill_yellow_level: le niveau de remplissage en dessous duquel la jauge de remplissage sera jaune

#### Schéma de montage

![Mounting Scheme](https://github.com/Jericho1060/DU-Industry-HUD/blob/main/ressources/images/DU_Industry_HUD_Mounting_2.jpg?raw=true)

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
- enableContainerMonitoring: active ou désactive la supervision des conteneurs et pôles de conteneurs
- refreshSpeed : la vitesse d'actualisation des données machines en secondes (1 par défaut)
- elementsByPage : combien d'éléments sont affichés sur chaque page du HUD (20 par defaut)
- dateFormat : le format de la date et de l'heure sur le HUD (par défaut sur "en", "fr" est possible, d'autres formats seront ajoutés plus tard)
- summertime : Si votre pays utilise l'heure d'été et applique le changement d'heure vous pouvez activer cette option (elle est désactivée par défaut)