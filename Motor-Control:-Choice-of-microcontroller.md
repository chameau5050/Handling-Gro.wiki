
You have many choices to control the motor. But, we will show you two different ways to do this:
## The first way: Use an Arduino microcontroller, like an Anduino Mega 2560.
### advantage:
- Compatible with platform.io in Visual Studio Code.
- The code is more flexible.
- The implementation of a new type of engine is quick and easy.
- Lest expensive than a OpenCr card.

### disadvantage:
- If you want to use Dynamixel motor, this is not very user friendly. 

#### Go see the section [Motor Control(Arduino)](https://github.com/chameau5050/Handling-Gro/wiki/Motor-Control(Arduino)) for more information.

## The second way: Use a OperCr microcontroller. 
### advantage:
- This card is compatible with the Dynamixel motor. 


### disadvantage:
- Unfortunately, if you use Visual Studio Code with platform.io, this is not compatible. You must be using the Arduino IDE application to program and send your code in the OpenCr card.
- The code is less flexible.
- More work is required for the user to implement the addition of a new type of engine.

#### Go see the section [Motor Control(OpenCr)](https://github.com/chameau5050/Handling-Gro/wiki/Motor-Control(OpenCr)) for more information.

