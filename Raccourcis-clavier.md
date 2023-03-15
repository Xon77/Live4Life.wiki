# Raccourcis clavier et correspondance actuelles sur clavier Azerty du programme Live 4 Life :

L’ergonomie des raccourcis clavier serait à reconsidérer et à retravailler. Il peut exister des possibilités d'erreur avec les modulateurs (shift) ou la désactivation du Caps Lock ou la proximité des touches. Par exemple, M, qui a un impact important en modifiant une séquence aléatoirement, est susceptible d’être appelé malencontreusement lors du mode de jeu avec les vitesses de lecture.

Les raccourcis clavier supposent que le Caps Lock est activé.

***

## 0. ShortCuts graphiques (modification de la vue des onglets et des modules) :

Les 4 touches en haut à droite (comprenant le Backspace) :
* `<- (Backspace)` : Switch entre l'onglet Seqence & Global
* `shift + <- (Backspace)` : Switch du scroll dans les différents onglets FX
* `alt + <- (Backspace)` : Switch entre la Vue FX2 EQ & Spatialisation ambisonique (valable même si le caps lock est désactivé à la différence des raccourcis ci-dessous)
* `0à` : Switch entre différents modules dans l'onglet Sequence : BUF / ENV / SPA / MUL RAT ... (pourrait agir sur d'autres choses dans d'autres onglets)
* `alt + 0à` : Focalisation sur le module de spatialisation

Si l'onglet est la séquence :
* `_-` : Switch entre les modules OUT L / FX L &  OUT R / FX R
* `°)` : Switch entre les modules RAT / STR / CEN &  RAT 2 / STR 2 / CEN 2
* `alt + °)` : Activation du mode de transparence pour les modules RAT / STR / CEN & Switch vers la vue par défaut RAT / STR / CEN

Si l'onglet est le Global :
* `_-` : Switch entre pistes A / B global
* `°)` : Switch entre les pistes A / B qui jouent ou non

***

## 1. ShortCuts de contrôle des pistes :

* `Enter` : Sélection par alternance des pistes si aucune piste ne joue. Sinon, alternance entre les pistes su premier serveur.
* `shift + Enter` : Sélection de la piste 1 si aucune piste ne joue. Sinon, alternance entre les pistes su deuxième serveur.
* `alt + (1 à 8)` : Sélection des pistes de 1 à 8 et sélection entre A et B si l'on est déjà sur la piste sélectionnée
* `Ctrl + (1 à 6)` : Panic Presets à définir

### 1.a. Volume :
* `V` : Cut du son en 0.1 sec. (temps défini dans Cut 1) (Mini Panic)
* `B` : Cut du son en 4 sec. (temps défini dans Cut 2) -> pour donner des respirations et accélérer le changement de texture sonore
* `N` : Cut du son en 7 sec. (temps défini dans Cut 3)

### 1.b. Lecture Séquence (si contrôleur Akai APC Mini est connecté [?, & .:] agissent sur les FX) :
* `Barre de lecture` : Play / Stop de la piste sélectionnée avec remise à 0 et avec quantisation (à changer en mode continu ?)
* `?,` : Play / Stop de la piste sélectionnée avec remise à 0 sans quantisation (à étendre à toutes les pistes)
* `.;` : Play / Stop de la piste sélectionnée en continu sans quantisation 
(si contrôleur Akai est connecté)
* `?,` : Random sur les lag des FX
* `.;` : Random sur les mix des FX

### 1.c. FX :
* `:/` : Random des paramètres des 5 FX
* `+=` : Random des paramètres de modulation des HP des 5 FX
* `shift + ?,` + protection Perf : Random des 5 FX
* `alt + shift + :/` : Switch Série / Parallèle des FX
* `alt + shift + +=` : Shuffle des FX
* `alt + shift + %ù` : Random du module de la série d'envoi vers les FX
* `F1 / F2 / F3` : Différents temps de Xfade et d’interpolation des paramètres des FX (du plus rapide au plus long)
* `Ctrl + Q` : Trig ALL
* `Ctrl + S` : Switch entre Track et Others
* `Ctrl + D` : FX Server ALL
* `Ctrl + F` : FX Swich entre Server 1 & 2

