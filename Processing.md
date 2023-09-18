# 0. Examples of audiovisual object generation

The video below shows some screenshots of the visual representation of sound objects created in Processing.

https://github.com/Xon77/Live4Life/assets/1010040/389c4627-e439-4364-9c99-6f9b1331ebd6

# 1. Setup

The code in [Processing](https://processing.org/download), which is available in this [folder](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Live4Life_to_Processing13), works with Processing version 4.3 and requires the oscP5 external library to be installed in Processing, which is available [in this folder](https://github.com/Xon77/Live4Life/tree/main/L4L_Visuals/Processing/Processing_libraries/oscP5) or directly [from the Internet](https://sojamo.de/libraries/oscp5/).

In order for the sound data in SuperCollider to be transmitted via OSC in Processing :
1. The `~visualizeProcessing` variable must be equal to 1 in the [`_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L20) file. It is therefore necessary to evaluate the line after changing the variable to 1. See [the start of the installation process in the ReadMe](https://github.com/Xon77/Live4Life#installation) for information on how to evaluate a command line in SuperCollider.
2. The [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) file must be evaluated, either by selecting the whole file or simply with [this line in the `_0_Init_Live4Life.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_0_Init_Live4Life.scd#L156) file. If this line has already been evaluated, stop the execution of certain language functions via Stop in the Language menu or the keyboard shortcut Control (on Windows) / Command (on Mac) + . and re-evaluate the [`_3_Init_Pattern_182.scd`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_182.scd) file as indicated above.