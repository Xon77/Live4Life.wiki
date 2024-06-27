# 0. Examples of audiovisual object generation

The video below shows some screenshots of the visual representation of sound objects created in Processing.

https://github.com/Xon77/Live4Life/assets/1010040/389c4627-e439-4364-9c99-6f9b1331ebd6

# 1. Setup

The code in [Processing](https://processing.org/download), which is available in this [folder](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Live4Life_to_Processing13), works with Processing version 4.3 and requires the oscP5 external library to be installed in Processing, which is available [in this folder](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Processing_libraries/oscP5) or directly [from the Internet](https://sojamo.de/libraries/oscp5/).

In order for the sound data in SuperCollider to be transmitted via OSC in Processing :
1. The `~visualizeProcessing` variable must be equal to 1 in the [`_0B_Init_Config.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0B_Init_Config.scd#L20) file. It is therefore necessary to evaluate the line after changing the variable to 1. See [the start of the installation process in the ReadMe](https://github.com/Xon77/Live4Life#installation) for information on how to evaluate a command line in SuperCollider.
2. The [`_3_Init_Pattern_185.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd) file must be evaluated, either by selecting the whole file or with [this line in the `_2_Init_GUI_225.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_2_Init_GUI_225.scd#L32018) file. If [the line opening the GUI](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0A_Init_Live4Life.scd#L28) has already been evaluated, stop the execution of certain language functions via Stop in the Language menu or the keyboard shortcut Control (on Windows) / Command (on Mac) + . and re-evaluate the [`_3_Init_Pattern_185.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd) file as indicated above.

# 2. Details of sound data generated from SuperCollider and transmitted via OSC to Processing

Broadly speaking, two types of sound information are transmitted to Processing:

## 2.1. High-level information :

1. on each of the sound events (controlled by the GUI) coming from the language, such as : 
- [the track number](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4913) or sequence number, 
- [the duration of the event](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4911), 
- [the number of the type of synthesis used](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4914), 
- [the amplitude](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4915), 
- [the type of volume envelope](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd#L4916) (percussive, Gaussian, etc.), 
- [the playback speed or frequency](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4917-L4918), 
- [the sound folder number](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4920), [the sound folder type](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4919), [the sound file number](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4921-L4922), 
- [the playback start position in the sound file](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4923), 
- [the type of spatialisation,](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4928),
- [the send to speaker numbers or other spatial parameters depending on the type of spatialization](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4930-L4931),
- [the send to effects tracks](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4932-L4933), 
- as well as [certain parameter variables associated with the type of synthesis](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_185.scd#L4924-L4927).