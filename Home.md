Welcome to the common_libraries wiki!


Just a note, the radio commands are not finished. They don't have delays implemented. But the majority are finished. There are a few library files that i started but never completed. 


I've designed these file in such a way that it'll work in Keil IDE as well as Atollic True Studio. I'm currently STM32CubeIDE now. 

In Keil you could link to the files you needed. But in True Studio you have to point to where the source file are. Since the files are all in one folder, True Studio would try to compile all the files. Of course you'll get errors. So i had to include a LSP.h file that defined which files to include in the build process. Yes i could have made a folder for each type of library. But for simplicity and quick linking of a library, i decided to use a LSP.h file so it would work across different IDE's, even MPLAB-X from Microchip! 