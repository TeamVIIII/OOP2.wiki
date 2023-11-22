# Setup Requirements
## 1. Download VS CODE - ALL USERS
Use this link to download VS Code based on your current OS: https://code.visualstudio.com/download. When finished downloading open the download and finish the installation process.

## 2. Download GIT - ALL USERS
Use this link to download git based on your current OS: https://git-scm.com/downloads. When finished downloading open the download and finish the installation process. To ensure you have completed this correctly, open your terminal and type this command: "git --version", hit enter you should see a similar response: "git version 2.39.3"

## 3. FOR MAC/LINUX USERS ONLY
### 1. Install homebrew 
Press command + spacebar, then search terminal. Open the terminal then copy this command: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" in the terminal and hit enter. You would have to enter the password you use to login to your computer,NB. as you type your password it will not be visible on screen. Press enter and wait for the installation to complete. To ensure homebrew is installed correctly, enter this command "brew -v" in terminal, press Enter you should see an output similar to this "Homebrew 4.1.21".

### 2. Install Java and JavaJDK
Copy this command "brew install --cask adoptopenjdk" and paste it in the terminal. Press enter and wait for the installation to complete. To if you successfully completed the install, copy this command "java --version" and you should see a similar output:

openjdk 17.0.6 2023-01-17

OpenJDK Runtime Environment Temurin-17.0.6+10 (build 17.0.6+10)

OpenJDK 64-Bit Server VM Temurin-17.0.6+10 (build 17.0.6+10, mixed mode)

### 3. Install Maven
In the terminal, enter this command: "brew install maven" and press Enter. When the installation is completed, to know if it was correctly installed, enter this command in the terminal: "mvn --version". You should see a similar outout to this: 

Apache Maven 3.9.5 (57804ffe001d7215b5e7bcb531cf83df38f93546)

Maven home: /opt/homebrew/Cellar/maven/3.9.5/libexec

Java version: 21.0.1, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/21.0.1/libexec/openjdk.jdk/Contents/Home

Default locale: en_US, platform encoding: UTF-8

OS name: "mac os x", version: "14.0", arch: "aarch64", family: "mac" 

## 4. Windows Java Installation

### Windows Setup

Check if Java is installed on your device.

***

1.Open command prompt from the Search bar
> i. Type in the search bar cmd or command prompt.
> ii. Select run as administrator.

1)b. Open command prompt using 🪟 + r
> i. Type cmd into the search bar that appears.
> ii. select enter for user privilege.
> ii.b. select ctrl + shift + enter for admin privilege.

2. Checking Java version
> i. Type **Java --version** 
###vvThe image below should appear vv
![Java Commands response](https://i.imgur.com/IbC0RF1.png)

***
If no response is indicated Go to Java's site and install Java and run it on your device.
[Java Site](https://www.java.com/en/)
***

### Download and Setup of Java JDK (Java Development Kit)

1. Download the Java JDK
-->[JAVA JDK](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)

2. When installing the JDK, place it into the JAVA directory on your device for ease of setup.

3. Setting up the JDK
> i. In Settings go into System.
> ii. In System go into About
> iii. In About, under Device Specifics. Select **Advanced System Settings**
> iv. A window similar to the one below will appear. Select **Environment variables**

> v. 
>![System Properties](https://i.imgur.com/q4YFMUM.png)

> vi. A table Titled Environment Variables will appear, containing Two Tabulated Dialog boxes.

> > i. User Variable

> > ![User Variable](https://i.imgur.com/DcbSKX2.png)

> > ii. System Variable

> > ![System Variable](https://i.imgur.com/qhrqzW0.png)

> vii. In System Variable, Select new
> > i. Copy the JDK path where it was previously installed and paste it into the **Variable Value**

> > ii. Name the Variable **JAVA_HOME**

> > iii. Select **Ok** to save the information

> viii. In User Variable, Select **PATH**
> > i. A tabulated Dialogue box will appear

> > ii. Select **New**

> > iii. Type in Dialogue box **%JAVA_HOME%\bin**

> > ![PATH](https://i.imgur.com/dAUFkSH.png)

> > iV. Select **Ok**

> xi. Restart your Windows device 

> x. Open the command prompt as indicated previously.

> > i. Run the command for checking the JAVA version --> **JAVA --version**

> > ii. Run the command to check the jdk PATH -- **ECHO %JAVA_HOME%**

> ![JDK Command](https://i.imgur.com/PIE1JvF.png)


***

## 5. INSTALL VS CODE EXTENSIONS

### Firstly, open VS CODE
For Windows users press "CTRL + SHIFT + X", for MAC users press "COMANND + SHIFT + X". This would open VS Code extensions, in here firstly search "CodeRunner" extension and press install.
<img width="1160" alt="Screenshot 2023-11-22 at 11 07 05 AM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/c2bae99e-e3a4-4b4f-b697-47f0350c975d">

### Secondly, search "Extensions Pack for java" and press install
<img width="1176" alt="Screenshot 2023-11-22 at 11 10 00 AM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/4100607d-d817-4d2e-be71-7f8bae98fcb0">

### Thirdly, close and reopen VS Code and move on to this page [How To Run](https://github.com/TeamVIIII/OOP2/wiki/Implementation#how-to-run) <----- by clicking to see how to run the code and tests.




# How To Run

## 1. OPEN YOUR TERMINAL
For Windows users: Press the windows icon at the bottom left of screen, search "Command Prompt" and click Command Prompt to open  
For Mac users: Press COMMAND + SPACEBAR and search terminal, then press enter.

Copy this command "cd Desktop", paste it in the terminal and press Enter. Now copy this command "git clone https://github.com/TeamVIIII/OOP2.git", paste it the terminal and press enter.

## 2. Open VS CODE 
<img width="1402" alt="Screenshot 2023-11-22 at 11 37 07 AM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/4c001798-0a86-4d66-a74d-31cdf89c1948">
When VS Code is opened, click icon circled in red in the above image. Go to your desktop, then look for the folder named "OOP2". Click this folder, then click the folder named "autograder".  Then proceed to click Open.

### For Mac users use the below image as a guide:
<img width="1236" alt="Screenshot 2023-11-22 at 11 48 39 AM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/83e7a9c5-03ca-4d04-8f7a-5cf11c624ad6">

### For Windows Users use the below image as a guide:
![WhatsApp Image 2023-11-22 at 13 45 46](https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/1699651c-5848-467c-9c10-603f562a828e)
For windows users click "Select Folder" instead of Open.



## 3. TO RUN CODE
Click the src folder, then click the main, then click java/oop2_project folder and finally click the main.java file. Finally to run the program click the run button. Use the below image with steps 1-4 as a guide:
<img width="1470" alt="Screenshot 2023-11-22 at 11 53 50 AM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/49290fea-000a-4225-82b6-67176b96d3da">

After clicking run, the program would be executed in Vs Code integrated terminal. Here you enter the file path for the zip of zipped submissions to be graded by the system and a pdf report is created in each students submission folder taking the name of the student's submission folder.

## 4. To RUN TESTS
Click src folder, then click the test/java/oop2_project folder and click the TestSuite.java file. Finally click the green arrow at line 22 in TestSuite.java file to execute all tests. Use the below image with steps 1-4 as a guide:
<img width="1470" alt="Screenshot 2023-11-22 at 2 03 38 PM" src="https://github.com/JervalThomas/Instagram-For-Dogs/assets/128245527/97ea39af-5226-4679-8d4d-8f7447afb2da">

