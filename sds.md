 # SDS - Software Design Specification
This Document is a documentation and its main goal is to give us a little " peek " to our system,it will demonstrate us  the functionality of our app,how the app answers on the costumer's requirements  ,and how the app deals with the varies edge cases that were derived from the SRS Document,
## Document Goals

### Main Product Features
  * SERVER-at this point of the project we are holding two options 
    1) we will build a server that will hold and manage all request from user,
    2)we will be based on the existing server in assumption that the server's platform is familiar to our course materiel.
 *WEB-APP-we will build a web-app that will be based on AJ???
 *CREATING USERS 


* permissions -we will have several permissions to our DB.
 Manager -access to all DB.
 Coordinator-access to only his own program information.such as his own photos,shared activities folders,feedback from his program,and sending& receiving massages to the manager,to the "mission list" ,and access  the "approval" system.
tutor-access to  feedback system,and the "reporting Hours" systems.and access the "approval" system.
Educand-access to the feedback system,and access to the "approval" system.
Guest-access to the feedback system.



* massages system -as requested from the client we will build a "massage system"  for the users to have the ability to send &recieve masseges from the maneger to coordinator .therefore the manager and the coordinator will recieve an alert for every "new" massage .

* photos platform-The coordinator may upload&view to the server pictures from the varies activities .


* production of reports-as required from the client we will provide  a  "production of reports " system for the manager,  
* shared activities folders-the coordinator will be able to upload activities to the "activity system". 
* mission list -we will provide a "mission list " system that will give the manager the option to add mission for the coordinator to do and will allow the coordinator to receive an alert when new mission added, view the mission and mark when done ,therefore the manager will be able to view when marked/unmarked mission list. 

* feedback system-after each activity the user will be able to fill in a feedback.that will go to the manager.


* certification system-the web-app is intended for the magnager ,tutors ,educand's to logg in to the system ,
( as they recive user name and password from the staff) the system will recieve the username and password and will recognize which type of user they are and will provide the correct system.



 * Database -we will provide the user an ability to update&store data to the DB,moreover we will provide certain users     access to specific information from the DB that is relevant for him.



 

## UML Diagrams

### Deployment Diagrams

### CRC Cards & Class Diagrams
<img src="https://github.com/einavshazo/Amigos/blob/master/ClassDiagram1.jpg"
alt="Deployment diagram" width="500" height="500">
### Behaviour : Sequence and/or State Diagrams

### Persistence

### Non-functional Requirements

### Initial Test Plan

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]