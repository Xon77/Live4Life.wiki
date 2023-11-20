# Modifying a synthDef

# Adding a synthDef

If you want to add a Synth definition, you have several steps to change in different files : 
1. In the file [Init_BuffersSynths](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_132.scd#L3876-L3936), you have to add in the array of the _variable_ `~allSynthsGUI` the name of your synthDef and a number for your synthDef. I recommend to add it before the glissandi versions at the end of the [line 3879](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_132.scd#L3879).

2. In the same file, you have to add your new synth definition, where you want within [the code in parentheses from line 3955 to line 7010](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_1_Init_BuffersSynths_132.scd#L3955-7010), by copying another synth definition and changing it following the structure of other synth definition examples.

3. In the file [Init_Pattern](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_183.scd), you have to change the content of some keys, in this case [`\prepsyn2`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_183.scd#L3628-L3666) and [`\prepsynExt`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_183.scd#L3692-L3711), by adding +1 to the number of glissandi synthDefs if you have only added one synthDef. In the key `\prepsyn2`, put the number of your synthDef within the array `~allSynthsGUI` in the appropriate letter depending the argument controls you have in your synthDef. If you want to use all the modules of the GUI, like RAT 2 or STR 2, put the number of your synthDef in \b.

4. In the same file [Init_Pattern](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_183.scd), you have to define how your synth Definition will handle duration of an event or instance by modifying the key [`\durenv`](https://github.com/Xon77/Live4Life/blob/main/L4L_Project/_3_Init_Pattern_183.scd#L4350-L4444).