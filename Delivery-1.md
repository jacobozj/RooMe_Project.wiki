# 1. Introduction 
## 1.1. Purpose
RooMe is a website designed to make it easier for college students to find a place where they can stay for a specific period at a good price. RooMe aims to enhance the quality of life and the university experience of its users by offering various services ranging from room rentals to tourist recommendations.

## 1.2. Scope
Is a service for students who have to look for the need of a room. It is called RoomMe and is a website that will allow the students to rent a room in the city. Unlike this is only for students at the university allowing them to live during their career, our service helps to improve the students’ quality of life.

## 1.3. Product overview
### 1.3.1. Product perspective
* System Interfaces: The website operates on different browsers.
* User Interface: The website provides intuitive GUI menus, buttons, search filters, containers, enabling easy usability.
* Hardware interfaces: Does not apply to this project.
* Software Interfaces: The website allows integration with a payment center and the connection to the Google Maps API for visualizing locations on the map.
* Communication interfaces: Does not apply to this project.
* Memory: Does not apply to this project.
* Operations: Does not apply to this project.
* Site adaptation requirements: Does not apply to this project.

### 1.3.2. Product functions
**Capabilites:** 
* Allows creating users: Allows registering on the platform by providing basic information, such as name, city, phone number, and email.
* Allows creating posts: Enables importing images and adding information.
* Allows conducting searches: Provides search filters based on specific criteria.
* Allows making reservations: Integrates payment methods for making reservations.

**Conditions:**
* Updated information: Ensure that the website's information is accurate and truthful.
* User privacy: The website will follow privacy regulations when handling user information.
* Leasing policies: The website will adhere to leasing policy standards.

**Constraints:** 
* Scalability: The website must continue to function despite an increase in users.
* Security: The page must comply with security measures to protect data, payments, and reservations.
* User experience: The site should be intuitive and adaptable to different devices.

### 1.3.3. User characteristics
The target group are college students who are looking for a room. These students have relevant characteristics that are going to influence the usability of the website.

First of all, the usability of the website will be easy for them as they have grown up with technology so they will understand every function of the page. Also, as college students they have enough knowledge to use the platform. In addition, some students may have financial problems, so they will be looking for good prices and that is what the website will offer to them.

Foreign students will take into account the security of the sector where they will live. One of the functions of the website is to provide information about the neighborhood’s safety. Another need for these students is to have roommates from their same country or people who speak their same language.

The students will choose those rooms who have good reviews. Each room has their own recommendations about touristic places, restaurants, transport and price, these will be the factors that make a room have a higher review.

### 1.3.4. Limitations
* Regulatory politics: The website must comply with data privacy, online payment, and leasing policies.
* Interfaces to other applications: The website will integrate an external payment gateway and a location-based service, limited by API compatibility and regulations.
* Control functions: user moderation, content approval, and reservation verification
* Quality requirements: Ensure the availability and capacity of the system to respond to user needs.
* Safety and security considerations: Security measures to protect user data and ensure online payments and prevent unauthorized access.
* Physical/mental considerations: Consider individuals with disabilities.

## 1.4. Definitions
* GUI: Graphical User Interface
* API: Application Programming Interface
* ID: Identification

# 2. References
## 2.1.  Sample Input/Output Formats
A sample input could be the user entering filters as price range, date or location. The output formats will be the listing rooms according to the filters search.

## 2.2. Supporting Background Information
Many students travel to other cities to have can study in a good university. But, the face a problem that is to find a place where to live in a new city. The idea of this website to make easier to students find a palce where to stay during their career. 

## 2.3. Description of Problems to Be Solved
There are many students who have problems finding a room where to stay. This website will offer them a centralized platform for easy room searches, personalized preferences and efficient bookings.

## 2.4. Special Packaging Instructions
It must have security measures to stored and protect the user information. The stored information should be saved with detail documentation.

# 3. Specific requirements
## 3.1. External interfaces

### 3.1.1.  User registration
* Name of item: User Registration
* Description of purpose: Allows user to create an account
* Source of input: User
* Relationships to other inputs/outputs: Links to user profile
* Screen formats/organization: Username, password, email, telephone number
* Window formats/organization: Registration form
* Data formats: User information
* Command formats: Registration button
* End messages: Account created or error messages