### 1.e. Changement Séquence :
* `^¨` : Changement vers la séquence -1 dans la liste de la piste de sélection des séquences
* `*$` : Changement vers la séquence +1 dans la liste de la piste de sélection des séquences
* `alt + ^¨` : Changement vers la séquence précédente (précédemment appelée)
* `alt + *$` : Changement vers la séquence suivante
* `control + alt + ^¨` : Changement vers la séquence -1 dans la liste dans la liste de presets
* `control + alt + *$` : Changement vers la séquence +1 dans la liste dans la liste de presets
* `M` : Changement aléatoire de séquence du même type de famille de séquence que la séquence sélectionnée (définie pour chaque projet par ~tracksChooseSmallFamilyFunction)
* `alt + M` : Changement aléatoire de séquence dans la liste de la piste de sélection des séquences (auparavant -> `shift + M` : Changement aléatoire du Preset dans la liste de preset, éventuellement dans un type de preset - mais sur l'autre piste A ou B avec Xfade)
* `control + alt + M` : Changement aléatoire du Preset dans la liste de presets, éventuellement dans un type de preset (à retirer éventuellement en performance pour le concert)

***

## 2. ShortCuts de contrôle dans la séquence :

### 2.a. Changement de Dossiers Sonores (spécifique à la structure définie): 
* `<>` : Changement aléatoire du dossier son vers le même type de dossier son que la séquence en cours
* `W` : Changement aléatoire du dossier son 
* `X` : Changement du dossier son -1
* `C` : Changement du dossier son +1
* `shift + <>` : Si le preset de la séquence contient une ~bufSequence enregistrée, changement aléatoire dans la séquence de dossiers sons Doux.  Sinon, changement aléatoire du dossier son du type AR/AS (~folderStructureAValues à définir, par exemple : refraction/résonance).
* `shift + W` : Si le preset de la séquence contient une ~bufSequence enregistrée, changement aléatoire dans la séquence de dossiers sons Violents. Sinon, changement aléatoire du dossier son du type IP/DR (~folderStructureDValues à définir, par exemple : percussif).
* `shift + X` : Si le preset de la séquence contient une ~bufSequence enregistrée, changement +1 en série dans la séquence de dossiers sons Doux. Sinon, changement aléatoire du dossier son du type PN/IT (~folderStructureIValues à définir, par exemple : piano et instruments traditionnels).
* `shift + C` : Si le preset de la séquence contient une ~bufSequence enregistrée, changement +1 en série dans la séquence de dossiers sons Violents. Sinon, changement aléatoire du dossier son (~folderStructurRAValues à définir, par exemple : pièces et enregistrements).

### 2.b. Changement Modules et retour à l’état initial de la séquence et du FX :
* `P` : Redéclenchement du Preset pour le remettre dans son état initial si modifié
* `alt + P` : Redéclenchement de l’état initial de tous les presets de la piste
* `%ù` : Changement aléatoire de la séquence du module Buffer
* `£`` : Changement aléatoire de la séquence du module Rate
* `Ctrl + G` : Activation ou non du mode Glissando
* `Ctrl + L` : Activation ou non du mode Loop

***

## 3. ShortCuts sur les bus de contrôle des paramètres:

* `@#` -> Switch du temps de temps de Fade des bus de contrôle entre 0 et 30
* `shift + @#` -> Défilement des temps de temps de Fade des bus de contrôle (entre 0, low, 0.01, 1, 2, 5, 10, 20, 30) 
* `alt + @#`  : Changement du mode aléatoire des bus de contrôle sur les vitesses de lecture
* `control + shift` : Changement  du signe (-/+) pour les vitesses de lecture 
* `F4 / F5 / F6` : Changement du temps de glissando des bus de vitesses de lecture (10 / 30 / 0)
* `F7 / F8 / F9` : Choix du paramètre d’action des bus de contrôle (RAT / STR / CEN)

***

## 4. ShortCuts en fonction des modes de jeux choisis (en fonction du bouton en haut à gauche de la fenêtre principale : KeyR / KeyN / KeyS) :

### 4.a. KeyR -> Mode Vitesse de lecture (Paramètre par défaut, mais possibilité d’action sur le pitchshift et autres) :
* `De 1 à 8` : 8 (0.05 / 0.1 / 0.2 / 0.4 / 0.6 / 0.8 / 1 / 1.5)
* `De A à O` : 9 (2 / 3 / 5 / 10 / 20 / 30 / 40 / 50 / 75)
* `De Q à G` : 9 (100 / 200 / 500 / 1000 / 10000)
* `H` : Changement de valeurs de la synthèse de modulation du paramètre
* `J / K / L` : Changement du type de synthèse de modulation du paramètre

### 4.b. KeyN -> Mode Montage :
* `De 1 à 8` : Changement de piste de 1 à 8 (et si l'on rappuie de A vers B)
* `De A à I` : Déclenchement d'un évènement de la piste 1 à 8
* `De Q à K` : Déclenchement de plusieurs évènement de la piste 1 à 8, selon le nb défini dans le slider
* `O` : Changement de la vitesse de lecture à Rat 1 (0.2 par défaut)
* `L` :  Changement de la vitesse de lecture à Rat 2 (5 par défaut)

### 4.c. KeyS -> Mode Spatialisation :
* `De 1 à 8` : Changement de piste de 1 à 8 (et si l'on rappuie de A vers B)
* `De A à O` : Changement du type de trajectoire (14 catégorisés en sous-ensembles, mais 9 représentés) :
* `A` : 2 Fix
* `Z` : 2 Del
* `E` : 2 Mob
* `R` : C 1
* `T` : C M
* `Y` : Traj SD
* `U` : Traj
* `I` : 2 All (Fix / Del / Mob)
* `O` : All
* `De Q à J` : Déclenchement du type d'algorithme pour certains mouvements (trajectoires et selon le signal sonore - pas pour les 2 circulaires et les 3 stéréos) :
(12 catégorisés en sous-ensembles, mais 7 représentés)
* `Q` : T Virtu
* `S` : T VDis
* `D` : T Ambi
* `F` : S Virtu
* `G` : S Vbap
* `H` : S VDis
* `J` : S Ambi
* `K` : Changement de la vitesse de lecture à Rat 1 (0.2 par défaut)
* `L` :  Changement de la vitesse de lecture à Rat 2 (5 par défaut)
