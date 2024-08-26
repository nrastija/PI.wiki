## 2. Design specification of the software product for TestoBus - the urban passenger transport management system

### 2.1 Description of the use case

**Figure 1.** Diagram of use cases of all identified functional requirements:
<br>
[![Use case diagram of all identified functional requirements](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Use%20Case%20-%20svi%20FZ.jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Use%20Case%20-%20svi%20FZ.jpg)

<div align="justify"> The use case diagram provides an overview of all the functionalities of the public transport management system in Varaždin. This diagram identifies the various user roles and their interactions with the system, covering all the functional requirements defined for the system. The main user roles included are passengers, employees, and their activities and interactions with the system are described in detail below. Passengers contain requests such as searching timetables, viewing timetable information, buying tickets, tracking arrivals and departures by vehicle, receiving information about timetable changes, printing timetable information. On the other hand, employees require the ability to manage timetables, efficiently edit defined information in the system, quality and efficient communication, monitoring statistics and analytics related to system use and system security. From the functional requirements visible in Figure 1, I chose two functional requirements that I elaborated in detail in the rest of this document, namely: <b>FZ-4: Management of timetable information</b> and <b>FZ-6: Structured printout of general information about the timetable.</b> The first functional request refers to employees who need this functionality, while the second functional request is based on clients, i.e. passengers of Varaždin public transport.</div>

### 2.2 Use case specification (UC1) for FZ-4: The system will enable the management of timetable information.

#### 2.2.1 Detail of the use case specifications for UC1

<div align="center">

| **NAME**                     | **DESCRIPTION**                                                                                     |
|------------------------------|-----------------------------------------------------------------------------------------------------|
| **Name**                     | Enable management of train schedule information.                                                    |
| **Short description**        | Employees have the option of entering a new timetable into the system and editing or deleting an existing timetable defined in the system. |
| **Participants**             | Employee.                                                                                          |
| **Triggers**                 | The employee accesses the form for entering the timetable / editing the existing timetable or presses the button to delete the timetable. |
| **Prerequisite**             | The employee is logged into the application. The session has not timed out. There is already a defined timetable (to be updated or deleted). |
| **System state after successful execution** | A new timetable has been defined in the system or an existing timetable has been updated or an existing timetable has been deleted. |
| **Exceptions**               | Not applicable.                                                                                   |
| **State of the system after an exception occurs** | Not applicable.                                                                                   |
| **Standard Process**         | (1) The employee logs into the system.<br> (2) The employee goes to the schedule interface.<br> (3) The employee goes to enter a new schedule or selects an existing schedule.<br> (4) System checks whether the session has expired.<br> (5) The employee enters information for a new or existing timetable, or deletes it.<br> (6) The employee confirms the changes.<br> (7) The system stores all changes that were made by the employee.<br> (8) The system returns to the timetable interface. |
| **Alternative Process**      | A<br> (1-4) Same as standard process.<br> (5) Selected format does not exist or cannot be printed, returning to timetable interface. |
</div>

#### 2.2.2 Sketches of screens included in UC1

**Figure 2.** Sketch of the display of all defined timetables:
<br>
[![Display FZ 5 - The system will enable the display of defined timetables and buses in the system](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_PrikazPodataka.png)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_PrikazPodataka.png)

**Figure 3.** Sketch of creating a new timetable / updating an existing timetable / deleting an existing timetable:
<br>
[![Display FZ 4 - The system will enable the management of timetable information](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Uredivanje.png)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Uredivanje.png)

#### 2.2.3 UC1 sequence diagram

**Figure 4.** Sequence diagram for UC1:
<br>
[![Sequence diagram for UC1](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20slijeda%20(FZ-4).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20slijeda%20(FZ-4).jpg)

<div align="justify"> The sequence diagram for this functional request contains 7 objects in the sequence process: User (actor), Interface of Train Queues (lifeline), Repository of all requests (Control lifeline), Session (Control lifeline), Request (Control lifeline) and Base access layer (Boundary lifeline). This diagram branches into three parts that depend on the user's activity. Three possible branching parts are: entering a new timetable, updating an existing timetable and deleting an existing timetable. In the next part, we will describe the sequence for all three processes: </div>
<h4><b>1. Entering a new timetable</b></h4>
<div align="justify">The first part of the diagram refers to entering a new timetable. This part contains three alt fragments: the largest includes the entry of a new schedule, the second largest is the validation of the current session, and the smallest fragment is the check of the entry of information about the new train schedule. By pressing the "Enter" button, the employee enters this part of the sequence diagram. The status of the session is checked, and if it is determined that the session has expired, the employee is taken to the login screen. Otherwise, a connection to the database is established and a new request is created. After creating a new request, we come to the fragment of checking the validity of the entered information. In case it is established that the information is not valid, feedback is sent to the employee who corrects the wrongly entered information. Then the check is done once more and it is checked whether the corrected information is correct (we think it is). Then the request is written into the data buffer and the connection to the database is completed. Finally, a new timetable is entered and feedback is returned to the employee that the new timetable has been successfully entered. </div>
<h4><b>2. Updating the existing timetable</b></h4>
<div align="justify">The second part of the diagram refers to the update of the already existing new timetable. This part also contains three alt fragments as three parts of the sequence diagram: the largest one involves updating the existing timetable, the middle one is validating the current session, and the smallest one is checking for updated information. If the employee decides to edit the existing timetable, the situation is quite similar to that of entering a new timetable, with minor changes. The connection with the database is also established, the accuracy of the information is checked, and if it is found to be correct, we save a new version of the updated timetable in the database. Feedback is returned to the employee that the timetable has been successfully updated. </div>
<h4><b>3. Deleting the timetable</b></h4>
<div align="justify">The last part of this diagram involves deleting the timetable. This part differs from the previous two because we only have two alt fragments as part of the sequence diagram. The larger alt fragment means deleting the existing timetable, while the smaller alt fragment means checking the validity of the session. In this step, we do not have a fragment to check the entered information, because the employee does not enter any information, but only deletes the existing timetable. The state of the session is checked, a connection to the database is established, and finally the timetable is deleted and the user receives feedback.</div>

#### 2.2.4 UC1 activity diagram

**Figure 5.** Activity diagram for UC1:
<br>
[![Activity diagram for UC1](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20aktivnosti%201%20(FZ-4).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20aktivnosti%201%20(FZ-4).jpg)

<div align="justify"> The first step in timetable management is to enter new timetable information. The user, who can be any employee or administrator, accesses the main menu of the application where he selects the "Vehicle Management" option. After that, the user selects the option "Enter new timetable", which triggers the display of the form for entering new data. In this form, the user enters all relevant information about the train, such as the line, date, time of departure and arrival. The system then checks the validity of the entered data and, if it is correct, saves it to the database. After a successful entry, the user is shown a message about the successful entry, and he can decide whether to enter another new timetable or return to the main menu.
After the rides have been entered into the system, there may be a need to update existing data. The user accesses the main menu of the application and selects the option "Manage vehicles" and "Update existing timetable". The system displays a list of all existing timetables, where the user selects the timetable he wants to update. After selection, the system displays a form for updating the timetable, in which the user can change the necessary information. After making changes, the system validates the data and updates it in the database if it is correct. The user is then presented with a successful update message, and can decide whether to update another timetable or return to the main menu.
In some situations, it may be necessary to delete the existing timetable from the system. The user accesses the main menu of the application and selects the option "Manage vehicles" and "Delete existing timetable". After that, the system displays a list of all existing timetables, where the user selects the timetable he wants to delete. After selection, the system displays a deletion confirmation, which the user confirms. The system then deletes the timetable from the database and displays a message about the successful deletion. The user can decide whether to delete another timetable or return to the main menu. </div>
<br /> <br />
<div align="justify"> The timetable management activity diagram provides users with clearly defined steps to enter, update and delete timetables in the system. This process enables efficient timetable management and improves the user experience in using the public transport management system. By continuously monitoring and improving these processes, it is possible to ensure the smooth and efficient functioning of the timetable management system. </div>

#### 2.2.5 UC1 class diagram

**Figure 6.** Class diagram for UC1:
<br>
[![Class diagram for UC1](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20klasa%201%20(FZ-4).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20klasa%201%20(FZ-4).jpg)

# classesUC1
The functionality for managing timetable information consists of the following classes:

<ul>
<li><b>Request</b>: stores information about user requests, including time and description of changes.</li>
<li><b>Applicant</b>: record of the person who is the division of the individual request.</li>
<li><b>Timetable</b>: represents an individual timetable with information about the name of the line, departure point, destination, time of departure and arrival, and connected stations and vehicles.</li>
<li><b>Station</b>: represents a station on the vehicle's route, with information about the name, address and number of lines passing through it.</li>
<li><b>Vehicle</b>: represents the vehicle assigned to the line, with information on type, registration number and passenger capacity.</li>
<li><b>Employee</b>: represents the employee who uses the system to manage the timetable data.</li>
<li><b>Session</b>: Stores information about the user's current session, including login and logout times.</li>
<li><b>Timetable Form</b>: used to enter, update and delete information about the timetable.</li>
<li><b>Database Access Layer</b>: enables the system to communicate with the database for storing and retrieving timetable data.</li>
</ul>

<div align="justify"> The classes connected by weak aggregation are the following: Request->RequestRepository, ScheduleForm->RequestRepository, Requester->ScheduleForm, Session->ScheduleForm, DatabaseAccessLayer->Schedule, Station->Schedule, Vehicle->Schedule. This type of connection indicates that the class representing the "whole" does not fully own the objects of the class representing the "part". In other words, the "parts" have a life cycle independent of the "whole". In this case, the classes before the arrow are parts and belong to wholes, and those are the classes to the right of the arrows. The strongly related classes are as follows: Request Repository->Train Queue. This connection type indicates that the RequestRepository class cannot exist without the TrainQueue class. Indicates that the vehicle repository contains a collection of vehicles. A vehicle cannot exist without the vehicle repository it belongs to. This means that it must be stored in the vehicle repository in order to exist in the system. </div>

### 2.3 Use case specification (UC2) for FZ-6: The system will enable structured printing of general information about the timetable.

#### 2.3.1 Detail of the use case specifications for UC2

<div align="center">

| **NAME**                     | **DESCRIPTION**                                                                                         |
|------------------------------|---------------------------------------------------------------------------------------------------------|
| **Name**                     | Enable structured printing of general information about the train schedule.                            |
| **Short description**        | Users have the option of structured printout of train schedule information using a printer.             |
| **Participants**             | User.                                                                                                  |
| **Triggers**                 | The user accesses the timetable interface, selects the timetable, and presses the "Print" button.        |
| **Prerequisite**             | There is already a defined timetable.<br> The selected print format is valid.                           |
| **System state after successful execution** | The user receives a physical printout of the timetable and all the information about it.              |
| **Exceptions**               | Not applicable.                                                                                       |
| **State of the system after an exception occurs** | Not applicable.                                                                                       |
| **Standard Process**         | (1) The user goes to the timetable interface.<br> (2) The user selects the desired timetable.<br> (3) The user presses the "Print" button.<br> (4) The user selects the print format.<br> (5) The system records the request.<br> (6) The system forwards the printing request to the printer.<br> (7) The user receives a physical printout of the timetable. |
| **Alternative Process**      | A<br> (1-4) Same as the standard process.<br> (5) The selected format does not exist or cannot be printed, returning to the timetable interface. |


</div>

#### 2.3.2 Sketches of screens included in UC2

**Figure 2.** Sketch of the display of all defined timetables:
<br>
[![Display FZ 5 - The system will enable the display of defined timetables and buses in the system](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_PrikazPodataka.png)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_PrikazPodataka.png)

**Figure 7.** Sketch of a structured printout of general information about the timetable:
<br>
[![View FZ 6 - The system will enable structured printing of general information about the timetable](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Ispis.png)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/TestoBus_Ispis.png)

#### 2.3.3 UC2 sequence diagram

**Figure 8.** Sequence diagram for UC2:
<br>
[![Sequence diagram for UC2](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20Slijeda%202%20(FZ-6).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20Slijeda%202%20(FZ-6).jpg)

<div align="justify"> The sequence diagram for printing data contains 5 objects: User (actor), Interface of Train Queues (lifeline), Repository of all requests (Control lifeline), Request (Control lifeline) and Base access layer (Boundary lifeline). The diagram also consists of two alt fragments. One alt fragment represents the part for the entire timetable printout, while the other represents the part for confirming or rejecting the printout. The user finds the timetable he wants to print and presses the print button. After that, his username is fetched in the repository and a connection with the database is established. Based on the username, a new request is created and the user is asked to enter the print format. After entering the format, we branch into two possible sequences: the first sequence is the case that the format is invalid. In this case, it returns to the home screen and rejects printing. In the second sequence, the format matches and the printout is confirmed. The request is entered into the database and repository, and a physical printout is executed on paper.</div>
<br>
The sequence diagram shows the steps performed to generate a structured printout report of general timetable information:
<br>

<ul>
<b>User:</b>
<li>Initiates a request to print general timetable information.</li>
<li>Selects the print format (eg PDF, CSV, HTML / A4, A2, B3).</li>
<li>Receives and reviews a report with general information about the train schedule.</li>
</ul>
<ul>
<b>Database access layer:</b>
<li>Receives a print request from the user.</li>
<li>Retrieves relevant timetable information from the database based on selected criteria.</li>
<li>Passes the timetable data to the reporting layer.</li>
</ul>
<ul>
<b>Report generation layer:</b>
<li>Receives timetable information from the database access layer.</li>
<li>Checks the accuracy of the format and accepts/rejects printing based on it.</li>
<li>Generates a report in the selected format (eg PDF, CSV, HTML).</li>
<li>Sends the report to the printer.</li>
</ul>

#### 2.3.4 UC2 activity diagram

**Figure 9.** Activity diagram for UC2:
<br>
[![Activity diagram for UC2](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20aktivnosti%202%20(FZ-6).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20aktivnosti%202%20(FZ-6).jpg)

<div align="justify"> Functionality sequence diagram "Structured printout of general timetable information" provides a detailed insight into the process of generating the timetable report. The user initiates a request to print information about the train schedule and selects the desired print format, such as PDF, CSV, HTML or A4, A3, B3... paper formats. Optionally, the user can enter additional search criteria to narrow the scope of the generated report, such as line, date, or time range. After the user enters a request, the system receives that request and forwards it to the database access layer. The database access layer retrieves relevant timetable information from the database based on selected search criteria. Before the report generation layer creates a new report, it is checked whether the format matches one of the offered ones. If the format does not match the one offered, it returns the user to the initial screen and rejects printing. If the format matches and can be printed, the report generation layer receives the timetable data from the database access layer and generates the report in the selected format. Finally, the generated report is returned to the user who receives and reviews it. The system efficiently processes the user's request, extracts relevant information from the database and generates a report in the selected format. This functionality allows users to quickly and precisely get the necessary information about the timetable, which contributes to the efficient management of public transport. </div>

#### 2.3.5 UC2 class diagram

**Figure 10.** Class diagram for UC2:
<br>
[![Class Diagram for UC2](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20klasa%202%20(FZ-6).jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Dijagram%20klasa%202%20(FZ-6).jpg)

# classesUC2
The functionality for managing timetable information consists of the following classes:

<ul>
<li> <b>Request</b> : stores information about user requests, including time and description of changes.</li>
<li> <b>Applicant</b> : record of the person who is the division of the individual request.</li>
<li> <b>Timetable</b> : represents an individual timetable with information about the name of the line, departure point, destination, departure and arrival times, and connected stations and vehicles.</li>
<li> <b>Station</b> : represents a station on the vehicle's route, with information about the name, address and number of lines passing through it.</li>
<li> <b>Vehicle</b> : represents the vehicle assigned to the line, with information on type, registration number and passenger capacity.</li>
<li> <b>Database Access Layer</b> : enables the system to communicate with the database for storing and retrieving timetable data.</li>
<li> <b>RequestRepository</b> : a repository containing all client print requests recorded in the system.</li>
<li> <b>Print</b> : enables printing on the printer based on the attached format.</li>
</ul>

<div align="justify"> The classes connected by weak aggregation are: Request->RequestRepository, RequestRepository->RequestRepository, DatabaseAccess Layer->TrainQueue, Station->TrainQueue, Vehicle->TrainQueue, Print->RequestRepository, Print->RequestRepository. The classes connected by strong aggregation are the following: RequestRepository->TrainQueue, which means that RequestRepository cannot exist without the TrainQueue class. </div>

<div align="justify"> </div>

### 2.4 Complete class diagram

**Figure 11.** Complete class diagram:
<br>
[![Complete class diagram](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Kompletan%20dijagram%20klasa.jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/Kompletan%20dijagram%20klasa.jpg)

<div align="justify"> The complete class diagram contains a combination of classes for UC1 and UC2 that do not need to be defined and described again because they are already described in the following parts: </div>

<b>[Detailed description of classes for UC1](#classesUC1)</b><br>
<b>[Detailed description of classes for UC2](#classesUC2)</b>


### 2.5 Complete data model (ERA diagram)

**Figure 12.** ERA diagram:
<br>
[![Complete class diagram for UC1 and UC2](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/ERA%20dijagram.jpg)](https://github.com/nrastija/PI/blob/1228627fdef31a45d0e529154a8951bc1ec98813/Documentation/ERA%20dijagram.jpg)

<div align="justify"> The ERA diagram is defined by a total of nine tables and two views. Of the nine listed tables, three were created in response to many-to-many relationships. These are the tables Submitted_request (Applicant->Request), Station_VozniRed (Station->VozniRed) and Vehicle_VozniRed (Vehicle->VozniRed). The Submitted_request view contains entities of the Request Applicant and Request relations, and it serves to give employees insight into all defined requests in the system. The List_of_time_tables view consists of the Station, Vehicle and Time Table relations entities and is used so that employees have insight into the defined time tables (data) in the system. The request table contains the foreign keys of the Requestor and Timetable tables, because the requester can send multiple requests, and a number of requests can also be made to the same train schedule. The employee is linked with the Applicant in a 1:1 relationship, because the employee is registered in the system as one applicant and receives a permanent ID when he submits a request for the first time.</div>
