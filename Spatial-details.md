<img width="600" align="center" alt="Spatialization algorithms and arguments" src="https://user-images.githubusercontent.com/1010040/223339638-1fa32492-042e-4196-b346-52fde61493f2.png"> ...

# 1. The spatialisation algorithms and arguments applied to each sound event in SPA module n°13

Except zones of loudspeakers, which are selected in the spatial trajectory module (SPA module n°12), **different spatialisation algorithms are available for each of the 4 main types of trajectories, at the top left of the module above :** 

**1. Position** (0 and 1) or **trajectory** (from 2 to 5 in SPA module n°12) **between 2 loudspeakers** :
  * **[_2 Eq Po_]** -> Equal-power panning. If the synthesis is put in mono, thanks to the blue button [_BufM_] in [Synthesis Module n°5](https://github.com/Xon77/Live4Life/wiki/GUI-:-Parameter-modules), the algorithm is based on [Pan2.ar](http://doc.sccode.org/Classes/Pan2.html) (If the sound file is stereo, only the first left channel is used). If the synthesis is put in stereo, thanks to the red button [_BufS_], the algorithm is based on [Balance2.ar](https://doc.sccode.org/Classes/Balance2.html). On the right and below the blue / red button [BufM / BufS], the button and purple slider allow to randomise and select the range of the playback speed (RAT Module n°9) on the second channel, which will be different at each new iteration, to decorrelate the playback speeds on both channels. Moreover, some special synthesis types (i.e. 2-BufMVar, 3-BufMVar2, 5-BufMPitchVar, 6-BufMPitchVar2) in Module n°5 allow also to modulate and oscillate the panning between the two channels of the synthesis thanks to the 2 sliders P [_panrate_] and PA [_pamp_] at the right of the PAN module n°14, which can create distortion at high levels.
  * **[_2 Virtu_]** -> Panning based on delay and amplitude (arguments : pointScale [_VM Px_] = 1, dbRollOff = (-6), speakerRadius [_sp Rad_] = 0.3). **All algorithms with _Virtu_ are based on** [VirtualMics.ar and RoundPan.ar from the quark wslib](https://github.com/supercollider-quarks/wslib/blob/master/wslib-classes/Main%20Features/Spatial/RoundPan.sc).
  * **[_2 Spect_]** -> Spectral panning (arguments : panSpectralCurve [_Sp2 C_] = 7). The algorithm is based on [PV_BrickWall](https://depts.washington.edu/dxscdoc/Help/Classes/PV_BrickWall.html).

**2. Circular trajectories** (from 6 to 15 in SPA module n°12) :
  * **[_C Eq Po_]** -> Equal-power panning (arguments : circWidth [_Cir W_] = 2). The algorithm is based on [PanAz.ar](https://depts.washington.edu/dxscdoc/Help/Classes/PanAz.html).
  * **[_C Vbap_]** -> VBAP Panning (arguments : spread [_VB W_] = 0.2). The algorithm is based on [VBAP.ar](https://depts.washington.edu/dxscdoc/Help/Classes/VBAP.html).

(For circular trajectories (14 and 15 in SPA module n°12) whose speed is determined by spectral centroid, the red range slider in the middle at the right of [_C SP_] determines the minimum and maximum speed, and the algorithm is based on [PanAz.ar](https://depts.washington.edu/dxscdoc/Help/Classes/PanAz.html).)

**When the synthesis is put in stereo for circular and 2D movements** (thanks to the blue / red button [_BufM / BufS_] in [Synthesis Module n°5](https://github.com/Xon77/Live4Life/wiki/GUI-:-Parameter-modules)), **trajectories are mirrored for the second channel, correlating movements, and with the possibility to decorrelate the playback speeds, as previously mentioned, for creating a larger image** (except for [_S Virtu_] and [_T Virtu_], which are too demanding in terms of CPU). In some cases with the algorithms [_S Vbap_] and [_S Vdis_], the argument x2Off [_VB O2_] allows to adjust the offset of the mirror.
 
**3. Trajectories depending on spectral centroid and intensity** (from 16 to 17 in SPA module n°12) (common arguments : spaLagTime [_SD Lag_] = 1, freqMin [_SD Freq Min_] = 20, freqMax [_SD Freq Max_] = 6000, freqCurve [_SD F Cur_] = 0, dbMin [_SD dB Min_] = 0, dbMax [_SD dB Max_] = 50) :
  * **[_S Virtu_]** -> 2D Panning based on delay and amplitude (arguments : pointScale [_VM Px_] = 1, dbRollOff = (-6), speakerRadius [_sp Rad_] = 0.3, orientation [_orient_] = 0.5). **Brightness (the spectral centroid) determines the position in horizontal axis and intensity the position in the vertical axis. In normal mapping, low / high frequencies are respectively on the left / right and loud / low intensity is respectively in front / behind. These mappings may be reversed.**
  * **[_S Vbap_]** -> VBAP Panning (angle = spectral centroid / elevation = intensity) (arguments : spread [_VB W_] = 0.2, x2Off [_VB O2_] = 180). **Brightness (the spectral centroid) determines the angle and the intensity the elevation.**
  * **[_S Vdis_]** -> VBAP Panning with distance perception (arguments : pointScale [_VB Px_] = 1, spread [_VB W_] = 1, x2Off [_VB O2_] = 180, dbRollOff = -6, maxAmpRadius = 2, latencyComp = 0, delayUElev [according to Module DEL for elevation] = 0). Brightness determines the position in horizontal axis and intensity the position in the vertical axis (same below for [_S Ambi_]).
  * **[_S Ambi_]** -> First Order Ambisonic Panning (arguments : pointScale [_Amb Px_] = 0.5, delayUElev [according to Module DEL for elevation] = 0). The FOA algorithm is based on [BFEncode2.ar](https://doc.sccode.org/Classes/BFEncode2.html) and [BFDecode1.ar](https://doc.sccode.org/Classes/BFDecode1.html).

**4. Trajectories selected within a library edited in advance with the 2D trajectory library editor** based on the [WFSCollider editor](https://github.com/GameOfLife/WFSCollider-Class-Library) (from 18 to X in SPA module n°12). **Trajectories can adapt automatically to the sound duration** [_Adap_], **take into account the edited trajectory time** [_Traj_], **or a specific trajectory playback speed** [_Slid_], by defining [_TrajRate_]. Changes in playback rate or scale of the trajectory can be changed in realtime (common arguments : pointScale [_VM Px_, _VB Px_ or _Amb Px_, depending on algorithm] = 1, trajBuf [according to trajectory defined in SPA module n°12], trajBufRatio = 1 [_Adap_, _Traj_, _Slid_], trajBufLoop = 0) : 
  * **[_T Virtu_]** -> 2D Panning based on delay and amplitude (arguments : dbRollOff = (-6), speakerRadius [_sp Rad_] = 0.3, orientation [_orient_] = 0.5)
  * **[_T Vdis_]** -> VBAP Panning with distance perception (arguments : maxAmpRadius = 2, latencyComp = 0, delayUElev [according to Module DEL for elevation] = 0, spread [_VB W_] = 1). :warning: **However, this algorithm, as well as [_S Vdis_] above, seem to have an issue in the sense that the path through the centre is not well rendered and there is a kind of quick jump in channel volume between one side and the other side of the centre.**
  * **[_T Ambi_]** -> First Order Ambisonic Panning (arguments : trajBuf [according to trajectory defined in SPA module n°12], trajBufRatio = 1 [_Adap_, _Traj_, _Slid_], trajBufLoop = 0, delayUElev [according to Module DEL for elevation] = 0)

***

# 2. Selection of main trajectory types in SPA module n°12

<img width="300" alt="Capture d’écran, le 2023-03-07 à 02 45 23" src="https://user-images.githubusercontent.com/1010040/223357212-b2de2f6c-e35b-471a-b40f-c6e1ba64ca65.png">

**At the bottom left of the module above, there is a quick selection of main trajectory types and randomisation within models of trajectories within each type or groups, to quickly experiment different spatial possibilities :** 

**1. Pointillistic placement with 2 loudspeakers** (Modules OUT L & OUT R select respectively the output channel or loudspeaker for links and right.) :
* **[_2 Fix_]** (0 in SPA module n°12) -> Panning between 2 loudspeakers. Module PAN determines the pan position.
* **[_2 Del_]** (1 in SPA module n°12) -> Delay between 2 loudspeakers. Module DEL determines the delay time of right channel, to get micro-temporal decorrelation.

**2. Trajectories with 2 loudspeakers** (In case of linear trajectories, modules OUT L & OUT R select respectively the loudspeaker where the sound event begins and ends. In case of round trip paths, module OUT L selects the loudspeaker where the sound event begins and ends & module OUT R the transitional point in the middle of the sound event. Modules OUT L & OUT R may be reversed.) :

* **[_2 Mob_]** (from 2 to 5 in SPA module n°12) -> Linear trajectories (2 and 3) or round trip path (4 and 5) between 2 loudspeakers.

**3. Circular trajectories** (Module OUT L selects the loudspeaker where the sound event begins in all circular trajectories. For circular trajectories with one rotation with VBAP algorithm [_C VBAP_], OUT R determines the loudspeaker where the sound event ends, otherwise with equal-power panning [_C Eq Po_], a complete rotation is done with the series of all the speakers. In case of regular multiple rotations (or rotations whose speed is determined by spectral centroid), module PAN determines (maximum) rotation speed between [_\panCircMReg_] defined by default at 0.01 (which can be changed in the pattern file) and [_~circSpeedRangeMax_] defined by default at 66 hz (which can be changed in the GUI file). In case of accelerating or deccelerating multiple rotations, module OUT R determines the minimum rotation speed between 0.001 and [_~circSpeedRangeMin_] defined by default at 2 hz (which can be changed in the GUI file) and module PAN the maximal rotation speed between the previous minimum rotation speed and [_~circSpeedRangeMax_] defined by default at 66 hz (which can be changed in the GUI file). In case of circular trajectories ([_C 1_], [_C M Reg_], [_C M Var_]) with VBAP algorithm [_C VBAP_], module DEL determines the fixed elevation. In order to be able to easily obtain a variable elevation (without the addition of another envelope module), a trick implemented is that 0 and 1 in module DEL trigger upward or downward trajectories respectively, while values between 0 and 1 are fixed elevations at different levels.) :
* **[_C 1_]** (from 6 to 7 in SPA module n°12) -> Circular trajectories with one rotation.
* **[_C M Reg_]** (from 8 to 9 in SPA module n°12) -> Circular trajectories with multiple regular rotations.
* **[_C M Var_]** (from 10 to 13 in SPA module n°12) -> Circular trajectories with multiple regularly accelerating or deccelerating rotations.
* **[_C SD_]** (from 14 to 15 in SPA module n°12) -> Circular trajectories whose speed is determined by spectral centroid.

**4. Trajectories** (Depending on the spatial algorithm, trajectories can be on the lower ring (VirtualMics), on the surface of a dome (VBAP), or in 3D with a simulation of the distance (VDis). In latest case, Module DEL determines the fixed elevation. In order to be able to easily obtain a variable elevation (without the addition of another envelope module), a trick implemented is that 0 and 1 in module DEL trigger upward or downward trajectories respectively, while values between 0 and 1 are fixed elevations at different levels.) :
* **[_T SD_]** (from 16 to 17 in SPA module n°12) -> Trajectories depending on spectral centroid and intensity.
* **[_Traj_]** (from 18 to X in SPA module n°12) -> Trajectories drawn in advance in the library.

**5. Groups gathering different spatial movements :**
* **[_C M_]** (from 8 to 13 in SPA module n°12) -> gathers [_C M Reg_] and [_C M Var_].
* **[_2 ALL_]** (from 0 to 5 in SPA module n°12) -> gathers all 2 : [_2 Fix_], [_2 Del_], [_2 Mob_].
* **[_C ALL_]** (from 6 to 15 in SPA module n°12) -> gathers all C : [_C 1_], [_C M Reg_], [_C M Var_], [_C M_].
* **[_2 C_]** (from 0 to 15 in SPA module n°12)-> gathers all 2 and C : [_2 ALL_] and [_C ALL_].

***

# 3. Spatialisation algorithms available depending on spatial configurations

**1. Some spatialisation algorithms are only available for some spatial configurations. For example :**  
* Spatial algorithms based on [VirtualMics.ar and RoundPan.ar from the quark wslib](https://github.com/supercollider-quarks/wslib/blob/master/wslib-classes/Main%20Features/Spatial/RoundPan.sc) are only available for the lower ring of loudspeakers.
* Zones of loudspeakers is used when there are a large number of (at least 16) loudspeakers and have been implemented for now only for Dome Hexa at Université de Montréal.
* **In stereo, 2D trajectories are not available like in multi-speaker setup and trajectory types are only limited to three (static panning between links and right, one way or round-trip between links and right), as well as the panning algorithms (equal-power, delay-based and spectral).**

**2. Why spatial algorithms or strategies may need to be changed depending on spatial configurations and are not directly transferrable from one loudspeaker setup to another ?**

As explained in the [section 2 of the page on objectives](https://github.com/Xon77/Live4Life/wiki/Objectives#2-mixing-object-based-and-channel-based-paradigms), sequences integrating a channel-based approach or a multichannel effect system are different according to the number of loudspeakers available and cannot be reproduced in the same way on different loudspeaker configurations.

Also, by comparing a 4-loudspeaker setup with a 32-loudspeaker setup, I remark that I have the tendency to extend the duration of the sounds with the latter spatial setup, particularly when using a channel-based approach with a sound sent to a specific loudspeaker, since the spatial diffusion of loudspeakers is bigger and all the sounds are not stacked and squeezed in the same loudspeaker.

To give another concrete example, circular trajectories with the algorithm [_C Eq Po_] or [_C VBAP_] have relatively the same spatial effect with a quadraphony. However, the difference between both algorithms can be really noticed when using spatial setups with a large number of loudspeakers, such as 32, since the algorithm [_C Eq Po_] will go through all the series of loudspeakers, which has the effect to accelerate the rotation depending on the number of loudspeakers. The algorithm [_C VBAP_] may be preferred in some cases, if you change a lot of spatial configurations, since it produces more similar effects no matter the spatial setup.