Welcome to the wiki!
This is a project for one of the courses at the University of Agder (Uia) due Spring 2019. 
#  DnD Char-gen

The intent of this project is to make a minimalistic DnD Character Generator. As there are many existing tools out there all-ready, this generators aim is to streamline the character building process and to minimize the information overflow to ease the process of creating characters, especially for new players.

# Group
[Trym Staurheim](https://github.com/Nosp1)

[Kevin Antonio Rateni Iatauro](https://github.com/WalkingPizza)

# Rough development path
1.	Create a rough outline of all aspects that go into creating a character. (done)
2.	Create the command-line interface. (complete, can currently make simple characters)
3.	Set up a GitHub repository that will enable people to contribute. (done)
4.      Create a Gui for a nicer experience, while creating your character. (in the works)
5.       Add simple translation file to enable people to easily translate the project from the native language
        English. (in the works. Will support Italian and English natively.)
6.	Research the appropriate licensing: As DnD is under the OGL. Open-gaming-license. (being researched)
7.	Further, develop the CLI to further incorporate DnD Features. On top of that list is a Random Background 
        Story for your character. (Being researched)


If time: 
As there already exists many open source projects on DnD there are potential for cooperation with other projects – the CLI already incorporates a simple random-roll generator to generate the characters stats. Furthermore, it could be interesting to connect the interface to currently established API´s for easier data handling of dnd rules and content.     

# Installations
1. If you do not have Java installed, download it [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html)

2. Install Git Bash, see how [here](https://hackernoon.com/install-git-on-mac-a884f0c9d32c) for Mac and Windows 10 [here](https://liveoncode.com/installing-gitbash-on-windows-10/)

3. Open Terminal
For Mac: press cmd + space and search for terminal then press enter. A small window should open.

For Windows: After installing git bash you can right click on your Desktop and press Git Bash here, or press the start button followed by search, and search for git bash.

4. Create or go to the desired folder where you want the program to be stored locally. For example, C/programfiles/here

5. Navigate with cmd (on mac) or git bash shell on Windows to the same directory.

6. In console **type cd <path to directory>** 
_for example cd go/src/github.com/Nosp1/IS-123/dnd/._

7. In the desired directory **type in console: git clone https://github.com/Nosp1/Dnd/**. To clone this repository.

8. You should now have all the files. 

9. In console type **ls -l to list all files.** If you do not see a Main.java file you are in the wrong directory. If you see a Src folder listed. type **cd Src to navigate to it**. If you do not see a Src folder, you should see A folder called DnD/. Type **cd Dnd/src/ to navigate to src**.  

10. Type **javac main.java** to compile the program

11. Type **java main to run it**.

12. Your Terminal should now become the character creator.  

       