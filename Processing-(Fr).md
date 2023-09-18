# 0. Exemples de génération d'objets audiovisuels

La vidéo ci-dessous montre quelques captures d'écran de la représentation visuelle d'objets sonores réalisée dans Processing. 

https://github.com/Xon77/Live4Life/assets/1010040/389c4627-e439-4364-9c99-6f9b1331ebd6

***

# 1. Mise en place

Le code dans [Processing](https://processing.org/download), qui est disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Live4Life_to_Processing13), fonctionne avec la version 4.3 de Processing et nécessite l'installation dans Processing de la librairie externe oscP5, disponible [dans ce dossier](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Processing_libraries/oscP5) ou directement [sur internet](https://sojamo.de/libraries/oscp5/).

Afin que les données sonores dans SuperCollider soient transmises via OSC dans Processing : 
1. La variable `~visualizeProcessing` doit être égale à 1 dans le fichier [`_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L20). Il est donc nécessaire d'évaluer la ligne après avoir modifié la variable à 1. Voir [le début du processus d'installation dans le ReadMe](https://github.com/Xon77/Live4Life#installation) pour savoir comment évaluer une ligne de commande dans SuperCollider. 
2. Le fichier [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) doit être évalué, soit en sélectionnant tout le fichier ou bien simplement avec [cette ligne dans le fichier `_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L156). Si cette ligne a déjà été évaluée, arrêtez l'exécution de certaines fonctions du langage via `Stop` dans the menu `Language` ou le raccourci clavier Control (on Windows) / Command (on Mac) + `.` et ré-évaluez le fichier [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) comme indiqué précédemment.

***

# 2. Détails des données sonores générées à partir de SuperCollider et transmises via OSC à Processing

Globalement, deux types d'informations sonores sont transmises à Processing :

## 2.1. Les informations de haut niveau :

1. sur chacun des événements sonores (contrôlés par l'interface graphique) venant du langage, comme : 
- [le numéro de piste](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4817) ou éventuellement de séquence, 
- [la durée de l'évènement](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4815), 
- [le numéro de type de synthèse utilisée](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4817), 
- [l'amplitude](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4819), 
- [le type d'enveloppe de volume](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4820) (percussive, gaussienne, etc.), 
- [la vitesse de lecture ou fréquence](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4821-L4822), 
- [le numéro de dossier sonore](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4824), [le type de dossier sonore](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4823), [le numéro de fichier sonore](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4825-L4826), 
- [la position de début de lecture dans le fichier sonore](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4827), 
- [le type de spatialisation](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4832),
- [l'envoi vers des numéros de haut-parleurs ou d'autres paramètres spatiaux en fonction du type de spatialisation](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4834-L4835),
- [l'envoi vers des pistes d'effets](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4836-L4837), 
- ainsi que [certaines variables paramètres associés au type de synthèse](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4828-L4831).

Cette liste de paramètres pour chaque événement sonore déclenché n'est pas exhaustive et pourrait inclure plusieurs autres types de paramètres. Des dizaines, voire des centaines d'événements, peuvent être générés en même temps dans une même piste. Les données des paramètres des événements sont accumulées [dans des listes dans Processing](https://github.com/Xon77/Live4Life/blob/main/L4L_Visuals/Processing/Live4Life_to_Processing13/OSC.pde#L5-L65) et [retirées en fonction de leurs durées](https://github.com/Xon77/Live4Life/blob/main/L4L_Visuals/Processing/Live4Life_to_Processing13/Live4Life_to_Processing13.pde#L374-L399).

2. sur le signal sonore venant du server audio en temps-réel : 
- a : le volume perçu,
- b : la hauteur (pitch),
- c : certaines informations sur le spectre sonore, comme :
  - le centroïde spectral (fréquence moyenne pondérée, brillance perceptive d'un signal, masse centrale d'un spectre, zone de fréquences la plus importante du point de vue perceptif),
  - la complexité d'un signal (spectral flatness : sinus = 0 et bruit blanc = 1),
  - un indicateur de la présence de pics dans la distribution de l'énergie spectrale (FFT crest : sinus = 1 et bruit blanc = 0),
  - la dispersion spectrale (FFTSpread),
  - la dissonance (SensoryDissonance : consonance = 0 et dissonance = 1),

## 2.2. Les informations de bas niveau :

1. La représentation spectrale du signal sonore venant du server audio : les données FFT du spectre sonore, 

2. On pourrait aussi éventuellement la représentation temporelle de l'onde : valeur du sample audio représentant des milliers d'informations par seconde.

Il aurait été intéressant d'utiliser les informations de bas-niveau pour détailler chaque information de haut niveau et plus particulièrement pouvoir regrouper ensemble les informations sur l'évènement et le signal sonore. Mais les ressources de calcul seraient trop importantes, car ils faudrait considérer d'envoyer les données FFT des signaux sonores de centaines d'événements sonores simultanément au lieu de chacun des deux serveurs audio actuellement. On aura donc une information segmentée précise des évènements et en arrière fond une quantité considérable d'informations globales sur le signal sonore de chacun des serveurs, mais malheureusement "déconnectée" des événements sonores.

***

# 3. Mapping actuel

Actuellement, je génère : 

1. à partir des informations de haut niveau des des évènements sonores : des formes simples, qui apparaissent au premier plan et s'éloignent pour finalement disparaître dans le lointain à la fin de l'événement. Ces formes distinguent actuellement seulement les sons percussifs avec des cubes, des autres avec des sphères. Le mapping choisi est celui du [tableau 4 de la page `Extension audiovisuelle`](https://github.com/Xon77/Live4Life/wiki/Extension-audiovisuelle#32-proposition-de-mapping-audiovisuel) et ne représente qu'une partie très limitée des données spatiales, en l'occurence le panning stéréo fixe des événements sonores.

2. à partir des informations de bas niveau des données FFT du signal sonore : des lignes verticales en arrière fond représentant linéairement l'amplitude de chaque bande spectrale avec l'alpha (plus ou moins visible). L'intensité sonore agit sur la hauteur globale des bandes verticales.

En effectuant [différents types de transformations](https://github.com/Xon77/Live4Life/blob/main/L4L_Visuals/Processing/Live4Life_to_Processing13/Live4Life_to_Processing13.pde#L443-L475) (rotations et étirements sur différents angles) à [différents endroits de la boucle de rafraîchissement visuelle dans Processing](https://github.com/Xon77/Live4Life/blob/main/L4L_Visuals/Processing/Live4Life_to_Processing13/Live4Life_to_Processing13.pde#L536-L548), ou bien en les cumulant, il est possible de générer, comme le démontre les figures capturées dans la vidéo en haut de cette page, une très grande quantité de formes et figures.

***

# 4. Mapping à développer (TO DO)

1. Elaboration d'un visuel s'écartant d'un mapping littéral, où le visuel aurait son propre langage.

2. Amélioration de l'objet visuel via : 

3. Représentation précise de la position dans l'espace des objets sonores, aussi bien en stéréo que dans l'espace 3D.
