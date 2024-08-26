# Software Requirements Specification for the City Passenger Transport Management System

**Course:** Software Engineering

**Academic Year:** 2024

**Author:** Niko Rastija

**Date:** March 2024

## 1. INTRODUCTION

### 1.1. Purpose
<div align="justify"> This document is designed to thoroughly explain the software requirements specification for improving the city passenger transport management system in the city of Varaždin. The document serves as a detailed description and breakdown of user requirements that will be necessary in the following phases of the development cycle. The target audience for this document includes programmers, developers, and designers who will use it to create a product intended for clients. The required product is software for public city transport in Varaždin, through which the citizens of Varaždin will be able to digitally track bus departure times, the current stops of certain buses, and have an overview of bus routes in the city of Varaždin. </div>

### 1.2. Scope
<div align="justify"> The idea and goal of the software solution involve the digitization and enhancement of the public city transport system in Varaždin. Currently, there are 5 bus lines that operate daily on different routes throughout Varaždin. A large number of passengers use public city transport, which they consider relatively outdated and underdeveloped. For this reason, a software solution is needed to improve the entire public city transport system. The main problem that the software solution addresses is the lack of a quality system through which passengers can clearly see the bus routes of Varaždin and a detailed timetable for the lines that pass through a specific stop. Since passengers are often uninformed about unexpected changes in the timetable, it is necessary to enable the display of when a particular bus arrives at a stop and at what time. The software solution not only facilitates the use of public transport for passengers but also improves the system for current employees. Currently, operations are managed manually, resulting in a lack of accurate information about the location of vehicles, unavailability of detailed timetables at stops, and a slow passenger boarding process. From the employee's perspective, it is necessary to digitally enable the simple definition of vehicles in the company's fleet as well as bus stops. Current employees would be responsible for defining bus routes and schedules through the system for each of them. The goal is to reduce the complexity of entering bus routes and simplify navigation for employees. The envisioned name for this software solution is "TestoBus," which we will refer to throughout this documentation. As the city of Varaždin currently lacks a sufficiently quality public transport system, the software solution will be created entirely new through multiple phases. First, it is necessary to specify the requirements, which has been done in this document, and only after that will the design of the software solution begin. If a quality software solution that meets all client needs is successfully built, it is expected to contribute in the following ways: facilitating the purchase of public city transport tickets, as well as scanning them on the bus. A more efficient and clearer system for reviewing bus routes and information on which stop the current bus is located. Faster informing of passengers in case of unexpected changes in public transport. Simpler input of new bus routes by employees, as well as their updates. </div>

### 1.3. Definitions, Acronyms, and Abbreviations
* **TestoBus** – the name of the software solution.
* **Timetable** – a term that refers to the schedule of bus departures on certain routes or lines.
* **Bus Route** – a route or path that a bus, tram, or other means of transport follows during its journey to connect different locations or stops.
* **GPS** – an acronym for Global Positioning System. A satellite system that allows for determining geographic position, speed, altitude, and time at any location on Earth.

### 1.4. References
* User Requirements Document (<a href="https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/5a8b7ca002d04e4737d4a03b7171b366bf859a63/Zadatak%20-%20Gradski%20prijevoz.pdf"> SOURCE LINK </a>)
* Document with all bus routes (<a href="https://varazdin.hr/upload/2023/08/kopija_finalno_linije_za_print_od_1-12-2021_64ed87414114d.pdf"> SOURCE LINK </a>)
* Example of Software Requirements Specification (<a href="https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/4f8edd2e5a78edc04cc786ef3e43be61874962ac/Documentation/Specifikacija%20softverskih%20zahtjeva%20-%20Primjer.pdf"> SOURCE LINK </a>)
* Github Wiki Instructions (<a href="https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/8d4b9159e4e629c8229d33e01d7dcacedcb7a2f4/Documentation/GitHub%20Wiki.pdf"> SOURCE LINK </a>) 


