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
![20260409_115240](https://github.com/user-attachments/assets/93fff038-7d7a-49b1-8f67-8af6bc7c931f)

2. use the saw or cutters to remove the bottom part of the plastic tube.  The minimum to remove is ~1.5 cm.
![20260409_115456](https://github.com/user-attachments/assets/2ff73f00-c0ff-4c2b-86a6-d8ea236a15dd)

3. assemble the camera brace and the camera mounts
![20260409_120234](https://github.com/user-attachments/assets/7f421e75-cd9b-42d9-a340-50b8765c7412)

4. hot glue the mounts to the cover.
- make sure to verify what the camera orientation will be if the container has texture that could impact the video.
- make sure the ribbon cable coming out of the camera goes directly into the hole in the cover
![20260409_121313](https://github.com/user-attachments/assets/e5a99ae1-ebff-4175-a0ad-a95b6206a92c)

5. hot glue the cut end of the tube into the hole of the cover.
![20260410_174733](https://github.com/user-attachments/assets/5f45372c-8e76-4e14-a845-89bbefb33a5a)

6. attach the ribbon cable to the camera, pass the ribbon cable through the tube, then sit the camera into the brace
![20260410_175338](https://github.com/user-attachments/assets/8ed4b44c-b39a-4c50-9d8a-75ba0ded0eca)

7. hot glue the sound detection sensor in the sound detector box, then hot glue the box in the cover where it doesn't interfere with the camera
8. hot glue 3 F-F jumper cables to the pins of the sound detector.  Wire them trough the tube  If needed, attach and hot glue a M-F at the other end as an extension
![20260410_181558](https://github.com/user-attachments/assets/7e742943-e097-4264-8b92-c5fde08bfcdc)

9. place both push button into the button array.  Connect 4 F-F jumper cables  on one side, then hot glue all in place.  NOTE: the button on the rounded side of the array will be referred as button 1 (Shutdown), while the one with the flat side will be referred as button 2 (Stop script)
![20260410_182415](https://github.com/user-attachments/assets/862e2d11-ecd4-465e-8904-2f6c868e1f89)

10. place the Raspberry Pi and the RTC on their base.  Hot glue if needed
11. drill a hole in the bottom of the big box with the hole saw
12. place the pi and the real time clock in the box

## Connecting Wires
<img width="1687" height="1022" alt="pi-zero-w-gpio-pinout" src="https://github.com/user-attachments/assets/99f3276d-f58c-4c88-8060-51eeb87feb3b" />

13. connect the GND, 5V, SDA, and SCL pins of the RTC to the corresponding pins of the pi using 4 F-F jumper cables.
14. connect button 1 to GPIO 21 and Ground, and button 2 to GPIO 13 and ground.  Which wire goes to which pin is not important
15. place the tube through the hole of the box.  Connect the camera ribbon cable, then connect the sound detector to 5V, GND and GPIO 17