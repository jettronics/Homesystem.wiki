# Server Firmware
The firmware is running on ATTiny26 connected via SPI to Raspberry PI board.
## Wireless Data Transmission
To transmit data wireless on 433MHz a line coding has to be defined. In our case the BiPhase Mark coding has been selected since the clock on receiver side can be easily derived.  

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/BiPhasMarkCode.png|alt=Bi Phase Mark Code]]  

Following message protocol has been defined: 
 
| Category | Bit length | duration | 
| --- | --- | --- | 
| Start | - | 5*240µs = 1.2ms |
| Device-ID | 4 Bit | 4*480µs = 1.92ms |
| Data | 2 Bit | 2*480µs = 0.96ms |
| Parity | 1 Bit | 1*480µs = 0.48ms |
| Stop | - | 1*240µs = 0.24ms |
| Idle | - | 5*240µs = 1.2ms |

So it is possible to use up to 16 remote devices with a 2 Bit data range (4 values) which is sufficient to transmit Play commands like next, volumeup, etc. or e.g. Water detected. Total transmission length inclusive Idle time is 6ms.  
To increase stable transmission 3 messages with same content has to be received (sender repeats message until event or status change). 

## SPI Data Transmission
Server software can read the received data by ATTiny26 over SPI. Following state machine shows the implementation on ATTiny26. 

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerFirmwareStateMachine.png|alt=Server Firmware State Machine]]  

SPI send register will be written on init and then updated in case of change.  
The Server Software has to poll the SPI receive register to get all updates. 

# Detector Firmware
The Detector or Sensor device main function is to inform the Homesystem server application about any Alarms or Events. This will be done by following state machine:  

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/DetectorFirmwareStateMachine.png|alt=Detector Firmware State Machine]]  

After waking up there are 3 different timers started. One for Power On (6s), one for Sound (1s) and one for sending messages (0.1s). As long as there is no further alarm condition the device go to sleep after 6s. Within this cycle the alarm sound will occur every second. During sound inactive (after every second) 30 times a message every 18ms will be sent.

