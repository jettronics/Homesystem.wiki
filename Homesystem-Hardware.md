## Server Hardware
Central unit of the Homesystem is a Raspberry PI 3B+:  
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/Raspi3BPlus.png|alt=Server Controller Hardware]]   
The Raspi board is connected to another board to receive Voltage Supply and messages over air. 

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerHardwareSchematic.png|alt=Server Receiver Hardware]]  

The Raspi switches the amplifier connected by STDBY on and off and plays webradio over the audio cinch connector.  
The ATTiny receive messages from remote devices or sensor devices over air by RXB6 receiver (HF_RECEIVER connector) and forward these to the Raspi over Serial Interface. The RXB6 receiver is shown below.  

<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/RXB6SuperheterodyneReceiver433MHz.png" width=300 align=left><br/><br/><br/><br/><br/><br/>  

## Amplifier Hardware
The audio amplifier consists of the voltage supply and the stereo amplifier itself. 
### Voltage Supply
The voltage supply schematic is shown below.  
  
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/AmplifierHardwareSupplySchematic.png|alt=Amplifier Supply Hardware]]  
The stereo amplifier needs a voltage supply of 14.4V. To provide this voltage the high input voltage coming from transformer needs to be decreased by a switching regulator to a voltage level that can be regulated by a 12V linear controller. To get a constant 14.4V voltage level a 2.4V Z-diode will be insterted into the ground pin of the linear regulator.  
To switch on or off the Voltage Supply part optocoupler will be used to receive the signal coming from Raspi.
### Stereo Amplifier
The central unit of the amplifier is the TDA1553Q with a power of 22W. Sufficient for rooms like kitchen, bathroom, etc.  
The switch mentioned as "stumm" can be replaced by a RC-network to suppress "blob" noise when switching on the amplifier.

<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/AmplifierHardwareSchematic.jpg" width=400 align=left><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
## Sensor and Remote Devices
<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/FS1000ATransmitter433MHz.png" width=150 align=left><br/><br/><br/><br/><br/><br/><br/><br/><br/>
### Remote Controller  
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/RemoteHardwareSchematic.png|alt=Remote Hardware]]  
### Water Detector
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/DetectorHardwareSchematic.png|alt=Detector Hardware]]  
  
