# 1. Architecture & Data

## 1.1. Deployment Diagram
![Captura de pantalla 2023-10-21 175653](https://github.com/jacobozj/RooMe_Project/assets/141345035/819c7b87-ca51-4c12-919c-37d126b2ec18)

## 1.2. Component Diagram 
![Captura de pantalla 2023-10-21 181333](https://github.com/jacobozj/RooMe_Project/assets/141345035/f0c70545-386d-40bd-8a8b-a3516aad0a47)

The presented component diagram shows the information architecture of the RooMe system. The diagram is composed of three main elements that relate to each other to model the software structure.

**Packages:** The packages module is implemented with the aim of building a set of various component modules, representing their union for a specific purpose. Within the packages that make up the diagram, you can observe:

- Information register Package: Groups the components related to user registration in RooMe.	
- Room register Package: Groups the components related to room registration in RooMe.
- Reservation System Package: Groups the components related to the room reservation system provided by RooMe.
- Database Server Package: Groups the components related to the database connected to RooMe.

**Components:** The components represent the different modules that make up the core functionality of RooMe, and among these, we can find:

- Login: Entry registration that allows users to access RooMe's functionalities.
- User: A person registered in RooMe who uses the services offered by the website.
- Client: A user who enters RooMe with the intention of finding a room to rent.
- Host: A user who lists rooms on RooMe with the intention of renting their property to different clients.
- Room: A room listed on RooMe.
- Reservation: The exclusive assignment of a room offered by a host to a client.
- Payment: The process by which the client confirms their reservation by depositing money with the host.
- Database: A program that stores all the data for RooMe. All components are related to the database because they send information to be stored here.

**Interfaces:** They are used to represent communication between components through the sending and receiving of information. The presented interfaces are:

- Login Information: An interface representing information sent from the user to RooMe's login component.
- Host ID: An interface representing information sent from the host to RooMe's room management component.
- Client ID: An interface representing information sent from the client to RooMe's reservation component.
- Reservation ID: An interface representing information sent from the reservation component to RooMe's payment component.
- User ID: An interface representing information sent from the user to RooMe's host and client components.
- Room ID: An interface representing information sent from the room management component to RooMe's reservation component.

The grouping of components into packages and their connection through various interfaces allows a clear modeling of the software structure of the RooMe system.


## 1.3. Data Model
![RELATIONAL DATABASE DIAGRAM](https://github.com/jacobozj/RooMe_Project/assets/141345035/d2876f6a-55ed-46a5-96a0-bdd1d3e01e01)

Within the relational database diagram, the following tables can be observed:

**User:** Stores information about RooMe user’s registration. This table is composed of the following data:
* ID: User identifier
* Username: User's RooMe username
* First_name: User's real first name
* Last_name: User's real last name
* Mail: User's email address
* Password: Password for accessing RooMe

**Client:** Stores information about RooMe client’s registration. This table is composed of the following data:
* User_ID: Foreign key that links the client to their respective user information
* Rooms_reserved: Number of rooms reserved by the user
* Reservation_active: Data indicating if there is an active reservation

**Host:** Stores information about RooMe host’s registrations. This table is composed of the following data:
* User_ID: Foreign key that links the host to their respective user information
* Rooms_posted: Number of rooms posted by the host on RooMe

**Reservation:** Stores information about RooMe reservations. This table is composed of the following data:
* ID: Reservation identifier
* Start: Reservation start date
* End: Reservation end date
* Room_ID: Foreign key linking the reservation to its respective room information
* Client_User_ID: Foreign key linking the reservation to its respective client information

**Room:** Stores information about RooMe room’s registration. This table is composed of the following data:
* ID: Room identifier
* Description: Room description
* Price: Room price
* Location: Room location
* Reserved: Data indicating if the room is reserved
* Host_User_ID: Foreign key linking the room to its respective host information

## 1.4. Navegation Map
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/d2d7760a-38ef-4ad1-98ef-7df5d177eade)

## 1.5. Class Diagram
![CLASS DIAGRAM](https://github.com/jacobozj/RooMe_Project/assets/141345035/8b69ba03-538d-47c6-af82-309e60f09289)

# 2. Corporate Image
## 2.1. Imagotype
![Captura de pantalla 2023-10-19 212234](https://github.com/jacobozj/RooMe_Project/assets/141345035/dae54b5c-c65a-48e3-a10e-dd3c377cb3ad)

## 2.2. Color palette
![Captura de pantalla 2023-10-21 181907](https://github.com/jacobozj/RooMe_Project/assets/141345035/8dbf2f01-569b-43ff-aaf9-349a8a8d19ea)

## 2.3. Slogan
![Captura de pantalla 2023-10-21 181941](https://github.com/jacobozj/RooMe_Project/assets/141345035/8c7158fb-0f18-486c-aa85-513b48e19128)

## 2.4. Examples
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/ecafc837-ee23-410f-a9c6-f6df4630e8ca)
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/2e730a9b-4d95-4dd3-954f-1c7175fa26de)
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/22a5f268-c645-4c06-b1cd-62092565a097)

# 3. Repository
See the repository [here.](https://github.com/jacobozj/RooMe_Project)

# 4. Video
See the video [here.](https://eafit-my.sharepoint.com/personal/mamartin11_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fmamartin11%5Feafit%5Fedu%5Fco%2FDocuments%2FGrabaciones%2FJACOBO%20y%20SIMON%2D20231019%5F214716%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4)

# 5. Project Management

## 5.1. Backlog
See our backlog [here.](https://github.com/users/jacobozj/projects/2)

## 5.2. Weekly Meetings
* 18/09/23: We corrected the mistakes made in Delivery 2.
* 25/09/23: We planned this sprint by selecting the requirements to be made and assign them to each member of the group. 
* 02/10/23: For this meeting, each member had to advance the requirements that were assigned to them. Each member explained what they did and the other members gave their opinion to improve the functionality of the project.
* 16/10/23: Each member showed the final version of the requirements assigned. The team discussed if what they made for this sprint was the select at begining and all the team agree. So they, started to prepare for the pitch and have all ready for the delivery 3. 

## 5.3. Retrospective
* What should we continue to do (best practices)? We should continue defining task priorities to order the development of RooMe.
* What should we start doing (process improvements)? We should be more organized when making commits, as they encompass many changes, and smaller changes could be committed by various team members.
* What should we stop doing (process problems and bottlenecks)? We should stop starting to develop code without first reviewing the backlog priorities.
