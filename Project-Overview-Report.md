# Table of Contents
Table of Contents............................................................................... 2
1.   Introduction........................................................................................... 3
1.1   Overview.............................................................................................. 3
1.2   Objectives............................................................................................ 3
1.3   Approach............................................................................................. 4
1.4   Resource Projection........................................................................... 4
1.5 MIlestones and Deliverables ……………………………………………………………….. 4

***

# 1. Introduction
## 1.1 Overview
The purpose of this project is to allow the administrator to set conditions for the general user through monitoring their session on the system and their application’s run-time. In administrator mode, the user can monitor the computer’s CPU and RAM performance. These functions can be used for a parent restricting their kid’s usage on the computer as well as for preventing certain programs from overworking their computer, making the product a mix of a computer monitoring system and a parental control application.
## 1.2 Objectives
Implement a monitoring system that keeps track of certain aspects of the CPU. 
Implement a role-based access system that gives a user different permissions based on their role.
An administrator will be able to manage the other user’s time usage and CPU usage.
Merge the two systems so that a user with a higher-level role can create rules that the monitoring system will force a user with a lower-level role to abide by.
Recontextualize as a parental control system.  

***

## 1.3 Approach
Details:
IDE: Visual Studio 2019/2022
Programming Language: C# .Net Framework 4.7.2
Output type: Windows Application
Type of project: Windows Forms App (.NET Framework)
We plan to divide the work into two, with one side focusing on the front end and the one handling the back end.
Front end:
Metro Framework: will be used to create a modern UI. This added NuGet to Visual Studio will still have the same components as a normal Windows Forms Application with a different style.
Switching between Administrator and Normal User: There will be a big button on the left of the main window which will show the type of user that is currently being used. Admin will change the button to red as well as the window’s theme, while Normal Guest will change it to blue. To switch the user will click the button and a drop-down will show up to sign out or switch user.
Monitoring System: While in administrator mode the user will see two round progress bars along with a graph that will portray the usage of both the RAM and CPU.
While the application is running: The GUI needs to be running in the background and show the alerts. The program’s interface will only be fully shown once the icon on the taskbar tray is pressed.
Styling the GUI: Through Windows Forms, one may add objects into the application and then code them. For example, A button can be added and then the code can be provided for it. Moreover, Windows Forms allows for the program to be customized and styled.


Back end: 
The system will work under the assumption that the first user to access the application will be the administrator and will prompt them to set credentials. 
Normal users should not be able to change the rules set by the Administrator. 
After the rules have been set by the Administrator, performance counters will be used to check if the computer is maintaining the set rules. 
If rules are not met then the program will prompt different warning messages to a Normal user regarding the status of the system, if the rules reach an undesirable condition then the system will log a Normal user out.
When a user inputs a switch between Administrator and Normal user, if an Administrator is switching then they should be logged out so normal users cannot access their permission but if a Normal user is switching to an Administrator then they will need to enter the set credentials. 
1.4 Resource Projection
Windows Forms Performance Counter - Provides the % usage of the RAM and CPU
Metro Framework - Used to style the Windows Forms
Process. Start Method - Has methods to lock and shut down a PC
Two computers with Windows 10
Faculty help
Visual Studio 
Management Class - Gets the processes that are running in the system and attains the CPU’s temperature
System.Diagnostics - Closes running processes/applications

***

## 1.5 Milestones and Deliverables
	Schedule Completions
Creating Azure Repository (12/22/2021)
All team members have joined 
All team members have access to the same project
Create the Sign-In Page (1/16/2022)
The first sign-in page finished
The sign-in page allows access to different user roles
Implement the Role-Based System (2/21/2022)
Make sure that a user can sign in as a guest or as a higher-level role.
Make sure the system creates a session based on the rules set by the high-level role. 
Make sure the system does not allow a low-level role to change the rule.
Make sure a session key is created so that a user can log back in and change the rules.
Make sure the rules set by a high-level user are maintained by the system.  
Finish Status Report 1 and Requirements
Implement the Monitoring System (3/28/2022)
Make sure CPU usage is tracked and displayed to the user.
Through % is gauged in a progress bar and a detailed graph. 
Finish Status Report 2 and Design.
Only the administrator will be able to monitor the computer’s status.
The administrator can set a limit to the basic user’s session in terms of:
The administrator will be able to set a timed session
The administrator will be able to set a limit to the CPU usage
The administrator will be able to set a limit to the RAM usage 
Contextualize UI (4/2/2022)
Make sure GUI is kid-friendly. 
Make sure graphical components display correct messages about the status of the system.
Make sure  
Testing and Finishing Touches (4/27/2022)
Finish Final Report
***
