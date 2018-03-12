# Installing OctoPrint

## Pi
The image for octoprint was found [here](http://octoprint.org/). I followed the instructions there, and also the guide by [Thomas Sanladerer](https://youtu.be/MwsxO3ksxm4). It was a hassle to get it to work on wifi because of Eduroam so I used Ethernet instead. 

I changed the SSH password and set the eit account details. The login details are given in `eit-nas/technical/lulzbot/octoprint_settings.txt`

## Touch screen

Touch screen for the Pi3 was bought [here](https://www.amazon.co.uk/gp/product/B013JECYF2/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1) Elecrow 5 Inch Touch Screen HDMI Monitor HD 800x480 TFT LCD Display. [This guide](https://www.jeffgeerling.com/blog/2016/review-elecrow-hdmi-5-800x480-tft-display-xpt2046-touch-controller) has a good setup description for it. 

The screen was calibrated using [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting)

The touch screen UI plugin was installed using the guide on the wiki [here](https://github.com/BillyBlaze/OctoPrint-TouchUI)

## Camera

I only found this after, but [this video](https://www.youtube.com/watch?v=TH7gZm52X-s) would have been very useful for setting this up!

The Pi camera cable wasnt long enough so I bought another one [camera cable](https://www.ebay.co.uk/sch/sis.html?_nkw=AlienSpec+CSI+DSI+Camera+Ribbon+Cable+for+Raspberry+Pi&_id=121051772597&&_trksid=p2057872.m2749.l2658)

### resolution
Change the startup mpegstreamer settings for the picamera to increase the resolution and get the full FOV 
```
cd /root/bin
sudo nano webcamd
```
then change `camera_raspi_options` on  line 10. I couldnt manage to get the full resolution of the pi camera working, but this seems to work ok

`camera_raspi_options="-fps 10 -x 1640 -y 1232 -ex auto"`


### Timelapse
Change to on `Z change`, then change the retraction Z-Hop to .1mm, otherwise it will take snapshots when it retracts, rather than change layers. 

Under settings (the spanner), under Webcam & Timelapse, under advanced settings, change the `Timelapse bitrate` to  10000k and the FFMPEG threads to 4. This will make better quality timelapses, but as it uses 4 threads its best to leave the pi alone doing this (less than a minute or so)





