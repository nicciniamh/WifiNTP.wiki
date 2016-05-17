# ESP8266 and NTP (Network Time Protocol)

The ESP8266 is a very nice microcontroller with a built-in wifi transceiver. The board I used to build this was a WeMos D1 R2 but it also works on a D1 mini, and will probably work on any ESP8266 the Arduino IDE supports. 

There was no special wiring involved as all the work takes place on the device. 

Because having an accurate time of day clock may be essential to many applications I wrote a C++ class library, packaged for work with the Arduino IDE. 

General usage is:

WifiNTP ntp; ntp.begin(); ntp.time();

This will, if you’re connected to wifi, get UTC from time server(s).

Methods: 

`ntp.begin() - Basic init of functions, use default servers. 
ntp.begin(long tzadjust) - Initialize functions and set the timezone adjustment, in seconds. Use default servers. 
ntp.begin(char ** ntpServers) - Init functions with null terminated array of pointers to time servers in dotted quad notation. A max of 4 will be used in round robin.
ntp.time() - return time when last acquired
ntp.time(tzadjust) - adjust the time and return. Use -1 or void for no adjustment.`


For the code for this project, please see: 
WiFiNTP Library GitHub Page



EDIT: Please note the actual UDP NTP Code I used is by  [Michael Margolis](http://www.gv.com/team/michael-margolis/) and  [Tom Igoe](http://www.tigoe.net) in the Arduino WiFi library. That code states it is public domain. Thanks, guys! 