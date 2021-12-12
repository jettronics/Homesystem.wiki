## Server Class Diagram
Homesystem Server Software has been developed on a Raspberry 3 B+ controller board with C++. The C++ class diagram is shown below:  

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerSoftware.png|alt=Server Class Diagram]]  

**Interpreter** is the base class to interprete all messages coming from outside and sending responses (e.g. Smartphone). The interpreter specific implementation have been realized by the derived classes **WebServer** for e.g. Smartphone communication, **WebCtrl** for Alexa speech commands and **RemoteCtrl** for Remote controller communication.  
**ProcMessage** uses following pipe mechanism 
```C++
void ProcMessage::init(blocking_type clienttoserver, blocking_type servertoclient)
{
    pipe(pipeClientToServer);
    pipe(pipeServerToClient);
    
    if( clienttoserver == UnblockingRead )
    {
        fcntl(pipeClientToServer[PipeRead], F_SETFL, O_NONBLOCK);
    }
    if( servertoclient == UnblockingRead )
    {
        fcntl(pipeServerToClient[PipeRead], F_SETFL, O_NONBLOCK);
    }
}
```
to decouple messages between Node-RED and C++ Homesystem applications. Formerly Apache Webserver has been used where a named socket **NamedSocketCom** connection was needed. This has been replaced by Noode-RED server where now a TCP connection is needed and implemented by **TcpSocketCom**.  
The messages coming from Remote controller or Water sensor will be received by SPI messages implemented in **SpiMessage**. The HF transmission itself will be received by the ATTiny26 µC see Firmware description.

**Control** is the base class to implement all events and commands coming from outside (e.g. Remote controller) via **Interpreter** class. The specific task and process implementation will be provided by the derived classes **Remote**, **WaterAlarm** and **Client**. All events and commands will be buffered by a vector and then processed by following function:
```C++
void Control::process()
{
    for( int i=0; i < devices.size(); )
    {
        devices.at(i)->task();
        
        if( devices.at(i)->finished() == true )
        {
            Control *remove = devices[i];
            delete remove;
            remove = nullptr;
            devices.erase(devices.begin()+i);
            
            cout << "\nControl task finished " << i;
            cout.flush();
        }
        else
        {
            i++;
        }
    }
    return;
}
```  
**Player** collects by dervied classes all Player specific commands and tasks. As player the music player daemon mpd and mpc is used and plays all Webradio stations stored in a play list as mp3 URLs.  
```C++
void Player::playStream( int iNumber )
{
    string strPlayerMessage;
    
    cout << "\nStream: " << iNumber << endl;
    
    status.iStream = iNumber;
    status.strStation = stations[iNumber];
    strPlayerMessage = "mpc play " + to_string(iNumber);
    system( strPlayerMessage.data() );
}
```

## Node-RED Speech Control flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDAmazonEchoNodes.png|alt=Node-RED Speech Control flow]]  
Followed the nodes using a code block  

#### Connection change
As soon as a connection change between Server application and Homesystem application happened status will be requested to update the remote devices like Smartphone etc.
```java
if( msg.payload == "change" )
{
    msg.payload = "radiostatusgetalarmstatus";
}
else
{
    msg.payload = "";
}
return msg;
```
#### Speech command nodes
The nodes Bathroom and Kitchen uses following implementation (shown for Kitchen only):
```java
msg.payload = "Kitchen=" + msg.on + "; Volume=" + msg.percentage;
return msg;
```
Volume plus and Volume minus are similiar to above with just one string for "volumeplus" and "volumeminus"

## Node-RED Alarm and Webradio flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDSmartPhoneNodes.png|alt=Node-RED Alarm and Webradio flow]]  
Followed the nodes using a code block

### Playing activity status
The nodes Bathroom activity and Kitchen actitvity uses following implementation (shown for Bathroom only):  
```java
if( msg.payload.includes("Bathroom: 1") === true )
{
    msg.background = "GREEN";
}
else
if( msg.payload.includes("Bathroom: 0") === true )
{
    msg.background = "RED";
}
msg.payload = "";
return msg;
```
The nodes for "Fill station" displays the actual station playing. This is done by following implementation (shown for #1 only):
```java
var stations = msg.payload.split(";");
if( msg.payload.includes("Station: 1") === true )
{
    msg.background = "GREEN";
}
else
{
    msg.background = "GRAY";
}
msg.label = stations[2];
msg.payload = "";
return msg;
```  
### Alarm status
The nodes Bathroom alarm, Kitchen alarm and Toilet alarm status uses following implementation (shown for Bathroom only):  
```java
msg.payload = msg.payload.includes("1: 0");
return msg;
```
