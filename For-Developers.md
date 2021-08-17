# Developers Guide
## Prologue
Welcome to the official TuneStudio2560 guide for developers.  
This guide goes into very specific details on how the software of TuneStudio2560 works and how it interacts with the various hardware components of TuneStudio2560.  
By the end of this guide you should have a firm understanding of the code structure and how TuneStudio displays information to the user.  

TuneStudio2560 is already very well documented with comments in the code but this wiki page will go in depth on how TuneStudio2560 functions.


Examples of code blocks will frequently be used to convey examples.  
Note that in each file in TuneStudio2560 there are comments on what the file is for and how it functions. It is recommended to read those as well.  

## Important pre-notes
There are some quick notes to understand before continuing on how TuneStudio2560 software works.

* All major constants are declared in the **tune_studio.h** header file. This includes pins as well as global variables such as the LCD or Segment Display. This file also includes all of the "global" methods to the entire program. Each global method is defined in this header file and can be used throughout different files in TuneStudio.
* The **main.cpp** file is both where the program begins but can also be thought of as a utility class. Most methods in **main.cpp** can be used outside of **main.cpp** and are useful for other classes to perform functions relating to the LCD, SD Card, segment display, etc.

## Software Explanation
### Initial Setup
First, the ```setup()``` function begins by initializing all of the hardware on TuneStudio2560.  
There are two flags in TuneStudio2560: ```#DEBUG``` and ```#PERF_METRICS```. If ```#DEBUG``` is enabled then the Serial monitor will begin and messages will be printed when flags in the code are crossed. PERF_METRICS displays occasional RAM usage including HEAP fragmentation as well as stack usage (requires DEBUG to be true). Sometimes PERF_METRICs also might display how long a function takes to execute.  
The pins are setup, the lcd is started, and the 7 segment display is initialized.  
When the lcd is being created, special characters are also added to the LCD. These characters, defined in ```tune_studio.h``` are retrieved from PROGMEM and then copied into memory where they are added.  
The SD card module is also checked for functionality. If the SD module does not work then the program gives an error message and will not boot.
### Program States
**General Description**: In TuneStudio2560 there are different "states" that the program can be in at any point in time.  
Different states change how button presses are handled, information that appears on the screen, and general code execution.  
For example, one state might read a SELECT button press as an indication to add a note to a song while another state might see it as a way of pausing the current song being played.  

Each state inherits from the ```state.h``` class which holds the ```ProgramState``` class.  
The program state defines the basic methods that every state shares.  

Every state is defined in the ```states.h``` class along with each states own unique global variables.  

Every state also has a ```StateID``` associated with it. This helps the program compare states to each other in a quick way.

#### Lifecycle of a State
The current state the program is in can be seen from the global ```prgmState``` variable.
```cpp 
static ProgramState* prgmState;
```
A state is then assigned to the ```prgmState``` by dynamic memory allocation ```new``` .  
Each state has one ```init()``` method and one ```loop()``` method.  
The ```init()``` method is run only when the state first loads.  
The ```loop()``` method is repeated as long as the state is active.  
When a state is  destroyed via ```delete prgmState``` then all of the variables and data in the state are destroyed and a new state must be assigned.[^1]

#### Custom Methods & Variables
Every state in TuneStudio can have its own personal methods and private variables.  
Private variables defined in each state can be thought of as global variables for the ```init()```, ```loop()``` and any other methods that state has.  
All global variables should be defined private in the header file.
#### Types of States
TuneStudio2560 has 5 standard states the program can be in.  
**Main Menu**: Controls the main menu text and loops through some basic controls.  
**Creator Mode Menu**: A menu that lists the instructions for creator mode.  
**Creator Mode**: A state which allows the creation, saving, and simple playback of songs.  
**Listening Mode Menu**: Gives instructions for listening mode. Also allows a user to select a song when the instructions have finished or been skipped.  
**Listening Mode**: Allows the user to playback their selected song as well as pause, rewind, and go forward.
### Buttons, Interrupts & Navigation
### How Songs Work
### LCD Functions
### Seven Segment Display
### SD Card
### Dynamic Allocation & Heap Fragmentation
### Delays
### Debugging & Performance Metrics
### Other

[^1]: Hello