La vidéo ci-dessous montre quelques captures d'écran de la représentation visuelle d'objets sonores réalisée dans Processing. 

https://github.com/Xon77/Live4Life/assets/1010040/389c4627-e439-4364-9c99-6f9b1331ebd6

# Mise en place

Le code dans [Processing](https://processing.org/download), qui est disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Live4Life_to_Processing13), fonctionne avec la version 4.3 de Processing et nécessite l'installation dans Processing de la librairie externe oscP5, disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Processing_libraries/oscP5) ou directement [sur internet](https://sojamo.de/libraries/oscp5/).

Afin que les données OSC dans SuperCollider soient transmises dans Processing, 
1. la variable `~visualizeProcessing` doit être égale à 1 dans le fichier [`_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L20). Il est donc nécessaire d'évaluer la ligne après avoir modifié la variable à 1.
2. le fichier (https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L20) doit être évalué.