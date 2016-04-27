Here you will find all the information related to the firmware. The firmware used for this 3D printer is the Marlin firmware, one of the most well known open source 3D printer firmware that is compatible with Arduino boards. 

## Changing the Marlin Firmware 
This is not the best place to find a tutorial on how to configure your Marlin firmware (even though most of the parts in the bill of materials should already be compatible with the firmware), but if you choose to do any changes, they will most likely be in the "configuration.h" file. 

### Boards
If you do not want to use a ramps board(we all love them but they have serious limitations), then you should find the statement that says "#define MOTHERBOARD" and change the "33" for the right number of the board that you would like to use. A list of the supported boards is located in the "boards.h" file. 

### Thermistor Values
Based on the value of the thermistor of the hotend and heated bed, you might have to do some tweaking to the code. If you find that when you connect your printer to your host software(Repetier Host recommended), the values of the temperatures are extremely off(usually should be around 20-30C depending on your room temperature), then that means that your thermistor settings are wrong on the firmware. To change them, go to "Thermal Settings" on the "config.h" file and change the values of after "#define TEMP_SENSOR_0" or " #define TEMP_SENSOR_BED". There is a chart on top of these values that has the number that you should put after the statement based on the thermistor that your hotend or heated bed has. Usually the seller states which type of thermistor they come with. 

### Homing Feedrate
If you feel that your axis are homing too fast or too slow, you can change the statement that says "#define HOMING_FEEDRATE {80*60, 80*60, 5.5*60, 0}", the numbers shown are how fast in mm/min are the axis going to be homing. The values are multiplied by 60 because they are originally in mm/sec. The values are organized as such "{x axis, y axis, z axis, extruder}". For instance, if you would like to slow down the Y axis as it homes to 40mm/s, then it would be: "{80*60, 40*60, 5.5*60, 0}". 

### Increasing the printer's size
If you decided to build a bigger version of the printer, you will have to change the "MAX_POS" of the printer, which are the limit in terms of distance that the axis can move after it homes. To change the Z axis maximum travel distance, change the statement "#define Z_MAX_POS". To change the Y axis maximum travel distance, change the statement "#define Y_MAX_POS". To change the X axis maximum travel distance, change the statement "#define X_MAX_POS". 