# Welcome to the CyberSecLab wiki!

##Experiment One : Intro to Wireshark
This experiment is meant to demonstrate how to find MAC addresses with `nmap`, create a monitoring interface, configure Wireshark to track network traffic not directed to the local machine and capture packets to prove that two devices are communicating with each other
### Objectives
Scan network with `nmap` and find useful information on connected devices
Learn how to set up monitor mode with `airmon-ng`
Learn how to track WLAN traffic with Wireshark
### Procedure
After setting up your client and server with the two Raspberry Pi's, enter the terminal and type the following command. 

    nmap -O <<local.ip.addr.1/24>> 

In my case it was:

    nmap -O 192.168.1.1/24

This command will start nmap, scan the local network and provide information on the devices that are connected. This information will include MAC addresses and other unique identifiers that will help us track WLAN traffic with Wireshark.

Find the MAC address of your Raspberry Pis (their local ip address will be shown) and make note of them. 

Next enter Kali Linux and connect to the internet with the ASUS wireless adapter. Open the terminal, type `ipconfig` and press enter. This command will show all the interfaces you can use to connect to the local network. Put your attention on `wlan0`. To monitor traffic we need to make a monitoring interface with this.

To make the monitor, type the following into the terminal:

    airmon-ng start wlan0 (*or which ever wlan interface you want*)

This will make an new interface on `ifconfig` called `mon0`. Now it's time to start Wireshark.

After activating Wireshark through the GUI menu bar or the terminal, double click the 'mon0', choose to "capture packets in monitoring mode" and disable the choice to "capture packets in promiscuous mode". Hit "OK" and then hit the green start button.

You will be brought into the Wireshark packet capture screen. Every packet sent through the WLAN (ideally) will show up on the window. Find the MAC addresses of your Raspberry Pis.

Congratulations...you have used Wireshark to find out that your Raspberry Pis are communicating with each other.
 