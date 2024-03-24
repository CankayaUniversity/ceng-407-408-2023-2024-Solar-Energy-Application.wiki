# 1.INTRODUCTION
## 1.1 Purpose
To develop a web-based simulation tool to maximize the efficiency of solar energy
systems using the SolarEdge platform. [1]
## 1.2 Scope of Project
This project involves a web-based simulation tool developed based on SolarEdge
technology. The main goal is to provide detailed analysis on the placement, efficiency
and energy production of solar energy systems. This tool will provide a wide range of
services, from evaluating solar panel placement sites to financial modeling and energy
production forecasts. It will help users optimize their solar energy systems under
realistic conditions, while also contributing to environmental sustainability and energy
security.
## 1.3 Overview of the Document
This document contains the Software Requirements Specification (SRS) of the
"Solar Energy Application" project. In the first part, the general purpose and scope of the
project are presented. In the second section, there are terms and definitions used in the
project. The following sections detail the requirements of the project, the user interface
design and the system architecture. At the end of the document, the risks that may be
encountered during the project development process and the strategies for these risks will
be discussed. This document serves as a roadmap for the successful development and
implementation of the project.
# 2. OVERALL DESCRIPTION
## 2.1 Product Perspective
Its Place in the Market: While this application competes with similar simulation
tools in the solar energy industry, it differentiates itself with its user-friendly
interface, detailed reporting features and realistic simulation capabilities.
Integration of the SolarEdge platform provides the application with advanced
features and a broader user base for solar energy optimization. [1]
System Context: The application allows users to model existing or planned solar
panel systems, estimate energy production, and perform cost analyses. This helps
make more informed solar panel placement decisions and enables more effective
planning for sustainable energy solutions.
User Interface and Functionality: Users can evaluate the potential performance of
the system by entering various parameters and testing different scenarios. The app
also offers energy efficiency recommendations and cost-saving strategies.
This section details the project's overview and its position in the market, while
highlighting the unique features of the application and the value it provides to the
user. This helps develop the project in line with its overall goals and target
audience.
### 2.1.1. Development Methodology
For developing the project, we have planned to use Scrum which is an agile
software development methodology. Scrum is incremental and iterative. In scrum,
main work is divided into sprints which should be completed within a certain period
of time which could be 30 days on average. Iteration length of every sprint must be
equal, because scrum is an agile development methodology. Every Sprint includes
tasks which has own story points and risk points. Development team should have a
daily meeting every morning which should be maximum 15 minutes. Scrum has
three main roles which are product owner, scrum master and development team.

Product owner is the person who delivers the requirements, scrum master is the
person who manages the development team. Development team is the group of
developers who work on the project according to schedule. There are some
advantages of Scrum. First advantage is that it is easier to cope with changes because
of short sprints and constant feedback. Another advantage is problems can be
handled swiftly due to morning meetings. Also, it makes it possible to create quality
products in scheduled time. Figure 1 represents four sprints of the project on the lab
board. Sprint is one of the most important feature for Scrum methodology. At the
end of each sprint, a part of project has been completed and it has been presented to
customer for validation. [2]
## 2.2 User Characteristic
### 2.2.1. Participants

* The participant must be an employee of the solar panel company.
* Since the simulation language is Turkish, Deutsch and Flemish, the participant must read and understand these languages
* These users are familiar with the technical aspects of solar energy systems and need to perform detailed analyzes and simulations. For them, technical details of the application, energy efficiency calculations and system performance measurements are important
### 2.2.2. Company Admin
* The participant must be an employee of the solar panel company.
* Since the simulation language is Turkish, Deutsch and Flemish, the participant must read and understand these languages.
* For these users, the application's cost effectiveness, ease of use and reporting features are important. They want access to data that will provide an overview and guide investment decisions.

# 3. REQUIREMENTS SPECIFICATION
## 3.1 External Interface Requirements
### 3.1.1. User interfaces
This application is designed to run on modern web browsers and will be
compatible with multiple operating systems. The user interface will be a React
project with a responsive design for easy use and accessibility.
### 3.1.2. Hardware interfaces
The application will be compatible with standard computer hardware and will not
require any special hardware. However, a powerful processor and sufficient RAM
(Recommended: 8GB or more) may be required for high-performance operations.
### 3.1.3. Software interfaces
 The application will be developed using modern React.js and Node.js. Additionally, it
