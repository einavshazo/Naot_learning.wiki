 * SDS - Software Design Specification
This Document is a documentation and its main goal is to give us a little " peek " to our system,it will demonstrate us  the functionality of our app,how the app answers on the costumer's requirements  ,and how the app deals with the varies edge cases that were derived from the SRS Document,
## Document Goals

### Main Product Features
  * SERVER-at this of the project we are holding two options 
    1) We will build a server that will hold and manage all request from user,
    2)We will be based on the existing server in assumption that the server's platform is familiar to our course materiel.
 * WEB-APP-we will build a web-app that will be based on AJ.
 * CREATING USERS 


* Permissions -we will have several permissions to our DB.
 Manager -access to all DB.
 Coordinator-access to only his own program information.such as his own photos,shared activities folders,feedback from his program,and sending& receiving massages to the manager,to the "mission list" ,and access  the "approval" system.
tutor-access to  feedback system,and the "reporting Hours" systems.and access the "approval" system.
Educand-access to the feedback system,and access to the "approval" system.
Guest-access to the feedback system.


### Main Product Features & Capabilities

|   *   |**Main ability**  |**Description**             | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|Massages system |we will build a "massage system"  for the users to have the ability to send &recieve masseges from the maneger to coordinator .therefore the manager and the coordinator will recieve an alert for every "new" massage |Med|
|2|Photos platform|The coordinator may upload&view to the server pictures from the varies activities |Low|
|3| production of reports|as required from the client we will provide  a  "production of reports " system for the manager|High|
|4|Shared activities folders-|the coordinator will be able to upload activities to the "activity system".|High|
|5| Mission list |we will provide a "mission list " system that will give the manager the option to add mission for the coordinator to do and will allow the coordinator to receive an alert when new mission added, view the mission and mark when done ,therefore the manager will be able to view when marked/unmarked mission list.                        |High|
|6|Feedback system| after each activity the user will be able to fill in a feedback.that will go to the manager. |Low|
|7|Linkedin Login| Show Registered students |Low|
|8|Database| we will provide the user an ability to update&store data to the DB,moreover we will provide certain users     access to specific information from the DB that is relevant for him|Med|
|9|Certification system |the web-app is intended for the magnager ,tutors ,educand's to logg in to the syste as they recive user name and password from the staff the system will recieve the username and password and will recognize which type of user they are and will provide the correct system|Med|


## UML Diagrams

### Deployment Diagrams
<img src="https://github.com/einavshazo/Amigos/blob/master/DeploymentDiagram1.jpg"
alt="seqViewAll diagram" width="500" height="500">
### CRC Cards & Class Diagrams 


<img src="https://github.com/einavshazo/Amigos/blob/master/crc.png"
alt="seqViewAll diagram" width="800" height="500">
<img src="https://github.com/einavshazo/Amigos/blob/master/ClassDiagram1.jpg"
alt="seqViewAll diagram" width="800" height="500">
### Behaviour :State Diagrams
<img src="https://github.com/einavshazo/Amigos/blob/master/statechart.jpg"
alt="seqViewAll diagram" width="800" height="500">
### Persistence
* our DataBase will be hold in a server called "DBO".
the photos,the users information,the Feedback will all be stored in the DBO.
 
### Non-functional Requirements
* The login system-our system will recognize by the authentication system which user is which and will connect them to their fitted system.
* Users action-the system will provide for each different user- different actions.
* DataBase- the system will store/update the database for every action that deals with the DB.


### Risk Management

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | unexpected problems with costumer's existing DB | medium | deep understatement of the existing DB and fix when needed|
| 2 | New Technology | Medium | Take an online Mean course<br/> Build Prototype |
| 3 | inexperienced team | Low | use the staff's help and google |
| 4 | user's verity of ages | Medium | make the app friendly and compatible to all different users |
### Initial Test Plan
* Provide user name and a password according to the user's type.
* Prepare Approval system.
* Reporting Hours.
* Feedback system.
* Gallery.
* Missions List.
* Messages system.
* login/logout.
* An interface for each one of the different types of users using this app.

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]