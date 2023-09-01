La vidéo ci-dessous montre quelques captures d'écran de la représentation visuelle d'objets sonores réalisée dans Processing. 

https://github.com/Xon77/Live4Life/assets/1010040/389c4627-e439-4364-9c99-6f9b1331ebd6

***

# Mise en place

Le code dans [Processing](https://processing.org/download), qui est disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Live4Life_to_Processing13), fonctionne avec la version 4.3 de Processing et nécessite l'installation dans Processing de la librairie externe oscP5, disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Processing_libraries/oscP5) ou directement [sur internet](https://sojamo.de/libraries/oscp5/).

Afin que les données sonores dans SuperCollider soient transmises via OSC dans Processing : 
1. La variable `~visualizeProcessing` doit être égale à 1 dans le fichier [`_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L20). Il est donc nécessaire d'évaluer la ligne après avoir modifié la variable à 1. Voir [le début du processus d'installation dans le ReadMe](https://github.com/Xon77/Live4Life#installation) pour savoir comment évaluer une ligne de commande dans SuperCollider. 
2. Le fichier [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) doit être évalué, soit en sélectionnant tout le fichier ou bien simplement avec [cette ligne dans le fichier `_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L156). Si cette ligne a déjà été évaluée, arrêtez l'exécution de certaines fonctions du langage via `Stop` dans the menu `Language` ou le raccourci clavier Control (on Windows) / Command (on Mac) + `.` et ré-évaluez le fichier [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) comme indiqué précédemment.

***

# Détails sur les données sonores générées à partir de SuperCollider et transmises via OSC

***

# Mapping