# Portable Function Generator (AFGo):
Team members: Jacob Isakson, Carson Brown, Cody Borovsky


<img src="https://embed.github.com/view/3d/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/app_icon2.PNG" width = 5% height = 5%>


## Project Description
Arbitrary Function Generators (AFG) are devices that generate and produce a variety of standard waveforms. They allow the user to change certain characteristics of the outputted waveform, without needing to implement the hardware themselves. A portable AFG allows the user to perform the above actions without being connected to a standard outlet connection for power. Instead, they utilize a battery cell or battery pack to supply the waveform's needed power.

This github page will describe the parts, code, and hardware necessary to create a portable AFG using the mbed NXP LPC1768 microcontroller.

## Specifications
* Amplitude: -5-5 V
* Offset: -5-5 V
* Frequency: 10-20,000 Hz
* Duty cycle control on select waveforms
* Optional compact, portable case for field applications


## Parts List
Note that batteries, resistors, capacitors, diodes, switches, and mounting materials are not listed in the part list, as they are common components (and subjective to personal preference). However, we suggest panel mount components. This way, they can easily be mounted to the case by drilling holes into the front panel.

| Part  | Description | Link |
| ------------- | ------------- | ------------- |
| mbed Microcontroller | mbed NXP LPC1768  | [sparkfun](https://www.sparkfun.com/products/9564) |
| ACEIRMC DC Step-up Converter | Boost Converter | [amazon](https://www.amazon.com/Aceirmc-Current-Converter-Adjustable-Regulator/dp/B082XQC2DS) |
| LM555 Timer | LM555CN/NOPB | [digikey](https://www.digikey.com/en/products/detail/texas-instruments/LM555CN-NOPB/6575) |
| TL071 Op Amp | TL071CP | [digikey](https://www.digikey.com/en/products/detail/texas-instruments/TL071CP/378372) |
| RPG | SparkFun Qwiic Twist Rotary Encoder| [sparkfun](https://www.sparkfun.com/products/15083) |
| Speaker | Speaker - PCB Mount| [sparkfun](https://www.sparkfun.com/products/11089)  |
| uLCD | uLCD-144-G2 GFX| [sparkfun](https://www.sparkfun.com/products/11377) |
| 5V Regulator | L7805 | [digikey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) |
| 3.3V Regulator | LD1117 | [digikey](https://www.digikey.com/en/products/detail/stmicroelectronics/LD1117V33-DG/3028553) |

## Flowchart and Schematic
Flowchart:

![](https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/AFGo_connections_graphic.PNG)

------------------------------------------------------------------------------------

Schematic:

.sch files for Kicad 6.0 can be found here: [Hardware](https://github.com/jacobeisakson/ECE4180_AFGo/tree/master/Hardware)

![](https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/schematic_image_v2.PNG)
## Case Design

.stl files can be found here for printing the ABS case:  [Hardware](https://github.com/jacobeisakson/ECE4180_AFGo/tree/master/Hardware)

<script src="https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Hardware/AFG%20Case%20Back.STL"></script>



<img src = "https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/waveform.png" width = 40% heigh = 40%>

------------------------------------------------------------------------------------
| Bottom | Outside | Inside look |
| ------------- | ------------- | ------------- |
| <img src = "https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/bottom_case_image.png" width = 70% heigh = 70%> |  <img src = "https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/box1.png" width = 70% heigh = 70%> | <img src = "https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/box3.png" width = 70% heigh = 70%> |

## AFGo GUI

For when you're at a bench, you can connect to a PC to power the mbed. The mbed can now be controlled using the AFGo GUI. Just enter your waveform settings, generate the waveform, and hit output.

![](https://github.com/jacobeisakson/ECE4180_AFGo/blob/master/Graphics/AFGo_app_image.PNG)

## Mbed Code
main.ccp for mbed

[mbed C++ Code](https://os.mbed.com/users/carsonbrown27/code/Project/)

## C# Code
All source code is included in this repository. Run it by importing the repository into Visual Studio. Make sure to build the solution file.

[C# GUI Code](https://github.com/jacobeisakson/ECE4180_AFGo)

## Controls and Video Demo
Below is a video showing some quick capabilities of the instrument. Let's quickly cover how to use the instrument:
* The first button rotates through the waveform pages
* The second button rotates your selected value (Amplitude, Frequency, etc.)
* Turning the RPG will change the value
* The third button changes your decimal place in order to change values easier
* The switch prevents a computer and battery powering the mbed at the same time (switch OFF when connected to PC | ON otherwise)
* Once you have the desired settings, push the RPG to start waveform generation. The button color will change to red and the speaker will play a tone when the waveform is ready.
* Press the RPG again to start outputting the waveform. Press the RPG a third time to stop the output.

Thus, the AFG follows a "generate -> start -> stop" pattern that repeats. Here is a quick demo video showing the operation of the instrument:  [demo video](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

Ok you got us...here is an actual video: [demo video 2](https://youtu.be/uYaft2ZmaaE)

## Additional Notes:
* The 9V batteries can be replaced by a higher voltage battery (such as an 11.1V LiIon battery pack), as this will allow for higher current applications. The filters and negative voltage rail should still function correctly, even with a higher voltage battery. Also note that the mbed's VIN takes a maximum of 9V and will need a voltage regulator between the battery pack for this to work.

* The frequency of the waveform will change the amount of memory used to create the waveform. This results in long waveform generation times for low frequency signals. This can be improved if buffers are not used to control the frequency.
