## Server Class Diagram
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerSoftware.png|alt=Server Class Diagram]]  
## Node-RED Speech Control flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDAmazonEchoNodes.png|alt=Node-RED Speech Control flow]]  
## Node-RED Alarm and Webradio flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDSmartPhoneNodes.png|alt=Node-RED Alarm and Webradio flow]]
## Device Data Transmission
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/BiPhasMarkCode.png|alt=Bi Phase Mark Code]]  
| Category | Bit length | duration | 
| --- | --- | --- | 
| Start | - | 5*240µs = 1.2ms |
| Device-ID | 4 Bit | 4*480µs = 1.92ms |
| Data | 2 Bit | 2*480µs = 0.96ms |
| Parity | 1 Bit | 1*480µs = 0.48ms |
| Stop | - | 240µs = 0.24ms |

Total transmission length is 4.8ms

