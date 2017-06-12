# Welcome to the dash-back wiki! #

## Running stable version in lab ##

* Open a terminal and `cd` to `~Desktop/dash-back-stable/dash-back`
* Execute `sudo python ledcontrol.py` in terminal.
* Now open a web browser and go to `http://localhost:8000/`
* The application will be launched 







## Setup your own Raspberry Pi ##
If you own a Raspberry Pi and want to setup the project at home:

* install Raspbian on your raspberry pi.

* install required packages:  
  - Tornado Server: `sudo pip install Tornado`
  - scapy:  `sudo apt-get install scapy`
  - `sudo apt-get install tcpdump`
  - `sudo apt-get install arp-scan`
  - `sudo pip3 install scapy-python3`

Note: "scapy-python3" is required if python code is in python3

* If you want to use your pi as access point: Configure the raspberry as hotspot. Connect the raspberry to a router using a LAN cable. Kindly check referenced PDF file “setting-up-a-raspberry-pi-as-a-wifi-access-point.pdf”.



## References ##

* Understanding tornado based server:
   - http://www.giantflyingsaucer.com/blog/?p=4586
   - http://www.tornadoweb.org/en/stable/websocket.html

* Introduction to HTML, JavaScript and CSS
   - https://www.w3schools.com/js/
   - http://www.tutorialspoint.com/w3css/

* Understanding connection of Dash Buttons.
   - http://www.instructables.com/id/Amazon-Dash-Button-Lamp-Control/
   - http://www.instructables.com/id/Wireless-Doorbell-Raspberry-PI-Amazon-Dash/
   - https://howchoo.com/g/ymy4nza0nzb/reboot-your-raspberry-pi-using-an-amazon-dash-button





