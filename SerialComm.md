# SerialComm

***

## Description : 

SerialComm is a communication device interface for serial Communication. All communication are format in JSon.

## Code exemple : 

### create a SerialComm object : 

To create a serialComm object you need to provide the serial port you want to open and the baud rate you want to use. For exemple if we want to open the a serial communication on port "COM4" at a baud rate of 57000 bit/s :

`Comm = SerialComm("COM4", 57000)`

### Send JSon :

To send a JSon message you only need to call the methode `SerialComm.sendJSon(JSon) `. For example if we want to send a message with the object we created in the last section we will do : 

`Comm.sendJSon(Json)`

### Read JSon :
To read a JSon message you only need to call the method `SerialComm.readJSon() `. For example if we want to read a message with the object we created in the last sections we will do : 

`recevedJson = Comm.readJSon()`

### check if a message is available : 
To check is a message is available for reading, you only need to call the methode `SerialComm.isMessageAvailable() `. For example if we want to know if a message is available in object we created in the last sections we will do :

`Comm.isMessageAvailable() `

the function will return true if a message is available and false if no message are available

