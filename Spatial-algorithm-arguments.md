# The spatialization algorithms and arguments applied to each sound event

<img width="600" align="center" alt="Spatialization algorithms and arguments" src="https://user-images.githubusercontent.com/1010040/223339638-1fa32492-042e-4196-b346-52fde61493f2.png"> ...

Except zones, which are selected on the spatial trajectory module, **different spatialisation algorithms are available for each of the 4 main types of trajectories :** 

1. **Position** (0 and 1) or **trajectory** (from 2 to 5) **between 2 loudspeakers** :
  * [_2 Eq Po_] -> Equal-power panning
  * [_2 Virtu_] -> Panning based on delay and intensity (arguments : pointScale= 1, dbRollOff= (-6), speakerRadius= 0.3)
  * [_2 Spect_] -> Spectral panning (arguments : panSpectralCurve= 8)

2. **Circular trajectories** (from 6 to 15) :
  * [_C Eq Po_] -> Equal-power panning (arguments : circWidth= 2)
  * [_C Vbap_] -> VBAP Panning (arguments : spread= 0.1)
 
3. **Trajectories depending on spectral centroid and intensity** :
  * [_S Virtu_] -> panner 2D basé à la fois sur le délai et l’intensité
(arguments : pointScale= 1, dbRollOff= (-6), speakerRadius= 0.3, orientation= 0.5)
  * [_S Vbap_] -> panner 3D VBAP sur la surface (angle = centroïde spectral / élévation = intensité) (arguments : spread= 1, x2Off= 180)
  * [_S Vdis_] -> panner 3D VBAP avec perception de distance (x = centroïde spectral / y = intensité)
(arguments : pointScale= 1, spread= 1, x2Off= 180, dbRollOff= -6, maxAmpRadius= 2, latencyComp= 0, de- layUElev= 0)
  * [_S Ambi_] -> panner 3D ambisonique de 1er ordre (arguments : pointScale= 0.5, delayUElev= 0)

4. **Trajectories drawn with the 2D trajectory library editor** built from the WFSCollider editor (https://github.com/GameOfLife/WFSCollider-Class-Library) : 
