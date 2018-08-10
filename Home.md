D̢̢̞͚̮̟̠̻̰̘͍͎̜͇̣C͏̴̪̦͍̟͡Z̴̛̟̮͔͍̳̰̼̗̹̘̖̳̟̪̀į̤͔͉͔̜̗̹̼͉̘͓̦͖̤͕̣̕͟͟͝a̛̠͉͇̖͈͎̟̞̥̗͝ͅ ̸̧͈̣̻̺͉̪͢2̴̵͎̙̘̫̠̳͉͈͙̰͕̳̘͖̣̭͎͢0͙̠͈͖̫̥̫͈͖͉͈̕̕͜͢1̵̩̜̙̹͕̹̣̲͓̯̣̻̫͓̗͟͠8҉̴̴̰̩̮̠̱̫͇
̶̰̲̹̣̻͘




# About the Badge
This years badge is a badge. You can wear it around your neck with a laynard if you prefer. It lights up, and if we can get some code written it may do other _things_


# Build Guide
Your badge will likely come as a kit. Below is a full build guide, but you likely have the leds already pre-installed on your badge.

1. Install the Key Alignment Diffuser. This laser cut acrylic piece only goes one way, line up the notches on the top of the acrylic with the gold plated holes on the badge. Place the keys into the grid and through the PCB one at a time. Finally put something stiff ontop of the keys, like a book or piece of cardboard, and flip the badge over. Now solder the keys in place.

![](http://dczia.net/buildImages/DCZia%20Badge-2.jpg)
![](http://dczia.net/buildImages/DCZia%20Badge-3.jpg)
![](http://dczia.net/buildImages/DCZia%20Badge-4.jpg)
![](http://dczia.net/buildImages/DCZia%20Badge-5.jpg)
![](http://dczia.net/buildImages/DCZia%20Badge-6.jpg)
![](http://dczia.net/buildImages/DCZia%20Badge-7.jpg)

3. Solder on battery pack onto the back of the pcb. The red wire goes through the + hole, and the black wire goes through the - hole. Use the double sticky tape to attach the pack to the board.

3. Add the OLED screen to the front of the pcb. The screen should go off to the right from the pins. J6 is the OLED screen header, its closest to the SD card slot. 

4. Solder on the SAO headers if you wish. There are two on the upper left and right sides of the badge. 

5. Turn on badge, bling out.

Bonus **** Format an SD card to Fat32 and stick it in. Flash the newest firmware and your badge will record in a text file all the BLE devices it sees. Neat!

# Troubleshooting

LEDS are flickering. -- Possibly a bad solder joint. Use a soldering iron on low heat (300 deg C or less) to remelt all four pads on the led. The LEDs are heat sensitive, so be careful.

Badge is stuck red and showing "Initializing" -- Batteries may be low. Change your batteries. Sometimes the badge will just take 10-20 seconds to boot due to shitty code. We are still working on that (Sorry our bad...) Also if you leave the OLED off, the badge will not boot due to improper resistance. Put your screen on.
