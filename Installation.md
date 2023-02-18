Due to the many updates and new forms of installation this will be broken into three portions. Furthermore, there will only be documentation will be on github installations.




## Fundamentals
### The Menu 
##
![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/gui/main/Screen%20Shot%202023-02-18%20at%2012.41.43%20PM.png "MarineGEO logo")

 
### Installing from the Graphic User Interface

To install from the GUI, follow these steps:

1. Select option 9 from the menu. (Note: older versions do not include an option 9 in the list)
2. Once option 9 has been selected, the command window will close and a GUI will pop up.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/gui/main/Screen%20Shot%202023-02-18%20at%2012.43.15%20PM%20copy.png "MarineGEO logo")
   
3. Select the "Install" option. Once you have selected it, you will be prompted by the following window.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/gui/Installer/Screen%20Shot%202023-02-18%20at%2012.44.51%20PM.png "MarineGEO logo")
   
4. You are now able to automate the installation between GitHub and Local folders. Simply enter the Git repository you want to download or choose a folder to connect.
5. Once the submit button has been entered, you will be prompted with a file display.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/gui/Installer/Screen%20Shot%202023-02-18%20at%2012.45.17%20PM.png "MarineGEO logo")
   
6. This window allows for automated complex installations as well. Once a file is selected, the window will close and the system will automatically differentiate between the needed environment for launches, thus completing the installation.


### Installing from the Command Line Interface

To install from the command line, follow these steps:

1. Select option 4. This will bring up a request to select between Local or GitHub.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/CommandLineInstaller/Installer/Screen%20Shot%202023-02-18%20at%2011.40.27%20AM.png "MarineGEO logo")
   
2. For utilizing GitHub, enter option 1. This will then request the repository you wish to download from.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/CommandLineInstaller/Installer/Screen%20Shot%202023-02-18%20at%2011.41.28%20AM.png "MarineGEO logo")
   
3. This has now completed the download of the selected GitHub repo and is now prompting the user to specify the activation of this script.

   ![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/CommandLineInstaller/Installer/Screen%20Shot%202023-02-18%20at%2011.43.12%20AM.png "MarineGEO logo")
   
4. This gives displays the succsess of the installation. 


### **Installing from the Command Line Connection**

Arguably the easiest way to install a GitHub package is simply open a command prompt window, or terminal window and enter `gh -I https://github.com/someone/something.git`. 

This command can now be broken down into the following:

- `gh` -> calls the Command Line Connection
- `-I` -> specifies the **Install** function
- `https://github.com/someone/something.git` -> the repository being installed.

Once the command has been run, you will be prompted with an interface that looks much like the following:

![MarineGEO circle logo](https://raw.githubusercontent.com/smoke-wolf/GHPM_Resources/main/github/CommandLineInstaller/Installer/Screen%20Shot%202023-02-18%20at%2011.43.12%20AM.png "MarineGEO logo")

*Note: You can change the [arguments](https://github.com/smoke-wolf/GitHub-Package-Manager/wiki/Command-Line-Connection#functions)*