### 3.1.2. User Login
* Name of item: User Login
* Description of purpose: Allows users to log into their account
* Source of input: User
* Relationships to other inputs/outputs: Access to User Profile
* Screen formats/organization: Username, passwords, forgot my password
* Window formats/organization: Login form
* Data formats: User information
* Command formats: Login button
* End messages: You have logged in or error messages

### 3.1.3. Room Search
* Name of item: Room Search
* Description of purpose: Users can search for available rooms
* Source of input: User
* Valid range, accuracy and/or tolerance: Price, location, date, language, room type
* Relationships to other inputs/outputs: Connected to Room List
* Screen formats/organization: Price, location, date, language, room type
* Window formats/organization: Search form
* Data formats: User criteria
* Command formats: Search button
* End messages: Applied filters or no results found

### 3.1.4. Room List
* Name of item: Room List  
* Description of purpose: List of availables rooms 
* Destination of output: User interface
* Relationships to other inputs/outputs: Related to Room Search
* Screen formats/organization: Rooms with basic information (location, price, available, contact info)
* Window formats/organization: List display
* Data formats: Room information

### 3.1.5. Room Booking
* Name of item: Room Booking
* Description of purpose: Users can book the selected room
* Source of input: User
* Valid range, accuracy and/or tolerance: Payment information, dates
* Relationships to other inputs/outputs: Links to Payment Gateway and User Profile
* Screen formats/organization: Payment information, booking confirmation
* Window formats/organization: Booking form
* Data formats: Payment information, booking details
* Command formats: Book button
* End messages: Reservation made or failed booking

### 3.1.6. Payment Gateway
* Name of item: Payment Gateway
* Description of purpose: Allows user to pay their rooms in a safe way
* Destination of output: Payment service
* Valid range, accuracy and/or tolerance: Debit or credit card information, payment amount
* Units of measure: Currency
* Relationships to other inputs/outputs: Connects to Room Booking
* Screen formats/organization: Payment form
* Window formats/organization: Bank payment window
* Data formats: Payment details
* Command formats: Pay button
* End messages: Successful payment or error in the payment method

## 3.2. Functions
* RM-FR001: If the user is not registered, then the system shall be able to create a new account from the information given by the user. All the account IDs must be different.
* RM-FR002: If the user is registered, the system shall be able to login the user towards their personal account, by authenticating the credentials information.
* RM-FR003: While users are on the main page, the system shall provide the user with the ability to search a room using the filter selector, each filter will affect the search result.
* RM-FR004: If the user logged in is a host profile, then the system shall provide the user with the ability to create a room publication, each room will have their own description and image.
* RM-FR005: After the user selects a room, the system shall provide the user with the ability to reserve the room, if and only if the user provides the information required.
* RM-FR006: After reserving a room, the system shall be able to send a notification from the email, all the emails are going to be sent to the user who reserved the room.
* RM-FR007: While the user is in the profile panel, the system should provide the user with the ability to change their personal account information. This changes should be done if and only if the information changed does not match any other user's personal information. 
* RM-FR008: If the user clicks on the history button, the system shall provide the user the ability to see all the rooms they have booked. 
* RM-FR009: While users are logged in, the system should be able to send notifications to the user. The notifications will be confirmations of some procedures like payment, reservations and reviews.
* RM-FR010: If the users select to cancel the reservation of a booked room, the system shall provide the user with the ability to cancel the reservation if and only if it is allowed by the leasing contract.
* RM-FR011: If the host is logged in, the system shall be able to show the host a calendar from a Google API. The calendar will show information about reservation dates and availability.
* RM-FR012: If the user selects the payment button, the system shall provide the user with the ability to do the payment with a payment gateway, which is connected to an external service. 
* RM-FR013: If the user logged in is an administrator of the website, the system shall provide the administrator with the ability to access an admin panel. The admin panel should let the administrator make changes on the system. 
* RM-FR014: After the reservation is done, the system shall provide the user with the ability to rate and review the service.The rating and reviewing process could be done from a tenant to a host same as from the host to the tenant.
* RM-FR015: If the host has made a publication then the system shall provide the host with the ability to make changes of the publication. It could be images or description updates.
* RM-FR016: If the user is logged in, the system shall be able to show the user a map form a Google API. The map will show nearby disponible rooms according to the user location.
* RM-FR017: While the users are on the about us page, the system shall provide the user with the ability to provide feedback of the system, as well as report issues of the web site.
* RM-FR018: If the user clicks the delete account button, the system will be able to confirm the deletion from a new page where the user will need to enter the password to complete the deletion.
* RM-FR019: If the user is logged in, the system shall provide the user with the ability to mark the rooms they want as their favorites.
* RM-FR020: While the user is in a room page, the system shall provide the user with the ability to copy a direct link of the room selected. The link will redirect to the room description.  


