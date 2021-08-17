# Developers Guide
## Prologue
Welcome to the official TuneStudio2560 guide for developers.  
This guide goes into very specific details on how the software of TuneStudio2560 works and how it interacts with the various hardware components of TuneStudio2560.  
By the end of this guide you should have a firm understanding of the code structure and how TuneStudio displays information to the user.  

TuneStudio2560 is already very well documented with comments in the code but this wiki page will go indepth on how TuneStudio2560 functions.


Examples of code blocks will frequently be used to convey examples.  
Note that in each file in TuneStudio2560 there are comments on what the file is for and how it functions. It is recommended to read those as well.  

## Important pre-notes
There are some quick notes to understand before continuing on how TuneStudio2560 software works.

* All major constants are declared in the **tune_studio.h** header file. This includes pins as well as global variables such as the LCD or Segment Display. This file also includes all of the "global" methods to the entire program. Each global method is defined in this header file and can be used throughout different files in TuneStudio.
* The **main.cpp** file is both where the program begins but can also be thought of as a utility class. Most methods in **main.cpp** can be used outside of **main.cpp** and are useful for other classes to perform functions relating to the LCD, SD Card, segment display, etc.

## Software Explanation
### Inital Setup
### Program States
### Buttons, Interrupts & Navigation
### How Songs Work
### LCD Functions
### Seven Segment Display
### SD Card
### Dynamic Allocation & Heap Fragmentation
### Delays
### Debugging & Performance Metrics
### Other