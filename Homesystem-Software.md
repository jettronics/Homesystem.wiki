## Server Class Diagram
Homesystem Server Software has been developed on a Raspberry 3 B+ controller board with C++. The C++ class diagram is shown below:  

[[https://github.com/jens-th-user/Homesystem/blob/main/Images/ServerSoftware.png|alt=Server Class Diagram]]  

**Control** is the base class to implement all events and commands coming from outside (e.g. Remote controller). The specific task and process implementation will be provided by the derived classes **Remote**, **WaterAlarm** and **Client**. All events and commands will be buffered by a vector and then processed by following function:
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
## Node-RED Speech Control flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDAmazonEchoNodes.png|alt=Node-RED Speech Control flow]]  
## Node-RED Alarm and Webradio flow 
[[https://github.com/jens-th-user/Homesystem/blob/main/Images/NodeREDSmartPhoneNodes.png|alt=Node-RED Alarm and Webradio flow]]

