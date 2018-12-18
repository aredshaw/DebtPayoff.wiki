# Welcome to the DebtPayoff wiki!

## The MacOS documentation is still under construction. Ignore what you see below!

This wiki is for beginners. If you are not used to compiling and running a java program, this wiki will get you up and running. By the end, you should be able to run DebtPayoff from any platform.

## Chose your platform:
##### MacOS (this page) / [Windows](https://github.com/aredshaw/DebtPayoff/wiki) / [Linux](https://github.com/aredshaw/DebtPayoff/wiki/MacOS)

## This document will help you:
* How do I install Java?
* How do I configure Java?
* How do I download DebtPayoff?
* How do I compile DebtPayoff?
* How do I run DebtPayoff?

## How do I install Java?
#### Windows 10
In order to compile and run a Java program, you must first install the JDK (Java Development Kit). Follow the steps below.
1. Download the [JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html) from Oracle to your computer. (Java SE means standard edition. This is what you will use.)
2. Install it by double clicking on the download. This will lead you through the installation to your machine.

Java is now installed.


#### MacOS


#### Linux

## How do I configure Java?
#### Windows 10
Configuring Java is a bit tricky and consists of setting the path variables. Carefully follow these steps and you should be up and running soon.
1. Go you your Control Panel
2. In the search box at the top, type in **Environment** and in the dropdown menu, select **Edit the system environment variables**. A new window will pop up labeled "System Properties"
3. In System Properties, you should be on the **Advanced** tab. At the bottom of that screen, select **Environment Variables**.
4. Double click on **Path** and click **Browse**.
5. Find the place where the "bin" folder is located inside the JDK. On my Windows 10 computer it is located in **C:\Program Files\Java\jdk-10.0.2\bin**. Select that folder and click "OK."
6. Click **Browse** again and add **C:\WINDOWS\system32**, and then add **C:\WINDOWS** the same way.
7. In order for these changes to take effect, **reboot the computer**.

Now your Windows 10 computer is ready to use Java.

## How do I download DebtPayoff?
Really, there are two main ways you can download the source code for this program: The easy way and the developer's way. I will show you both.

### The easy way
1. In a web browser, go to https://github.com/aredshaw/DebtPayoff/tree/master/src.
2. Right-click on **DebtPayoff.java** and select **Save link as...**
3. Select where you want to save the code and click **Save**.

### The developer's way
For this you will use git
1. Download [git for windows](https://gitforwindows.org/).
 * For MacOS use [git for MacOS](https://git-scm.com/download/mac).
 * For Linux use this website: [git for Linux](https://git-scm.com/download/linux).
2. Install git by double clicking your download.
 * In Linux use your package installation tool
3. On Windows right click on the windows icon in the bottom right of your computer screen. Select **Run**.

![Windows 10 Menu](images/Windows10_menu.png)

![Popup Window](images/Run.png) ==>![Command Prompt](images/Command_Prompt.png)
 * For MacOS
 * For Linux

4. Navigate to where you want to save your files. For a handy sheet on Windows command prompt, there is a good cheat sheet [here](https://www.makeuseof.com/tag/essential-windows-cmd-commands/).
5. In your web browser go to https://github.com/aredshaw/DebtPayoff. (Create a GitHub account if you have not done this yet.) Then at the top right of the DebtPayoff page, click on **Fork**.
6. On that same page just below that click on **Clone or Download** and then click on the clipboard icon to the right of the URL (web address). I circled where you should click in red.

 ![Clone or Download-Clipboard](images/GitHub_Clone_Clipboard.png)

7. Go back to your command prompt and type:
```
git clone {use CTRL-V here to paste the URL}.
```
Here's an example:
```
git clone https://github.com/aredshaw/DebtPayoff.git
```
The whole project is now downloaded to your computer.

## How do I compile DebtPayoff?
1. In the command prompt go into the DebtPayoff directory
2. type: ```cd src```
3. Inside the src directory type: ```javac DebtPayoff.java``` and hit enter

If it compiles correctly, just ```type java Debtpayoff.class``` and the program will start.

*Unfortunately this last part does not seem to work correctly. While I can compile it using NetBeans, I cannot do so successfully from the command line.*
