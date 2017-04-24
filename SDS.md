# SDS - Software Design Specification

## Introduction Document Goals
* The purpose for this Document is to have a view of the architecture of our system.
* In this Document will show (using uml diagrams) each component of the system and there interaction.
* this Document is for internal use of the team. 
* [SRS](https://github.com/itamargs/Milestones/blob/master/srs.pdf) on which we design our system.
* In Summary will show uml diagrams of each part of the system and how each part ar connected and interact with each other.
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

### Class Diagrams
![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/classDiagram.jpg)

### Sequence Diagrams
![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/SequenceDiagram1.jpg)

### DataBase Diagram / Persistence
![alt text](https://github.com/itamargs/Milestones/blob/master/diagrams/DB-Diagram.JPG)

## Risk Management



### Non-functional Requirements
* Admin create Users.
* Simple intuitive design.
* Web platform.

#### Security
* the system is closed meaning only the Admin can Create new Users.
* the system use Login to enter your personal account.  

### Initial Test Plan
* build a rough data-base with pre-entered test object to test the integration with the system.
* after having a skeleton-struct of the web, test uploading and running from the server.