will require integration with Google API and up-to-date web technologies will be used for
this integration.
### 3.1.4. Communications interfaces
Users will be able to create and manage their own profiles in the application. This
will include users' personal and company information, their preferred settings, and
simulation history. For security and data privacy, users can securely create, edit and
delete their own accounts.

## 3.2 Functional Requirements
### 3.2.1. Profile Management Use Case
__Use Case:__
* Start
* Login as User
* Login as Admin
* Exit

__Diagram:__

![usecase](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Solar-Energy-Application/assets/80114964/33d4c938-e3a7-422e-a1b1-559216781bc6)

Figure 1 Profile Management Use Case

## Brief Description:
The use case diagram (Figure 1) illustrates the essential processes for users and
administrators to perform basic operations by logging into the system. Both users and
administrators have the ability to exit the system. Additionally, users can initiate the
Start function, while administrators have access to the Login as Admin function.
Initial Step by Step Description:
* The user logs into the system using a password.
* The administrator logs into the system using a password.
* If the password is invalid for the admin or user name, they must re-login.
* The administrator, user, and admin have the option to exit the system.
### 3.2.2. Options Menu Use Case
__Use Case:__

* Opening the Map
* Drawing and Calculation
* Visualizeing draws
* Exit 

![OptionsDiagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Solar-Energy-Application/assets/80114964/11bb53b3-e2b4-4b21-9c4e-94e6472bbdc8)

Figure 2 Participant Option Menu Use Case
## Brief Description:
This use case diagram (Figure 2) depicts the functionalities available to a company user
or general user within a mapping application. The user can perform several actions: open
the map to view different regions, utilize tools for drawing and calculations related to
mapping, visualize the drawings overlaid on the map, and exit the application.

### 3.2.3. Billing Use Case
__Use Case:__
* View Products
* Solar Panel Selection
* Cost Analysis
* Save
* Edit
* Billing
* Exit

__Diagram:__ 

![Biilngusecase](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Solar-Energy-Application/assets/80114964/febda6e3-09e7-4f3a-ba94-996374b9968f)

Figure 3 Billing Use Case

## Brief Description:
This use case diagram (Figure 3) shows the actions that the user and company user can
perform within the solar application. The regular user can select solar panels, perform
cost analysis, save their transactions and exit the application. The company user can edit
the information for billing purposes and send the results back to the regular user.

__Step by Step Description:__

___For User:___
* The user selects the desired panel from the solar panel selection screen.
* Cost analysis is made for the selected panel.
* Transactions are recorded in the system.
* The user can log out of the application after completing the transactions.

___For Company User:___
* The company user accesses the billing information edit screen.
* After the necessary adjustments are made, the information is saved.
* The edited information is sent back, matched with the normal user's actions.
## 3.3 Performance Requirement
* The processing speed of the software should be at most 2 seconds.
* Response time for user interactions should not exceed 1 second.
* The software must be able to perform solar energy conversion calculations with at least 95% efficiency.
* The system must be able to handle up to 10,000 users and large data sets without any problems.

## 3.4 Software System attributes
### 3.4.1. Portability
The software must be able to run smoothly on Google Chrome, Mozilla Firefox and Opera GX browsers. 
### 3.4.2. Usability
The interface should be intuitive and easily accessible for users.

### 3.4.3. Adaptability
The software must be able to quickly adapt to updates and changes in solar energy
technologies.
### 3.4.4. Scalability
The software must be able to operate without loss of performance in case the number of
users and data volume increases.
## 3.5 Safety Requirement
* Software must be protected with data encryption and secure communication protocols.
* User data must be protected against unauthorized access and backed up regularly.
* The system should receive regular security updates against possible security breaches.

# 4. Reference

[1] [Çevrimiçi]. Available: https://www.solaredge.com/en. [Erişildi: December 2023].

[2] Scrum,[Çevrimiçi].Available: https://www.techtarget.com/searchsoftwarequality/definition/Scrum. [Erişildi:
December 2023].