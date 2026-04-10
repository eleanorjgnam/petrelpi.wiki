# BOM:

## Purchased parts
* 1x Raspberry Pi Zero
* 1x 32Gb SD card
* 1x Micro Infrared Night Vision Camera
* 1x ribbon cable
* 1x USB micro to USB A HUB
* 1x USB drive
* 9x F-F jumper cable
* 1x Sound Detection Microphone Module Switch
* 2x push button
* 1x RTC DS 1207
* 1x small round plastic container
* 1x solid plastic tube

## 3D printed parts
Print 1 of each unless otherwise specified
[3mf models](https://github.com/eleanorjgnam/petrelpi/tree/e0f286003fb2110f9e7fe88ceafd28d124b7a44c/parts)

## Tools
* drill
* 3/4 inch hole saw
* hot glue gun
* saw (preferred) or cutters
* #1 Philip screw driver
* (optional) #0 Philip screw driver


# Assembly
1. use the hole saw and the drill to make a hole in the cover of the round container
2. use the saw or cutters to remove the bottom part of the plastic tube.  The minimum to remove is ~1.5 cm.
3. assemble the camera brace and the camera mounts
4. hot glue the mounts to the cover.
- make sure to verify what the camera orientation will be if the container has texture that could impact the video.
- make sure the ribbon cable coming out of the camera goes directly into the hole in the cover
5. hot glue the cut end of the tube into the hole of the cover.
6. attach the ribbon cable to the camera, pass the ribbon cable through the tube, then sit the camera into the brace
7. hot glue the sound detection sensor in the sound detector box, then hot glue the box in the cover where it doesn't interfere with the camera
8. hot glue 3 F-F jumper cables to the pins of the sound detector.  Wire them trough the tube  If needed, attach and hot glue a M-F at the other end as an extension
9. place both push button into the button array.  Connect 4 F-F jumper cables  on one side, then hot glue all in place.  NOTE: the button on the rounded side of the array will be referred as button 1 (Shutdown), while the one with the flat side will be referred as button 2 (Stop script)
10. place the Raspberry Pi and the RTC on their base.  Hot glue if needed
11. drill a hole in the bottom of the big box with the hole saw
12. place the pi and the real time clock in the box
13. connect the GND, 5V, SDA, and SCL pins of the RTC to the corresponding pins of the pi using 4 F-F jumper cables.
14. connect button 1 to GPIO 21 and Ground, and button 2 to GPIO 13 and ground.  Which wire goes to which pin is not important
15. place the tube through the hole of the box.  Connect the camera ribbon cable, then connect the sound detector to 5V, GND and GPIO 17