### 1.5. Document Structure
<div align="justify"> The upcoming sections of the document focus on further describing the previously mentioned problem, detailed specifications of client requirements, and the presentation of functional and non-functional requirements for TestoBus. The general description includes an overview of the expected product and the plan for developing the software. It also provides insight into the current state and shortcomings faced by public city transport. General issues related to the software solution, such as external systems that the software will use, comparison with other systems in context, and interface definition, are also described. Furthermore, the characteristics of the users who will use the system and general information about them are elaborated. Important constraints and assumptions that are expected to pose potential problems in the following phases of development are highlighted. Functional requirements encompass the operational aspects of the software solution and define the specific functionalities that the system will provide to users. When elaborating functional requirements, a template table is used, within which each requirement is described individually. The focus is on explaining the function of the system and the constraints that the system will face. Requirements are marked to be unique and potentially grouped according to certain functions, users, concepts, etc. By focusing on the system functions, it is ensured that the TestoBus software is robust, intuitive to use, and meets client expectations. Non-functional requirements describe aspects of the software that do not have a direct impact on the user but define the conditions under which the software will operate to meet user expectations and requirements. Clearly defined non-functional requirements will ensure that the TestoBus software is stable, efficient, secure, and easy to use, contributing to user satisfaction and the successful fulfillment of their needs. </div>

## 2. GENERAL DESCRIPTION

### 2.1. Product Perspective
<div align="justify"> Since the public city transport system does not have a sufficiently quality system in which our solution could be integrated, the TestoBus software solution represents a newly created, autonomous solution that will be integrated with existing public city transport systems, but will simultaneously act as a replacement for manual processes and inefficient vehicle management and information systems currently in place. The software solution will need to be integrated with several external systems that will be used daily. The expected external systems are: an external DBMS system through which all information about timetables, buses, bus stops in the city of Varaždin, and all necessary information for the system's functioning will be stored. This will ensure easy data management and the ability to change timetable information if necessary. In the context of web services, RESTful APIs will be used through which TestoBus will be able to communicate with other services or services via HTTP requests. The main functionality involves sending information and managing the list of schedules on the public transport website of the city of Varaždin. Each bus must have a physical GPS device that will be installed to track its movement. Using the GPS device, clients will be able to get information about which stop the bus is currently at. </div>

### 2.2. Product Functions
The software solution is tailored to client requirements and expects the following capabilities:
* Input, modification, and deletion of public transport bus timetables in Varaždin
* Display of all defined timetables and lines currently in operation
* Tracking each bus and its location via the GPS system
* Ability to print all information about timetables, stops, routes, and travel times
* Display of the expected arrival time of the bus at the stop
* Enabling passengers to purchase tickets through digital channels such as kiosks
* Tracking the current number of passengers on the bus

### 2.3. User Characteristics
<div align="justify"> The primary users of the software solution are precisely the people who use the public transport in Varaždin the most, namely pensioners. The software solution should be simple and adapted to the elderly population, as they often have different levels of computer literacy and experience with technology. They will probably use the software less often compared to other users, but will appreciate the simple interface and intuitive functionality they can understand. </div>
<br>
<div align="justify">In addition to pensioners who are the most frequent users of public transport in Varaždin, other passengers such as children, teenagers and adults also ride the buses. Computer literacy and experience with technology varies, but most of this group is literately competent to understand and use the services of a software solution. </div>
<br>
<div align="justify"> The following profiled users are employees who edit the train schedule. The user group that edits the timetable includes traffic planners, traffic analysts, traffic coordinators and supervisors. They have different levels of education and experience, but most employees have completed higher education such as college or university. Their technical literacy may vary, but they are capable enough to use the expected software solution to manage, edit and delete timetables. This user group works to ensure efficient and reliable public transport for users. </div>


