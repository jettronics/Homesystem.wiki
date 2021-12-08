## Server Hardware
Central unit of the Homesystem is a Raspberry PI 3B+:  
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/Raspi3BPlus.png|alt=Server Controller Hardware]]   
The Raspi board is connected to another board to receive Voltage Supply and messages over air. 

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerHardwareSchematic.png|alt=Server Receiver Hardware]]  

The Raspi switches the amplifier connected by STDBY on and off and plays webradio over the audio cinch connector.  
The ATTiny receive messages from remote devices or sensor devices over air by RXB6 receiver (HF_RECEIVER connector) and forward these to the Raspi over Serial Interface. The RXB6 receiver is shown below.  

<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/RXB6SuperheterodyneReceiver433MHz.png" width=300 align=left><br/><br/><br/><br/><br/><br/>  

## Amplifier Hardware
### Voltage Supply
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/AmplifierHardwareSupplySchematic.png|alt=Amplifier Supply Hardware]]  
### Stereo Amplifier
<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/AmplifierHardwareSchematic.jpg" width=400 align=left><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
## Sensor and Remote Devices
<img src="https://github.com/jens-th-user/Homesystem/blob/main/Images/FS1000ATransmitter433MHz.png" width=150 align=left><br/><br/><br/><br/><br/><br/><br/><br/><br/>
### Remote Controller  
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/RemoteHardwareSchematic.png|alt=Remote Hardware]]  
### Water Detector
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/DetectorHardwareSchematic.png|alt=Detector Hardware]]  
  
