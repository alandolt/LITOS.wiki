# Important notes
Due to the high humidity, we recommend placing only the LED matrix with the microplates inside the incubator. LITOS’s PCB with the wall power adapter should be placed outside. 

# First steps: Setting LITOS up
1.  In rare cases the display might not be already attached to PCB. In this event, please plug the display into the headers in the middle of the PCB.
2.	Connect LITOS to a computer with a micro USB cable (not included, this is the same cable as you may have used some smartphones). Then run the “litos_flash.exe” script and follow the on-screen instructions to flash LITOS. After the flashing process, please remove the USB cable. 
3.	Connect the flat ribbon cable (16 pins) to LITOS. On the LED matrix there are two connectors for the flat ribbon cable. Please connect the cable to the input connector. It is located on the left side if the arrows on the back of the LED matrix point to the right and/or to the top. 
4.	Next, connect the power cable to the matrix and the PCB (cable with red / black wire). In order to insert it into the screw terminal on the PCB, we recommend that you cut off the metal fork at the end of the cable and then strip the two wires a bit. Alternative you can also bend the metal fork teeth. The red cable end belongs to “+Mat“, whereas the black cable end is inserted into the side labelled with “-Mat” on the screw terminal. 
5.	Start LITOS by connecting it with the wall power adapter. 
6.	Connect your notebook to the access point LITOS has created (like if you would connect to a W-Lan network). The name of the access point (SSID) is displayed on LITO’s screen (default name is “LITOS”). Open next a web browser (Firefox, Google Chrome, Safari, Edge) and enter 192.168.1.1 in the address bar to access the user interface. If you have problems establishing a connection to LITOS’s web interface, please restart LITOS by pressing the RST (Reset) button on the PCB.  
7.	LITOS can be customized on the setting page in the user interface. 

# Setting page
## Connection settings
LITOS configuration website is either accessible over the created access point (AP mode) or over a configured W-Lan network (WPA or eduroam mode). WPA mode can be used for all networks which use the default authentication over a network name and a key (WPA2 passphrase). To connect to LITOS in WPA or eduroam mode, the displayed IP address (on LITOS’s screen) can be entered in your web browser when you are in the same network. Please pay attention that the support for eduroam networks (WPA enterprise, authentication over username and password) is still experimental and may not work depending on your university. 
When LITOS is set to WPA or eduroam mode, but a connection to the desired network can not be established, AP mode will be activated after 30 s. 
Depending on the connection mode, there are different settings that can be modified. For example, when LITOS is in AP mode, the name of the access point (AP SSID) can be changed (important when multiple LITOS are used simultaneously). Additionally, the access point can be optionally secured with a password. 

## Matrix offset
In some rare cases the illumination on the LED matrix is off by one or multiple LEDs. In other words, when the LED with the coordinates 1,1 should be illuminated, the LED with the coordinates 2,3 is powered on. With the x / y offset this can be corrected, thus in this case the x offset would be -1 and the y offset -2. 


