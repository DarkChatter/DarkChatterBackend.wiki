# Welcome to the DarkChatterBackend wiki!

I'm going to walk through setup for working with our project

# Equipment:

* 2 Computers that support Monitor mode on wifi card ( 1 PC is fine)
* Linux (Good Luck with Windows for mon0 + Winpcap)
* Wifi Dongle (IF using VM)

# Software:

* Python        Comes with Ubuntu , can update it
* Wireshark   sudo apt-get install wireshark
* PIP             sudo apt-get install PIP
* NPCAP      Should Come with Wireshark
* Scapy         sudo apt-get install scapy  or pip install scapy  or get from git and install

* $ git clone https://github.com/secdev/scapy.git
* $ cd scapy
* $ sudo python setup.py install

## All in one - NO Pip install + PIP Scapy: 

sudo apt-get install tcpdump graphviz imagemagick python-gnuplot python-cryptography python-pyx Wireshark scapy aircrack-ng


# Getting Started

### Setting to wifi to monitor mode
 - iwconfig - you should see your card on the list 802.11
 - airmon-ng start xxxx - where xxxx is name of 802.11 card
 
### Test if Packet Injection is Supported
 - aireplay-ng -9 xxxx - where xxxx is the name of the 802.11 card in monitor mode

### Run Wireshark to pickup Packets (2nd PC if possible)
 - sudo Wireshark
 - Select Interface that is in monitor mode

### Run Python File
 - sudo python ScappyFile.py
 - CMD + C to stop as your flooding 802.11 with broadcasts :octopus: 

### View Sent Packets on PC2 in Wireshark
 - LPT: Filter and Not Selection to narrow the list



