#Software Design Specification

This document serves us as a documentation, and a guideline to the implementation of our product, and supply a snapshot of the intended system from multiple points of view.    
We've taken into account the madeinJLM requirements and designed the system according to it

## Document Goals
* **Data Base** - The Db is an important feature of our product, so we'll work on it after the server is up and running.
* **Web** - Build a simple Web application to show a view of our product.
* **Pull Data from DB** - Pull student information from DB to our product. 
* **Push Data from Server** - Push student updates/information to DB.
* Preparation for the realization of our software
* Realizing preparation clearly code
* Focus on the developments we should think about in advance, before we start coding.
* Help us to split the tasks of the implementation between team members.
* **Verification Engine** - Build an engine to Verify company users.


In this document you will find several diagrams: Deployment diagram, CRC Cards, Class diagram and sequence diagrams.
### Main Product Features & Capabilities

|   *   |**Main ability**  |**Description**             | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|Web application based on a private server using C-panel admin| Unexperienced Web App Programmers|Med|
|2|multiple companies support| Companies Low participation |Low|
|3|smart school Admin Login| Enabling access to smart school admin to create company admins  |High|
|4|Company Admin Login  |Enabling access to admin company to create company users      |High|
|5|Company Users Login  |Enabling access to companies users                            |High|
|6|DB Access            | When needed to push/pull Data                                |Med|
|7|Security             | Access from outside to private information                   |High|
|8|Connection to smart school   |Syncoronization with the client side             |Med|
|9|grade confirmation  |Enable to the main-teacher to confirm student grade          |High|
|10|block confirmed grades |after confirming grade block the option of changing grade        |High|
 

## UML Diagrams
### Deployment Diagrams
user logs in through browser or mobile-browser to server and server connected to data base 
Our DB & Login will be provided by "MySQL DB"

<img src="https://github.com/shoamco/Smart-School-reshit/blob/master/deployment%20diagram.png">



### CRC - Class Diagrams
**represent the object oriented view and classs asssociations of a system.**
<img src="https://github.com/shoamco/Smart-School-reshit/blob/master/classes%20(1).png">
###Sequence Diagrams:
**head-teacher logs in to the application select a class conforms the grades and logs out**
<img src="https://github.com/shoamco/Smart-School-reshit/blob/master/Sequence.png">
###State Chart Diagrams:
**Describes the application in a functional way**
<img src="https://github.com/shoamco/Smart-School-reshit/blob/master/state%20chart.png">

###  Non-functional Requirements
* The login system will provide protections to user's sensitive information.
* The Login system will also allow different Functionality for all kind of users.
* Access admin account through the Smart-Scholl-reshit web site.
* Verification will be by e-mail and password
* The database should be quick
* a simple interface that can be understood quickly
* The system will work with MySQL database

### Risk Management

| * | Risk  | Severity | Probability | Risk prevention | Response |
|---| ----- | -------- | ----------- | --------------- |--------- |    
|1|Dissatisfaction of the costumer  |  2   |    1     |  Working in collaboration with the costumer according to what he needs from the software.      |    Modification until certain level                  |
|2| Invalid user details | 1  | 1  | Strict user authentication  | User will be forced to create a valid user account  | 
|3| Low security level | 2 | 2  | Using AES encripition built in sqlDB | Contact all users and change passwords |
|4| Unstable Web Service | 3 | 2  | Testing our code frequently | Constantly aware, always  |
|5| Lack of space in datastore | 3 | 1  | Market survey | Pay money or be more efficent with our code  |
|6| Lack of time for complete missions | 3 | 3  | Split the work between the members | Ask for extension  |
<hr\>