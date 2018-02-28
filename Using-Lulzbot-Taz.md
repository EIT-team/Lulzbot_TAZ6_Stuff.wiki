# Using OctoPrint

## Connect through the web
From a PC connected to the med phys ethernet go to the address `http://octopi.local/`. Login with username `eit` and the usual password. 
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


# Installing OctoPrint

## Pi
The image for octoprint was found [here](http://octoprint.org/). I followed the instructions there, and also the guide by [Thomas Sanladerer](https://youtu.be/MwsxO3ksxm4). I changed the SSH password and set the eit account details (ask a grown up for these)

## Touch screen

Touch screen for the Pi3 was bought [here](https://www.amazon.co.uk/gp/product/B013JECYF2/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1) Elecrow 5 Inch Touch Screen HDMI Monitor HD 800x480 TFT LCD Display. [This guide](https://www.jeffgeerling.com/blog/2016/review-elecrow-hdmi-5-800x480-tft-display-xpt2046-touch-controller) has a good setup description for it. 

The screen was calibrated using [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting)

The touch screen UI plugin was installed using the guide on the wiki [here](https://github.com/BillyBlaze/OctoPrint-TouchUI)


[camera cable](https://www.ebay.co.uk/sch/sis.html?_nkw=AlienSpec+CSI+DSI+Camera+Ribbon+Cable+for+Raspberry+Pi&_id=121051772597&&_trksid=p2057872.m2749.l2658)