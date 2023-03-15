# Spatial loudspeaker setups already implemented

Spatial configurations are defined in variable ~numChannelsConfig within initialisation the file loading the tool ([`_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd)) with the number of outputs and spatial distribution : 
* 2-Performance : Stereo Mix and effects
* 2-MultiChannelSequencer : To get 8 seperated stereo tracks e.g. towards a sequencer
* **4 : Clockwise Quad**
* 5-Clock : Clockwise from Centre = 0
* 5-Centre : Clockwise from Links (except Centre = 3)
* 7 : Clockwise from Centre
* 8-Centre : Clockwise from Centre
* **8-PairClock : Clockwise from Links**
* 8-PairPair : Pairwise Links / Right
* 16-PairClock : Clockwise from Links
* 16-Dome-8-6-2-Pair : Pairwise Links / Right
* **16-Dome-8-6-2-Clock : Clockwise from Links (+ 2 Subs) - Dome Hexa at Université de Montréal**
* 16-Dome-8-6-2-Clock-CC : IDEM (+ 4 Subs)
* 22-8+Dome-8-4-2-Pair : Hall Claude at Champagne Université de Montréal with 8 additional speakers in the Hall
* 16-UsineC-2Octo : 2 circles of 8 speakers + Subs
* 24-UsineC-3Octo : 3 circles of 8 speakers + Subs
* **32-Dome-12-10-8-2 : Clockwise from Links (+ 2 Subs) - Dome B-187 at Université de Montréal**
* **32-Dome-UQAM-11-11-9-1 : Clockwise from Links - Dome Hexagram at UQAM**
* 64-CentreClock : Test - Clockwise from Centre - not tested in real context
* 96-CentreClock : Test - Clockwise from Centre - not tested in real context

**If you want to add or change a spatial configuration, change ~numChannelsConfig within the files [`_1_Init_BuffersSynths_130.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_130.scd) and [`_2_Init_GUI_222.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_2_Init_GUI_222.scd). You need to know the code and have a small training to do it quickly.**

***

# Spatialisation algorithms available depending on spatial configurations

**Some spatialisation algorithms are only available for some spatial configurations. For example :**  
* Spatial algorithms based on [VirtualMics.ar and RoundPan.ar from the quark wslib](https://github.com/supercollider-quarks/wslib/blob/master/wslib-classes/Main%20Features/Spatial/RoundPan.sc) are only available for the lower ring of loudspeakers.
* Zones of loudspeakers is used when there are a large number of (at least 16) loudspeakers and have been implemented for now only for Dome Hexa at Université de Montréal.
* **In stereo, 2D trajectories are not available like in multi-speaker setup and trajectory types are only limited to three (static panning between links and right, one way or round-trip between links and right), as well as the panning algorithms (equal-power, delay-based and spectral).**

**Why spatial algorithms or strategies may need to be changed depending on spatial configurations and are not directly transferrable from one loudspeaker setup to another ?**

As explained in the [section 2 of the previous page on objectives](https://github.com/Xon77/Live4Life/wiki/Objectives#2-mixing-object-based-and-channel-based-paradigms), sequences integrating channel-based or a multichannel effect system are different according to the number of loudspeakers available and cannot be reproduced in the same way on different loudspeaker configurations.

To give another concrete example, circular trajectories with the algorithm [_C Eq Po_] or [_C VBAP_] have relatively the same spatial effect with a quadraphony. However, the difference between both algorithms can be really noticed when using spatial setups with a large number of loudspeakers, such as 32, since the algorithm [_C Eq Po_] will go through all the series of loudspeakers, which has the effect to accelerate the rotation depending on the number of loudspeakers.

***

# Why do I now prefer quadraphony ?

**As I noticed during my studies, particularly after my doctorate and even during my post-doctorate, access to large-scale spatial configurations (greater than octophony) and to spatialised concerts is difficult and relatively rare, especially in the context of spatial improvisation, which requires some prior rehearsal time and sufficient preparation time in concert situation.** During my doctoral studies, the only times I had the opportunity to play with more than 8 speakers were during concerts in universities or during a concert in Akousma Festival at Usine C thanks to a system based on the [Dante](https://www.audinate.com) protocol. During the concerts at the JIM in 2019 or the ICMC conference in 2018, only 8 loudspeakers could be used during the spatialisation of performances, due to technical constraints related to live, while 16 loudspeakers were available.

**Since the initial purpose of the tool was to play real concerts in physical spaces with many loudspeakers, without having to pay the fees myself to play** (travel expenses without even a beer), **the development of new spatial forms is currently suspended in favor of rhythm and synthesis, due to the context and the current technical constraints of spatial performances. In the future, more standard and simple spatial configurations in 2D, such as octophony and quadraphony, will be mainly considered in composition and performance, in order to be able to experience space more easily in several places.** The quadraphonic format will mainly be taken into account, but in a particular form, based on the [spatial experiments of Wendy Carlos](https://www.wendycarlos.com/surround/surround.html), and especially on a [specific quadraphonic format, frontal in the shape of a diamond with two centers (near and far)](https://www.wendycarlos.com/surround/surround2.html), to favor frontal width and depth to the detriment of immersion.