### 2.4. Limitations
<div align="justify"> There are a number of legal regulations to which the software solution must be adapted, and this regulation is profiled as follows: it is necessary to ensure fiscalization if the software works with financial transactions, by which we mean the purchase of tickets at the Press. The software should be provided and formed in a high-quality and safe manner so that it respects all data privacy protection regulations (GDPR provisions). In the area of ​​physical, hardware limitations, it is necessary to consider the limitations of the devices on which the software will run, especially if they are devices with limited resources such as cell phones. In this case, it is necessary to consider the battery consumption. In order for the software to be integrated with new ideas in the future, it is necessary to create a quality system that can be used in the future for public city transport. </div>
<br>
<div align="justify"> Security is a big area of ​​this solution that needs to be additionally ensured so that a potential error does not appear in future phases. If the software processes sensitive or confidential data, high security standards must be ensured to prevent security threats and risks. Under no circumstances should personal information be leaked.</div>
<br>
<div align="justify"> In the programming and development of the solution, there may be requirements to use certain practices and standards in programming to ensure the reliability and stability of the software solution. In addition, adequate software modeling and testing should be ensured in order to identify and correct potential defects and errors prior to deployment. </div>

### 2.5. Assumptions and dependencies

<div align="justify"> The derived assumptions that may affect the solution in the future are the following: the possibility of changing the legal regulations related to city public transport or data privacy. If the software depends on external services through an API, there may be a release of a new version of the API that may require a change or adaptation of the software. Technological developments and changes may additionally require adaptation, change or expansion of the functionality of the software in order to remain of high quality. </div>
<br>
<div align="justify"> Potential changes in business requirements can lead to a situation where our software solution is not needed at all, and changes in user needs can lead to changes and adjustments of a few parts of the current system, to a complete change of the entire system from the beginning. There is a possibility of resource shortages, which means limitations in finances, time, human resources or materials that can affect the development of the software or the quality of the software if it has already been released. </div>

## 3. FUNCTIONAL REQUIREMENTS

**Identificator** | **FZ-1**
-- | --
**Claim**| The system will enable the registration of employees.
**Explanation** | TestoBus must restrict access to data on timetables, buses and bus stops to only authorized persons. (employees) may edit, create or delete.
**Verification method** | The success of employee registration in the system is checked. In addition, access to certain parts of the system is tested only for authorized persons (employees). Finally, unauthorized access to parts of the system is simulated to check security, and it is checked whether appropriate security measures have been applied.
**Priority [1-5]** | 1
**Source** | User requirements document

**Identificator** | **FZ-2**
-- | --
**Claim**| The system will enable a detailed display of information about the selected train schedule.
**Explanation** | TestoBus must provide users with clear and accurate information about the availability of public transport in the city of Varaždin. This functionality is essential to facilitate public transport travel planning for users, including residents, visitors and tourists. (employees) may edit, create or delete.
**Verification method** | The user opens the system, goes to the option related to train schedules and selects the desired line or route of public transport. When selecting a route, he receives accurate information about the timetables for the selected line, including the time of departure, arrival, stops and possible changes in the schedule. The timetables that are currently in operation and meet the user's requirements are displayed.
**Priority [1-5]** | 2
**Source** | User requirements document

**Identificator** | **FZ-3**
-- | --
**Claim**| The system will enable the current location of the bus to be displayed via the GPS system.
**Explanation** | TestoBus must restrict access to data on timetables, buses and bus stops so that only authorized persons (employees) may edit, create or delete them.
**Način provjere** | In order for bus stations to have information about the location of the bus, it is necessary to track the location and calculate the time required for the bus to arrive at a certain station. This functionality plays a key role in improving the user experience of public transport users and enables them to plan their trips more easily.
**Priority [1-5]** | 4
**Source** | User requirements document

**Identificator** | **FZ-4**
-- | --
**Claim**| The system will enable the management of information about the train schedule.
**Explanation** | Changes in timetables are expected in the future. These changes can be the introduction of a new timetable, the change or construction of bus stations, the complete abolition of bus routes... It is necessary to provide the possibility of editing information about the timetables of city transport. This functionality is essential for maintaining up-to-date and accurate information about the timetable, which ensures the reliability and usefulness of the system for end users.
**Verification method** | It is necessary to check the possibility of adding new, updating or complete timetables through the system. The capability should result in successful authentication and feedback that the process was successfully completed. In case the data is entered incorrectly, feedback is required with instructions that the data is not well written.
**Priority [1-5]** | 1
**Source** | User requirements document

