# All of these are case sensitive 

# Useful misc
airmon-ng check kill

airmon-ng start <_interface_>

# Sniffing
## Aircrack
airodump-ng <_interface_> <_options_>


Main options: 

-c/--channel (specific channel, eg '-c 1')

-d/--bssid (target bssid, eg '-d 00:1A:2B:3C:4D:5E')

-w/--write (write to file, eg '-w Dump, no file extension)

-b/--band (pick whole band instead of just channel, eg '--band bg' for 2.4GHz)

-C (frequencies in MHz, eg 'you're insane, go away')

-g/--gpsd (gps, eg '-g')

-r (read from file instead of network interface, eg '-r file.pcapng')

-N/--essid (target essid, eg '-N TestWiFi')

-M/--manufacturer (adds manufacturer column, eg '-M')

-t/--encrypt (filters by encryption type)

-W/--wps (adds WPS info column, eg '-W')

-A/--showack (ACK info, eg '-A')

-o/--output (output format, eg '-o kismet')

-U/--uptime (displays AP uptime, eg '-U')

## TShark (Nerd)
tshark -i <_interface_> <_other options_>

Don't use it enough and there are hundreds of suffixes, use wireshark or https://www.wireshark.org/docs/man-pages/tshark.html

# Attacks

## Deauth
### Aircrack
#### SET YOUR CHANNEL FIRST
aireplay-ng <_options_> <_interface_>


Main options:

-0/--deauth (deauth, eg '-0 5' to deauth 5 times, put a 0 for infinite)

-1/--fakeauth (attempts to associate, eg '-1 2' to authenticate with a 2 second delay)

-2/--interactive (interactive, eg '-2')

-a (target bssid, eg '-a 00:1A:2B:3C:4D:5E')

-e (target essid, eg '-e TestWiFi')

-9/--test (tests if your card supports injection, eg '-9'

#### Irrelevant or WEP (old)

-3/--arpreplay

-4/--chopchop

-5/--fragment

-6/--caffe-latte

-7/--cfrag

-8/--migmode

### MDK4
mdk4 <_interface_> <_attack mode_> <_options_>

Attack modes:


d (deauth, eg 'd')


Main options:

-w (whitelist file, eg '-w macs.txt')

-b (blacklist file, eg '-b macs.txt')

-s (speed in packets a second, eg '-s 5, default is unlimited) 

-c (channel hopping, eg '-c h' for 2.4GHz)

-E (target essid, eg '-E TestWiFi')

-B (target bssid, eg '-B 00:1A:2B:3C:4D:5E')

-S (target client mac address, eg '00:1A:2B:3C:4D:5E')

## Authentication 
### MDK4
mdk4 <_interface_> <_attack mode_> <_options_>

Attack modes:


a (authentication, eg 'a')


Main options:

-a (only target one AP\'s mac, eg '-a 00:1A:2B:3C:4D:5E')

-s (speed in packets a second, eg '-s 5, default is unlimited)

## Beacon spam
mdk4 <_interface_> <_attack mode_> <_options_>

Attack modes:
b (beacon flood, eg 'b')

-n (specific SSID instead of random, eg '-n TestWiFi')

-w (encryption type, eg '-w n' for none, WPA is 't', WEP is 'w', WPA2 is 'a') 

-h (channel hopping, eg '-h')

-c (channel, eg '-c 11')

-s (speed in packets a second, eg '-s 5, default is 50)

# Extra
More will be added soon, refer to these, and try airgeddon, it doesn't need a tutorial.

https://github.com/aircrack-ng/mdk4#attack-mode

https://aircrack-ng.org/ (fuckin\' down right now)

https://github.com/aircrack-ng/aircrack-ng/blob/master/README

https://www.wireshark.org/docs/man-pages/tshark.html
