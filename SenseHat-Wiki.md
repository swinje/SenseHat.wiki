This repository contains some code to use with the Raspberry Pi. 
Tested on the B+ and with a SenseHat with the 8x8 display.
You need a Raspberry, a plain install of Raspbian, a Sensehat, and pull down the libraries for the SenseHat. This is well documented in the SenseHat documentation.<br>

digit.py is a handy utility to display the numbers 0 through 99 on the display. <br>
humid.py displays the humidity percentage as an integer using digit.py.<br>
temp.py does the same as humid.py but with temperature.<br><br>

stops.py is a utility that lists public transport stops in the Oslo region, Norway. Is used to fetch origin and destination for NextDeparture.py. You would only need to run this once to find Your stop IDs.<br>

NextDeparture.py shows minutes until the subway or bus leaves from a stop. This is based on the origin and destination, such that it shows the one you "want". I have only tested this for subway departures, so not sure about buses yet. It fetches data from Ruter's (Regional Transport Authority) open web service API.<br><br>

All you need now is a 3D printer to make a fancy case for Your Raspberry! Enjoy :-)<br><br>

BTW you can use the "screen" utility to be able to exit out of Your Raspberry and keep the program running. Or you could add it to the startup scripts. 