## 3.3. Usability requirements
* RM-UR001: As soon as a user enters the system, it should be able to adapt towards any device (cellphone, tablet, computer) and any browser.
* RM-UR002: While the system is online, it should be able to respond to user interactions in the shortest time possible.
* RM-UR003: If the user has a problem, the system shall provide the user the ability to go to the feedback site and get help.
* RM-UR004: If the system has a failure, it shall be able to advise the user if there is anything wrong with the functioning of the website.
* RM-UR005: While the system is available, it shall be able to have a friendly interface so that every user can understand and use it in an easy way.

## 3.4. Performance requirements
* RM-PR001: While the system is online, it shall be able to handle at least 200 simultaneous users without experiencing performance degradation
* RM-PR002: During peak periods (e.g., beginning of a semester), the system should handle a surge in activity, with at least 1000 room inquiries and 500 bookings per hour without exceeding a 5-second response time.
* RM-PR003: While the system is available and online, it shall be able to handle user profiles, room listings, reviews, and transaction data. Each user profile should accommodate a profile picture, contact details, and preferences. Each room listing should include details like room type, amenities, price, and location.
* RM-PR004: After a search done by a user, the system should be able to process and display search results for users within 2 seconds, even when the search criteria involve complex filters.
* RM-PR005: If the user is logged in, the system shall provide the user the ability to upload images and data for room listings with a maximum delay of 5 seconds per image.

## 3.5. Logical database requirements
* RM-LDR001: The system shall be able to save the user’s information in the database by establishing appropriate foreign key relationships between the entities. 
* RM-LDR002: The system shall handle the following entities: User, Host, Tenant, room, payment.
* RM-LDR003: The system shall implement a database function which will update the payment table according to its relationship with a specific room. 
* RM-LDR004: The system shall provide the administrators the ability to handle the information of the database, for improving the way it works.
* RM-LDR005: The database shall be able to have a trigger which will update the room availability according to the lease contract.

## 3.6. Design constraint
The user profile and booking information should be processed and stored according to data protection policies. For this, the website will need mechanisms that verify the information at the inputs so it could be saved.

To make the website, we will work with Python, Django, Bootstrap and MySQL.


# 4. Video
[Link to video](https://eafit-my.sharepoint.com/personal/mamartin11_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fmamartin11_eafit_edu_co%2FDocuments%2FGrabaciones%2FJACOBO%20y%20SIMON-20230817_201425-Meeting%20Recording%2Emp4&ga=1)

# 5. Project management
See our project management board, [right here](https://github.com/users/jacobozj/projects/2)
## 5.1. Record weekly meetings
* 12/08/2023: We started with delivery 1, clarified the points to work on during the week, and provided an overview of what the page's design was going to be like. We also researched the database we were going to use.
* 15/08/2023: We completed delivery 1, left some questions to be resolved with the instructor, and encountered an obstacle connecting the database to the website.
* 28/08/2023: We correct the mistakes of the delivery 1 by adding the project management. We classify the priorities of the 12 main requirements.

## 5.2. Report retrospective
* What should we continue to do (best practices)? We should continue with the teamwork assigning to each one different tasks and speeding up the work.
* What should we start doing (process improvements)? We should start creating the database.
* What should we stop doing (process problems and bottlenecks)? Start meeting at least 2 hours per week, instead of one meeting every other week. 