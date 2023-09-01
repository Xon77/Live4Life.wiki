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

Globalement, deux types d'informations sonores sont générés :

## Les informations de haut niveau :

### sur les évènements sonores (contrôlés par l'interface) venant du langage (comme le numéro de piste ou de séquence, la durée de l'évènement, le type de synthèse utilisée, l'amplitude, le type d'enveloppe de volume - percussive, gaussienne -, la vitesse de lecture ou fréquence, le numéro de dossier son, le type de dossier son, le numéro de fichier, la position dans le fichier son de début de lecture, le type de spatialisation et d'effets, ainsi que certaines variables associées à ces derniers paramètres), sachant que des dizaines, voire des centaines d'évènements peuvent être générés en même temps.

### sur le signal sonore venant du server audio en temps-réel : 
- a : volume perçu,
- b : hauteur (pitch),
- c : certaines informations sur le spectre sonore :
- centroïde spectral (fréquence moyenne pondérée, brillance perceptive d'un signal, masse centrale d'un spectre, zone de fréquences la plus importante du point de vue perceptif),
- complexité d'un signal (spectral flatness : sinus = 0 et bruit blanc = 1),
- un indicateur de la présence de pics dans la distribution de l'énergie spectrale (FFT crest : sinus = 1 et bruit blanc = 0),
- dispersion spectrale (FFTSpread),
- dissonance (SensoryDissonance : consonance = 0 et dissonance = 1),

## Les informations de bas niveau :

***

# Mapping