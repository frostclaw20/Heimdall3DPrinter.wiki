The printing profiles are profiles that are configured to work properly with Slic3r and Cura. They are both configured to print with PLA, but you can change them as you wish if you need them to print with other speeds or filaments. 

### Cura (Recommended)
The Cura profile is the most updated of the two and it is the one that I currently print with. I like to use Cura better because of its printing quality, as well as support material quality. 

Warming! 
There is a line in "Start/End Gcode > end.gcode", which says "Bed down" and goes something like this "G1 Z230". What this piece of gcode does is that after the print is done, it lowers the bed to the end of the Z axis, which makes it easier for the user to pick up the piece after it has cooled off. You need to change the value after "Z" to match your printer. It could be that you build a bigger printer or smaller printer, and that value does not match your printer. If your printer is slightly smaller it could crash your Z axis. 

### Slic3r
Slic3r is another popular choice for slicing models. The slicer profile might be a little out of date in comparison to the Cura one, which is something that I will be fixing soon. The same warning above applied to this profile too. Go to "Printer Settings > Gcode > End G-Code" and change the "G1 Z230" value to match your Z axis value. 