**Identificator** | **FZ-5**
-- | --
**Claim**| The system will enable the display of defined data in the system.
**Explanation** | Employees should have a display of defined data and insight into the information entered or stored in the system. This functionality is essential for users (employees) who need access to relevant data in order to make informed decisions or carry out tasks.
**Verification method** | After entering the timetable and information into the system, all entered information should be permanently recorded and visible. It is necessary to secure the information so that there is no leakage of data.
**Priority [1-5]** | 1
**Source** | User requirements document

**Identificator** | **FZ-6**
-- | --
**Claim**| The system will enable a structured printout of general information about the train schedule.
**Explanation** | TestoBus would provide users with a convenient way to obtain relevant timetable information. This functionality is important because it allows users to have access to ride schedule information even when they do not have access to digital devices or the Internet.
**Verification method** | Physical printing of data on paper. It is necessary to check the structure of the printed paper so that the information is readable. Detailed data analysis to verify the overall accuracy of the information. Print formats are checked to ensure that they are adapted to the standards and preferences of users, and tested on different types of printers and paper to ensure that they are suitable for different devices and printing conditions.
**Priority [1-5]** | 3
**Source** | User requirements document

**Identificator** | **FZ-7**
-- | --
**Claim**| The system will enable the purchase of a bus ticket at a kiosk.
**Explanation** | Enabling the purchase of a bus ticket at a kiosk means that users can buy tickets outside the bus, at certain points of sale such as kiosks, newsagents or automated vending machines. This functionality provides users with greater flexibility and convenience, as it allows them to purchase tickets before traveling or at locations where there may not be an on-board purchase option.
**Verification method** | Users go to buy bus tickets at the point of sale on the print. The functionality of buying tickets is checked, including selecting the desired ticket, paying and issuing the ticket. Additionally, point of sale integration needs to be analyzed to ensure transactions are secure and reliable.
**Priority [1-5]** | 2
**Source** | User requirements document

**Identificator** | **FZ-8**
-- | --
**Claim**| The system will be able to determine the current number of passengers in the bus for each bus.
**Explanation** | TestoBus will have insight into the exact number of passengers on the bus through the ticket scanning device on the bus and will enable the display of statistical data on the current number of passengers on the bus. This functionality is important because it allows real-time bus load data to be collected, which can be useful for adjusting timetables, resource planning and improving the user experience.
**Verification method** | It is necessary to check the amount of cards that the system can track before its capacities are filled and the system becomes unstable. The ability of the system to properly process large amounts of passenger data in real time is tested.
**Priority [1-5]** | 4
**Source** | User requirements document

### 3.1. Apportioning of requirements

n the initial version of the software, only the requests with the highest priority (1 and 2) will be implemented. This includes:
* **FZ-1** – The system will enable employee registration.
* **FZ-2** – The system will enable the display of vehicles in the fleet and the timetables they drive.
* **FZ-4** – The system will enable the management of timetable information.
* **FZ-5** – The system will enable the display of defined data in the system.
* **FZ-7** – The system will enable the purchase of a printed bus ticket.

In subsequent versions, the implementation of other requirements is planned:
* **FZ-3** – The system will enable displaying the current location of the bus via the GPS system.
* **FZ-6** – The system will enable structured printing of general information about the train schedule.
* **FZ-8** – The system will be able to determine the current number of passengers in the bus for each bus.

## 4. NON-FUNCTIONAL REQUIREMENTS

### 4.1. Software layout

**NFZ-1** – The system will interact with the user via a graphical interface.
<br>
**NFZ-2** – The system will consist of an aesthetically attractive, but at the same time simple and readable interface.
<br>
**NFZ-3** – System colors are moderate and not too striking, in order to avoid distracting the user and facilitate focusing on essential information.
<br>
**NFZ-4** - Fonts should be clear and easy to read even at smaller sizes to ensure better readability on different devices and screens. 

### 4.2. Usability of software
**NFZ-5** – The system will have a structured mechanism for checking the entered information and will return an error when incorrect information is entered.
<br>
**NFZ-6** – Light navigation system through various functionalities without the need for long-term training.
<br>
**NFZ-7** - Multilingual localization to ensure wider accessibility and understanding among users of different language groups.

