# EthernetComm

***

## Description : 

EthernetComm is a communication device interface for Ethernet(TCP/Ip) Communication. All communication are format in JSon.

## Code exemple : 

### create a EthernetComm object : 

To create a EthernetComm object you need to provide a open socket with the device you want to communicate. For exemple if we want to open the a Ethenet communication with a device locate at Ip address 127.0.0.1 on port 50000 :

`sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`sock.connect(('127.0.0.1', 50000))`

`Comm = EthernetComm(sock)`

### Send JSon :

To send a JSon message you only need to call the methode `EthernetComm.sendJSon(JSon) `. For example if we want to send a message with the object we created in the last section we will do : 

`Comm.sendJSon(Json)`

### Read JSon :
To read a JSon message you only need to call the method `EthernetComm.readJSon() `. For example if we want to read a message with the object we created in the last sections we will do : 

`recevedJson = Comm.readJSon()`

### Check if a message is available : 
To check is a message is available for reading, you only need to call the methode `EthernetComm.isMessageAvailable() `. For example if we want to know if a message is available in object we created in the last sections we will do :

`Comm.isMessageAvailable() `

The function will return true if a message is available and false if no message are available