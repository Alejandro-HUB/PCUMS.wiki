# Table of Contents

### Table of Contents
### Revision History 
### 1. Introduction
* 1.1 Purpose 
* 1.2 Document Conventions 
* 1.3 Intended Audience and Reading Suggestions 
* 1.4 Product Scope 
* 1.5 References 

### 2. Overall Description 
* 2.1 Product Perspective 
* 2.2 Product Functions 
* 2.3 User Classes and Characteristics 
* 2.4 Operating Environment 
* 2.5 Design and Implementation Constraints
* 2.6 User Documentation 
* 2.7 Assumptions and Dependencies 

### 3. External Interface Requirements 
* 3.1 User Interfaces 
* 3.2 Hardware Interfaces
* 3.3 Software Interfaces 
* 3.4 Communications Interfaces 

### 4. System Features 
* 4.1 System Feature 1 
* 4.2 System Feature 2 (and so on) 

### 5. Other Nonfunctional Requirements 
* 5.1 Performance Requirements
* 5.2 Safety Requirements
* 5.3 Security Requirements
* 5.4 Software Quality Attributes
* 5.5 Business Rules 

### 6. Other Requirements 
* Appendix A: Glossary 
* Appendix B: Analysis Models 
* Appendix C: To Be Determined List

***
# Revision History
![image](https://user-images.githubusercontent.com/58063303/154775629-7c01ecf8-509f-4a0d-87df-39d4b19e73c7.png)

***
# 1. Introduction

## 1.1 Purpose 
The purpose of this project is to allow the administrator to set conditions for general use through monitoring their session on the system and their application’s run-time. In administrator mode, the user can monitor the computer’s CPU and RAM performance. These functions can be used for a parent restricting their kid’s usage on the computer as well as for preventing certain programs from overworking their computer, making the product a mix of a computer monitoring system and a parental control application.

## 1.2 Document Conventions
Requirements that are written in a normal font will be high level and necessary for development. Features that are lower priority, will be italicized. This format will show that a feature is a possible future implementation, which is not essential for our software's current functionality. 

## 1.3 Intended Audience and Reading Suggestions
The intended audience for this requirements document is future programmers that would work to either maintain our application or wish to develop a similar software product. Knowing the architecture as well of the design of a software application is essential for developers as well for the customer/project manager that requested the product. In this case, Dr. Greg Simco is our base target audience because he requested the development of this application. The goal is that through this document, he will get a clear view of what our vision is for this application. The overview, as well as the requirements, should give a clear picture and answer any questions about our software product. 

## 1.4 Product Scope
The goal for this project is to create a Windows Software Application using C# .Net Framework 4.7.2 for both the front and back end of our product. This software will allow an admin user to monitor their PC's status. This will help a system administrator mitigate their CPU and RAM usage for no throttling while working. This application's limiting features can also be used for a parent to limit their kid's run-time in the System. 

We chose to develop this application because it will enhance a user's experience while using their computer. Users such as those who want to use their computer's capabilities without damaging their system will want to use our product. Our app will educate consumers about a process's RAM and GPU usage because it will send user-friendly messages to the GUI when certain thresholds set by the system administrator are reached. 

With the help of our software, a consumer will enjoy both them and their guests using their system without damaging it by reaching process thresholds harmful to the computer. The system administrator will make sure that their computer is managed and cared for to their needs through a user-friendly GUI that is simple to navigate and which gives feedback that will keep the user informed about every status of the product.

***

# 3. External Interface Requirements

## 3.1 User Interfaces
The current design of the product includes navigations that indicate clearly what they are for which will help the user navigate our product in a simple way. Moreover, buttons are grayed out when they are not accessible in certain conditions. This is an initial design that will not reflect the final release of the software.

### User settings form:
![image](https://user-images.githubusercontent.com/58063303/154781030-1544f1ef-3a7b-4983-bbc6-86bead125005.png)

* The following form includes a bigger button in the middle which will begin the main feature of our software. The other buttons are labeled with the exact task that they will accomplish when clicked. The session rules are listed as dropdowns to indicate that the value can be changed.

### Login Form:
![image](https://user-images.githubusercontent.com/58063303/154781087-32825490-ac51-4a51-8761-c5f9ec9bfb6e.png)
* The login form has two radio buttons that correspond to the two user types. A guest will be able to sign in with the session ID that an admin provides.

### User Management Form:
![image](https://user-images.githubusercontent.com/58063303/154781255-652c7c31-4e2c-414f-9284-a472bb276a52.png)
* This form has a delete button for each user. The delete all button is only accessible by the system admins, which means that regular admins will have this button grayed out. Once clicked it will say "are you sure you want to delete all users?".

### Main PCUMS Form
![image](https://user-images.githubusercontent.com/58063303/154781340-a8e3d2c3-fa50-423e-b319-49c2045731c8.png)
* This form has a button with a gear on it which usually corresponds to settings, and in this case, it does too. The user can view their current settings for the session. Again for easy navigation, the product includes buttons that say exactly what they will accomplish and have clear names such as "Go back to sign in".

## 3.2 Hardware Interfaces
This application was built for computers with Windows as their operating system. This software interacts directly with the hardware because it is measuring the amount of RAM and CPU usage that the processes running on the machine are using. Our product will use the % for the utilization of each process for certain features. 

## 3.3 Software Interfaces
Our application will not have a database, we will be using a text file to store all the information used by the consumer. The software will edit, write, and delete as needed from the text file for each particular task. 

## 3.4  Communications Interfaces
Our software will not be using any network protocols or any communication standards. In terms of security, only the admins can set rules for the guest users and only the system admin can manage the other admins. Moreover, the guest/normal user will need certain Session IDs to use the computer which they will obtain from the administrators. Each time an admin signs in a new Session ID will be generated.

***

# 5. Other Nonfunctional Requirements

## 5.1 Performance Requirements
### Performance requirements needed to run our Software:
**Supported Operating System(s)**
* Windows 8, Windows 8.1, Windows 10

**Hardware Requirements:**
* Processor: Intel Core i5 and above (such as Intel Core i7, or Intel Core i9) OR the following or above from AMD: Ryzen, Athlon 3000, Athlon PRO, or A-Series PRO
* Hard Drive: 128GB+ Solid State Disk (SSD) with at least 50GB of free disk space
* Memory: 8 GB

### Performance requirements needed to access certain features/rules:
* Once the CPU limit is reached, the user will get logged out of their Windows account and all the processes that they were running will be terminated. 
* If the user is approaching the CPU limit then they will get 1 message with a warning. 
* The same rule as CPU will be applied to the RAM. 
* When the user reaches their timed session limit they will be logged out of the account.

## 5.2 Safety Requirements
There are no safety requirements for our software because it is designed to protect your hardware.

## 5.3 Security Requirements
* Each Administrator has a login and password
* There is a System Administrator that cannot be deleted and manages the other Administrators
* The System Administrator can give the other Administrators access to certain forms and to edit/delete other Admins except for the System Admin
* A guest/normal user will be given a Session ID unique to each Admin
* The Session ID will be randomized each time an Admin changes their rules for a Session
* The guest/normal user will not have access to Session Rules or any Administrator Forms
* The guest/normal user will be given a Session ID to access the Administrator's computer with certain Session Rules set by the Admin

## 5.4 Software Quality Attributes
### Adaptability:
* A guest/normal user will adapt easily to our system because they only need to enter a Session ID to use the Administrator's computer.
* An Admin will have to learn what each form they access is for which will be simple because each Form and Button has a comprehensive and informative label.
### Availability:
* There are 3 types of users for our Software: System Admin, Admin, and guest/normal user. Each user will have different access levels to each functionality of our application.
### Portability:
* Once our software has its first release, it will be open source. Anyone will be able to access our software from my GitHub to download it and use it on their System.
### Testability:
* Each administrator can sign in to our software, set session rules, get a session id, and then test a session using that session id.
### Usability:
* Our software is usable because it has clear labels and form names that tell the user what each of our features does. 
* Our software is useful because it accomplishes exactly what we advertise.

### 5.5 Business Rules
These are already listed under Security Requirements
