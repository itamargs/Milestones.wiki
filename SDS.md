# SDS - Software Design Specification

## Introduction Document Goals
* The purpose for this Document is to have a view of the architecture of our system.
* In this Document will show (using uml diagrams) each component of the system and there interaction.
* this Document is for internal use of the team. 
* [SRS](https://github.com/itamargs/Milestones/blob/master/srs.pdf) on which we design our system.
* In Summary will show uml diagrams of each part of the system and how each part ar connected and interact with each other.

page index:

- 1.) Deployment Diagrams:
The Uml modeling describe the physical components that are designed for our application and the type of interfaces between them.
- 2.) CRC Cards & Class/Object Diagrams:
Design "Chart" with 4 "CRC Cards" for the main classes in our app, a list of responsibilities and their relationships and also UML diagram describing the main relationships between the departments.
- 3.) Sequence Diagrams:
Describes the interaction between the different parts of the system it will help us understand the functionality of the system.
- 4.) Persistence
Design of the database: Create Tables of data retention tables and write Queries in sql to manage the data
- 5.) Non-functional Requirements
Describe how the system design meets the non-functional requirements.
- 6.) Risk Management
Describe the risks we face in developing the application.
- 7.) Security
Describe how to secure our app.
- 8.) Initial Test Plan (optional)
Develop user documentation in Wiki
- 9.) Wireframes
Describe what characteristics of the system are planned to be tested and why it is sufficient. Describe how these tests will be performed.
### Main Product Features & Capabilities
|   | Feature              | Risk   | Description                                     |
|---|:--------------------:|:------:|-------------------------------------------------|
| 1 | UserCreation         | Low    | Admin Create New User Ticket                    | 
| 2 | Upload PayCheack img | High   | User can Upload his PayCheack img for later use |
| 3 | progression Track      | Medium | Give the user and Admin the ability to track there total hours progress |
| 4 | bitoah-laomy form generate | High | will give 'released soldier' users the ability to generate the necessary forms to send to bitoah-laomy| 
| 5 | Msg system | Low | allow the Admin to send individual/global msg to the users|
## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagram
The following diagram contains the physical components that are used in the application and the type of interfaces between them.

- The user is a student or soldier.
- The browser is for the user (to use the application).
- The client side is implemented by angular 2.
- The server side is implemented by json.
- The DB contains the code, SQL tables and any new project or comment, added by the users.

![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/DeploymentDiagram1.jpg)

### Class Diagrams
- The main components of the application are users and hour system.
- The main classes of the application are Admin , users and the hour system .
- The following class diagram contains the attributes and methods of the classes and the shows the relations between the different classes.

![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/classDiagram.jpg)

### Sequence Diagram
- The following sequence diagrams show the interaction between different parts of the system while performing some functionalities.
- The following diagram shows the interaction between the user, the login screen and the DB, while performing login/logout.

![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/SequenceDiagram1.jpg)

### CRC Diagram
- The following CRC cards contain the main classes of the application: Admin, Student ,Soldier, hours system message system  and documents system.

![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/CRC%20diagram.jpg)

### DataBase Diagram / Persistence
![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/DB-Diagram.JPG)

## Risk Management

|  | **Risk** | **Pre measurs** | **What if** | **Severity** | **Probability** | **Total risk** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Lack of knowledge about the programming language which could cause a delay in the project schedule. | separating the assignments so each member will know the extra knowledge needed for his part in the application.| schedule extra time for learning or check option for alternative solution | 3 | 3 | 9 |
| 2 | failure in design which cause unexpected result and extra code corrections later | careful planning in the design stage. no code writing before final design. | solve the error with less effort impossible. Finding Better solution if extra time later | 3 | 2 | 6 |
| 3 | Lack of communication between team members. | Scheduling mutual team working time each week will add extra value over the "electronic" communication. | Schedule timeframe outside the regular meetings every now and then | 2 | 2 | 4 |
| 4 | Product not meets client requirements. | Scheduling monthly (or every 3 weeks) update time with the client in addition to the initial meeting. | scheduling special meeting with the client for examing whats the most important features he must have. And update the project schedule | 3 | 1 | 3 |
| 5 | Sudden growth in requirements (Incorrect assessment of the difficulty to meets requirements) | anticipating the worst-case and heaviest-use scenarios in the designing stage. | Write the basic code for the app to meets requirement | 3 | 2 | 6 |
| 6 | adding extra features which eventually will make the project last longer than expceted. | don't "getting over the head". add only must have features. | Stop the development of the "unnecessary" features in the moment of discovering them   | 2 | 1 | 2 |
| 7 | Security won't meet the organization standards | implements well known security standards | Advice organization to use dedicated developer company for security propose | 3 | 1 | 3 |
| 8 | EX's projects and docs prevents the team from starting the actual coding | One team member will start the codind and will not praticipate in the Team Ex projects. Thous team member will be updated about the Ex's | --- | 3 | 3 | 9 |


### Non-functional Requirements
* Admin create Users.
* Simple intuitive design.
* Web platform.

### Security
* the system is closed meaning only the Admin can Create new Users.
* the system use Login to enter your personal account.  

### Initial Test Plan
* build a rough data-base(SQL,MangoDB etc) with pre-entered test object(Users, Work_Hours etc) to test the integration with the system(pull request, upload new data, queries).
* after having a skeleton-struct of the web, test uploading USER Documents and running from the server.