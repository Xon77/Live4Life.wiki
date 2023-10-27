# Modifying a synthDef

# Adding a synthDef

If you want to add a Synth definition, you have several steps to change in different files : 
1. In the file [Init_BuffersSynths](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_132.scd#L3871-L3883), you have in the array of the `_variable_ ~allSynthsGUI` the name of your synthDef. I recommend to add it before the glissandi versions at the end of the [line 3879]((https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_132.scd#L3879).