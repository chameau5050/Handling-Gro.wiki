# ControlMessage
***

## Description : 

ControlMessage is a class use to easily transport software message and in different communication protocols a ControlMessage is made of 3 part the type, the payload size and the payload.

### type : 
The type of the ControlMessage simply represent the type of request or information currently transport by the message, for exemple the type 7 mean that we resquest to set the motor position at the position specify in the payload. For more type in use refert to the section the Comm chart. 

### payload :   
The payload is simply an array of integer that represent the information we want to send to and other device. For exemple if we request to set the motor position the payload will contain all the joins position we wanted. 

## payload size : 
The payload size is simply the number of integer in the payload. This attribute is principally used in low level language

## code exemple : 

create a ControlMessage in Python :

to create a ControlMessage you only need to specify the type an the payload of the message you wanna send

`ControlMessage(type=7,payload=[10, 20])`  

## note : 
a ControlMessage should not be modified after his creation  

 