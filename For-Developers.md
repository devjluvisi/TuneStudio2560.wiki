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
When a state is  destroyed via ```delete prgmState``` then all of the variables and data in the state are destroyed and a new state must be assigned.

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
Buttons in TuneStudio2560 use a debounce rate to decide whether or not to register a button press. The debounce rate is about 500ms by default.  
Some checks for button press in TuneStudio2560 do not use a debounce rate. This is to allow for fast access when a button is pressed.  

The **SELECT** and **CANCEL** buttons are automatically tied to interrupts. The ```select_btn_click()``` and ```cancel_btn_click()``` are tied to both of these buttons.  
Some states will not do anything with these interrupts but others may use them to exit the menu and load a new one, or skip instructions.  

If a state decides to utilize these interrupts then the ```immediateInterrupt``` global variable will be toggled on.  
While on, many methods in TuneStudio2560 will skip or ignore there execution to complete as fast as possible as long as the variable is true.  
This allows the fast skipping of text for example.  

If a state does not use interrupts then it may navigate using the ```void update_state(StateID state)``` which allows the switching of states without using interrupts.
### How Songs Work
#### Definitions
- **Note Structure:** A C++ struct which contains a ```const char* pitch``` (human readable, ex. GS2) and a corresponding frequency in hertz ```uint16_t frequency```. A note can be represented as a single tone in a song.
- **Button Frequency Structure:** A C++ struct with a 8 bit integer signifying a button and an array of notes (17 in length) which signifies all possible notes for that tune button.
- **Tone Frequencies Array:** A PROGMEM array which stores 5 button frequency structures for each tune button. Contains all of the possible pitches and frequencies for each tone button.
- ```MAX_SONG_LENGTH```: The maximum allowed size of a song (255 default).
- ```MAX_SONG_AMOUNT```: The maximum allowed number of songs on an SD card.
- ```EMPTY_NOTE```: A note struct with "0000" as its pitch and 0 as its frequency. Is skipped by songs.
- ```PAUSE_NOTE```: A note stuct with "PS" as its pitch and 1 as its frequency. Used to signify a pause in the song.

#### Description
A song is a class in TuneStudio2560 which can symbolize a series of tones that the application should play.  
Each tone playes for a specified amount of time **TONE_LENGTH**. After the tone has been played then the song waits **TONE_DELAY** milliseconds before playing the next tone.  
Every song class has an array of 16 bit unsigned integers which signify the frequency (hz) that each note in the song has. (Note that the song class does not store any note structs)

Songs can also be parsed from files via the "sd_" methods in the **main.cpp**.

The max possible length of each song changes a ```song_size_t``` datatype which modifies its typing depending on the setting of ```PRGM_MODE```. This allows a fast way to change max song size above 255 without having to change every ```uint8_t``` datatype.
#### Adding/Removing Notes
Frequencies (16-bit unsigned integers) can be added to the song via the ```add_note(uint16_t note)``` and the ```remove_note()```. Songs cannot go below 0 in size and cannot go above ```MAX_SONG_LENGTH```.
#### Playing Back
Songs can be played back using the ```void play_song()```function. However, this method is **BLOCKING** and will stop code execution.  
As a result, the **Listening Mode** state uses a different non-blocking way to play the song back.
### LCD Functions
### Seven Segment Display
### SD Card
### Dynamic Allocation & Heap Fragmentation
### Delays
### Debugging & Performance Metrics
### Other