### 4.3. Software performance
**NFZ-8** - The system will be accessible to users 24 hours a day, 7 days a week, 365 days a year, ensuring continuous access to information about the timetable, bus locations and other relevant data.
<br>
**NFZ-9** - The system will ensure fast processing of bus location requests, providing accurate information on the current location of the bus with an accuracy of at least 10 meters.
<br>
**NFZ-10** – The system will enable the simultaneous use of a minimum of 100 users without loss of performance or delay in displaying information.

### 4.4. Software execution and environment
**NFZ-11** - The system will be adapted to work in different physical environments such as bus stops, printers and devices.
<br>
**NFZ-12** - The system will have minimal hardware resource requirements to ensure smooth performance even on older computers.
<br>
**NFZ-13** – The system should work on computers with Windows 10 or a newer operating system installed.
<br>
**NFZ-14** - The system will be compatible with other software applications used in urban transport, if they exist.

### 4.5. Security and privacy
**NFZ-15** – The system allows only employees to edit, delete or add information about timetables.
<br>
**NFZ-16** - The system will comply with the relevant legislative and regulatory framework for the protection of data privacy, including the General Data Protection Regulation (GDPR) or similar regulations.
<br>
**NFZ-17** - The system will monitor and record all user activities and have insight into the information entered by each user.

## 5. SCREEN SKETCHES

**Figure 1.** Presentation of FZ 1 - The system will enable the registration of employees:
<br>
[![View FZ-1 - The system will enable employee registration](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Login.png)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Login.png)

**Figure 2.** Display of FZ 2 - The system will enable a detailed display of information about the selected timetable:
<br>
[![Display FZ 2 - The system will enable detailed display of information about the selected timetable](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_VozniRed.png)](https:/ /github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_VozniRed.png)

**Figure 3.** Display of FZ 3 - The system will enable the display of the current location of the bus via the GPS system:
<br>
[![Display FZ-3 - The system will enable displaying the current location of the bus via the GPS system](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Tracking.png)](https: //github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Tracking.png)

**Figure 4.** Display of FZ 4 - The system will enable by managing information about the train schedule:
<br>
[![Display FZ 4 - The system will enable the management of timetable information](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Uredivanje.png)](https://github .com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Uredivanje.png)

**Figure 5.** Display of FZ 5 - The system will enable the display of defined timetables and buses in the system:
<br>
[![Display FZ 5 - The system will enable the display of defined timetables and buses in the system](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_PrikazPodataka.png)](https: //github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_PrikazPodataka.png)

**Figure 6.** Display of FZ 6 - The system will enable a structured printout of general information about the timetable:
<br>
[![View FZ 6 - The system will enable structured printing of general information about the timetable](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Ispis.png)](https:/ /github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Ispis.png)

**Figure 7.** Display of FZ 7 - The system will enable the purchase of a bus ticket digitally:
<br>
[![Display FZ 7 - The system will enable the purchase of a bus ticket digitally](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_KupnjaKarte.png)](https://github. com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_KupnjaKarte.png)

**Figure 8.** Display FZ 8 - The system will be able to determine the current number of passengers in the bus for each bus:
<br>
[![Display FZ 8 - The system will be able to determine the current number of passengers in the bus for each bus](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_BrojPutnika.png)](https ://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_BrojPutnika.png)

**Figure 9.** Employee wireframe view for the TestoBus system:
[![Employee Wireframe view for TestoBus system](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Wireframe.png)](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Wireframe.png) -zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_Wireframe.png)

**Figure 10.** Wireframe view of the user for the TestoBus system:
[![User wireframe view for the TestoBus system:](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_WireframeKorisnik.png)](https://github.com/foivz/ pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_WireframeKorisnik.png)
**Slika 10.** Wireframe prikaz korisnika za TestoBus sustav:
[![Wireframe prikaz korisnika za TestoBus sustav:](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_WireframeKorisnik.png)](https://github.com/foivz/pi2024-zadace-nrastija22foi/blob/056fdbf81ef02f9cfe21980b20e3a8c440ec884c/Documentation/TestoBus_WireframeKorisnik.png)