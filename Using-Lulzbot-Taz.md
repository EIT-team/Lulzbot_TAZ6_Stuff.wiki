# Using OctoPrint

## Connect through the web
From a PC connected to the med phys ethernet go to the address `http://octopi.local/` or use the IP address `128.40.45.64` . Login with username `eit` and the usual password, given in `eit-nas/technical/lulzbot`
![Octoprint homepage](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Octoprint_homepage.png)

To send print jobs you can hit *Save to file* in the bottom right, and save the `.gcode` file.
![save to file](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Cura_save_to_file.png)

In Octoprint you can then select _Upload_ on the left hand side to select the .gcode file you just made
![Upload](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Octoprint_upload.png).

Select the file from the list, and verify it is showing the correct filename under "File" in the left hand side. You can also check the gcode in the gcode viewer
![gcode viewer](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Octoprint_gcode_viewer.png)

You are now ready to hit that **PRINT** button!

## Connect via cura

#### Get the API key from Octoprint
On the OctoPrint Settings menu, select **API** under the *features* menu, and copy the API key - you can hit the copy button on the right to add it to clipboard. 

![Octoprint API](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Octoprint_API.png)

#### Add key to Octoprint
On the main Cura screen, select Settings > Printer > Manage printers.

![Manage printers selection](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Cura_manage_printers.png)

Select the _LulzBot TAZ6_ from the list and hit `Connect OctoPrint`, then select the `octopi._octoprint._tcp.local`. Then paste the **API** key you got in the previous step, and check `Show webcam image` if you want to check the print within cura. Then hit *Connect*


![Cura octoprint settings](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Cura_octoprintsettings.png)

You can now send print jobs to the printer using the `Print with Octoprint` button in the bottom right.

![print with octoprint](https://github.com/EIT-team/Lulzbot_TAZ6_Stuff/blob/master/guide_images/Cura_print_ready.png)


### Guides on Cura
there are some useful guides [here](https://www.youtube.com/watch?v=iA5cAZhmyHg) [here](https://www.youtube.com/watch?v=fGwBMFuMbos) and [here](https://www.youtube.com/watch?v=oTAHA9zaxWk)
