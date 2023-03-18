**Sequences of parameters allow to create sequences of spatialised sound events or choruses (copies or echoes of the same event with micro-delays or spectral/spatial variations) that can meet a multichannel effect system with different effect parameters on each loudspeaker.**

<h1>1. Composing sequences of parameters with the Sequence View</h1> 

## A. Module correspondence

**The Sequence tab constitutes the main view of the tool for composing patterns or series of values from** 17 modules or parameters. In fact, there are **23 modules**, if we consider those in brackets of detailed correspondance table below, which are visible by transparency and can be interchanged with the module behind, such as modules n°9, 10, 11 or 16 and 17.

**Parameter sequences are like parameter envelopes or automation curves in a track or channel and for a specific number of events.**
The correspondence of the modules for each parameter is summarized and detailed in tables below.

**The Sequence View determines patterns or algorithms for each parameter of the 4 main sections:**
* **Time** (4 modules)
* **Spectrum** (11 modules)
* **Space** (5 modules)
* **FX sends** (2 modules)

**The modules can control either the same parameter for any sound event, such as rhythm, amplitude or duration, or different parameters depending on the type of synthesis** (module n°4) **or on the spatial trajectory and the rendering algorithm** (modules n°12 and n°13). For example, modules n°16 can determine either the speaker channel if spatial module n°12 is selected to pan between two speakers, or the rotation speed if the motion chosen in module n°12 is circular.

**The parameters controlled by the modules can be simple numbers** (for example the playback speeds of module n°9 or the amplitude of module n°3), **or more complex data** (for example the type of amplitude envelope of the module n°6 or the trajectory and spatial algorithms of modules n°12 and 13).

<img width="540" alt="SpaModules" src="https://user-images.githubusercontent.com/1010040/214437305-17e8d2e9-5303-4f62-add6-393ba855f389.jpg"> <img width="340" alt="SpaModules" src="https://user-images.githubusercontent.com/1010040/214525513-a746171d-f912-4b77-999f-aaa83bd83d56.jpg">

**Sequence view representing several parameter modules** (summarised and detailed below) **generating series of values for the arguments of the sound synthesis. In this case, each module plays back 24 parameter values, possibly with different loops or algorithms.**

![SeqB](https://user-images.githubusercontent.com/1010040/214437305-17e8d2e9-5303-4f62-add6-393ba855f389.jpg)

![table](https://user-images.githubusercontent.com/1010040/214525513-a746171d-f912-4b77-999f-aaa83bd83d56.jpg)

![ParO3](https://user-images.githubusercontent.com/1010040/214437395-1a049ef5-5872-4147-9912-1ad324c3d064.jpg)

## B. Module details

Similar to the control units of the patches from [ag.granular.suite](https://cycling74.com/tools/ag-granular-suite), **each module allows writing a pattern for a parameter, drawing inside a multislider or selecting, scaling and multiplying a range of values, via different cursors or rangesliders.** Although the modules are partly inspired by the control units of ag.granular.suite, the concept is extended to all types of parameters, such as trigger times or onsets between events or types of spatialisation. This suite is available online on [Github](https://github.com/adrian-gierakowski/ag.granular.suite) in the form of Max / MSP patches, but is unfortunately no longer maintained due to its dependence on libraries such as FTM or Jamoma (latest supported version: Max 6.1)

**As Hagan (2008) points out, controlling sound spatialisation also requires setting up sound organisation methods, which will control micro-events algorithmically, in order to be able to focus on the macro-structure.** Thus, each sequence has parameter modules (not only for space, but for all other parameters) with different stochastic algorithms, more or less random (as can be seen in 8 of figure 2.4). This frees the composer from the constraint of having to modify a multitude of parameters simultaneously. **Each module controlling a specific parameter for each sound in the sequence can therefore not only loop a selection of data forwards, backwards or back and forth, but can also be controlled via several algorithms or pattern generators :**

1. a random selection among the values of the sequence with or without successive repetition,
2. a shuffle of the order of the values of the sequence,
3. a random walk in the sequence of values,
4. a random, exponential, Gaussian, Brownian or geometric Brownian generator between the two values of the range slider ,
5. specific algorithms with a feedback mechanism (i.e. whose previous state is the basis for calculating the next state), in particular the Lehmer congruent generator (LLCF: Lehmer's Linear Congruence Formula) (Battey, 2004), which can be expressed by the following formula: xt +1 = (xt a + b) modulo m,
6. the use of the values of another parameter, to perceptually associate two parameters together.

**One of the techniques to add a slight generative variations to a looped sequence consists in adding a random sequence generator or with feedback** (thanks to the contextual menu at the bottom right of each module) **on a very small range of one or several parameters such as playback speeds, the position of the beginning of playback of a sample, or spatial dimensions.** Although it is more difficult to edit a sequence with a lot of events in detail than in a traditional sequencer, due to the amount of data and the interweaving between the different parameter modules, it is easy to quickly generate and control the global shape of various streams of many spatialized sounds, by globally multiplying (thanks to a slider to the right of each module) all the values of a parameter for all future sounds in the sequence.

***

<h1>2. Spatialised sound events meet a multi-channel effect environment with FX Views</h1> 

**Spatialised sounds are then sent either to hardware outputs or to a layer of 5 multi-channel effects (distortions, filters, delays, pitch shifts, frequency shifts, reverberations, in series or in parallel) that have different kinds of (local) parameters according to the loudspeaker.** 

This approach, by adding different effects to each loudspeaker or changing the parameter of a multi-channel effect for each loudspeaker channel directly reminds of the acousmonium with loudspeakers of different colors, sizes and frequency responses. Currently, for some effect parameters, a slider in blue distributes progressively the values for each channel, linearly across a range, to articulate FX spatial texture. The library from Erik Nystrom will be implemented in the tool in order to get different FX parameter distributions across all the channels or loudspeakers.

![FX1](https://user-images.githubusercontent.com/1010040/214522588-d7970df4-f3b5-440d-8272-fd7b57ffd6f8.jpg)

![FX2](https://user-images.githubusercontent.com/1010040/214522603-6d6c3e04-ba0e-4ca1-a4e9-9da49702e242.jpg)

***

<h1>3. Ambisonic FX</h1> 

**The space defined for each sound event** among different spatial control approaches or placements in a sound scene **can be eg. encoded ambisonically, reshaped and distorted by filtering or focussing on a region of the soundfield or by pushing or pressing the spatial imaging of sounds through the Ambisonic Toolkit** (http://www.ambisonictoolkit.net).

However, since Higher Order Ambisonics is not currently implemented, First Order Ambisonics can be used to blur the spatialization and act in contrast with very localized sound events, sent directly to the lousdspeakers or spatialized with Vector Base Amplitude Panning. The clarity of localisation can be sometimes regarded as a weakness, since "partially hidden things can be much more exciting than the whole thing uncovered" and may prevent from sparking the imagination of the listener.

![FXA](https://user-images.githubusercontent.com/1010040/214522622-6c05708d-8ff0-4f01-8c3c-9aa11a23dd94.jpg)
