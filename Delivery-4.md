# 1. Project requirements
| Requirement identifier | Requirement | Developed (Yes / No) |
| :--- | :---: | ---: |
| RM-FR001| If the user is not registered, then the system shall be able to create a new account from the information given by the user. All the account IDs must be different. | Yes
| RM-FR002 | If the user is registered, the system shall be able to login the user towards their personal account, by authenticating the credentials information. |  Yes
| RM-FR003 | While users are on the main page, the system shall provide the user with the ability to search a room using the filter selector, each filter will affect the search result. | Yes
| RM-FR004 | If the user logged in is a host profile, then the system shall provide the user with the ability to create a room publication, each room will have their own description and image. | Yes
| RM-FR005 | After the user selects a room, the system shall provide the user with the ability to reserve the room, if and only if the user provides the information required. | Yes
| RM-FR006 | After reserving a room, the system shall be able to send a notification from the email, all the emails are going to be sent to the user who reserved the room. | No
| RM-FR007 | While the user is in the profile panel, the system should provide the user with the ability to change their personal account information. These changes should be done if and only if the information changed does not match any other user's personal information. | Yes
| RM-FR008 | If the user clicks on the dashboard button, the system shall provide the user the ability to see all the rooms they have booked. | Yes
| RM-FR009 | While users are logged in, the system should be able to send notifications to the user. The notifications will be confirmations of some procedures like payment, reservations and reviews. | No
| RM-FR010 | If the users select to cancel the reservation of a booked room, the system shall provide the user with the ability to cancel the reservation if and only if it is allowed by the leasing contract. | Yes
| RM-FR011 | If the host is logged in, the system shall be able to show the host a calendar from a Google API. The calendar will show information about reservation dates and availability. | No
| RM-FR012 | If the user selects the payment button, the system shall provide the user with the ability to do the payment with a payment gateway, which is connected to an external service. | Yes
| RM-FR013 | If the user logged in is an administrator of the website, the system shall provide the administrator with the ability to access the admin panel. The admin panel should let the administrator make changes on the system. | Yes
| RM-FR014 | After the reservation is done, the system shall provide the user with the ability to rate and review the service. The rating and reviewing process could be done from a tenant to a host same as from the host to the tenant. | Yes
| RM-FR015 | If the host has made a publication then the system shall provide the host with the ability to make changes of the publication. It could be images or description updates. | Yes
| RM-FR016 | If the user is logged in, the system shall be able to show the user a map form a Google API. The map will show nearby disponible rooms according to the user location. | No
| RM-FR017 | While the users are on the about us page, the system shall provide the user with the ability to provide feedback of the system, as well as report issues of the web site. | Yes
| RM-FR018 | If the user clicks the delete account button, the system will be able to confirm the deletion from a new page where the user will need to enter the password to complete the deletion. | Yes
| RM-FR019 | If the user is logged in, the system shall provide the user with the ability to mark the rooms they want as their favorites. | No
| RM-FR020 | While the user is in a room page, the system shall provide the user with the ability to copy a direct link of the room selected. The link will redirect to the room description. | Yes

# 2. Poster 
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/170634d0-834e-49a8-a8b1-446f1e943fe0)

# 3. System Design

## 3.1. Logic View
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/d529339d-b244-458b-84d6-952c4e2aaf17)

## 3.2. Data Model
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/b74bb793-58ac-4636-9210-39fe1510cd0f)

## 3.3. Implementation View
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/e6975f7f-c493-418e-aa37-c1f469dbe6c9)

## 3.4. Deployment View
![image](https://github.com/jacobozj/RooMe_Project/assets/141345035/0fe39c67-79a5-45f0-b181-793da8eb0637)

# 4. Usability analysis
| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
| :--- | :---: | ---: |
| The user wanted to delete their account | Delete account button | Yes |
| The user wanted to have as name username the same in admin and in student. | Function integration that allows creating another account (admin or student) if one is already created. | Yes |
| The user wanted to see in a way more intuitive information room. | Include a specific card next to the main image, in order to see the information in a more intuitive way. | Yes |
| The user wanted to see information about the careers that students study RooMe users. | Bar chart display with information on the course that RooMe users are taking. | Yes |
| The user would like to be able to see rooms on an interactive map. | Google Maps API integration. | No |

# 5. Future work
For future versions of RooMe, it would be possible to add the missing functional requirements that were not implemented this time (most of these related to API integrations). In addition to this, various functionalities could be added to provide a more personalized service, such as room recommendations based on nearby locations, room recommendations based on tourist areas and nearby attractions, user-to-user chat for reviews and experience comments, customer-host chat for agreeing on terms and conditions, payment gateway integration, room recommendations by income level, and the official launch of RooMe on the web, and so on.

# 6. Repository 
See the repository [here.](https://github.com/jacobozj/RooMe_Project)

# 7. Video
Watch the video [here.](https://eafit-my.sharepoint.com/:v:/g/personal/mamartin11_eafit_edu_co/EeRvNs85jCNGq84F0PYDv7IB_XzD36vBKYfknz2M05bXiA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=Bnm7xH)

# 8. Project management

# 8.1 Backolg
See the backlog [here.](https://github.com/users/jacobozj/projects/2)

# 8.2 Weekly meetings
* 23/10/23: We divide the requirements missing for the last sprint
* 30/10/23: All team members shared the final version of the page with the requirements designated in the last meeting. We also discussed about little improvements we could do.
* 6/10/23: We made little changes we talked the meeting before and we concluded the project. We reviewed the backlog to see if we fulfill with all the requirements but we decided not to make them because it will take too much time. Finally, check function of the page, after confirming that all is working good, we finish the project.

# 8.3. Retropesctive
* What should we continue to do (best practices)? We should continue with the way we divide work, as it is very efficient and allows us to complete several tasks simultaneously.
* What should we start doing (process improvements)? We must begin to professionalize the page, structuring its security and the verification of academic emails in a better way.
* What should we stop doing (process problems and bottlenecks)? We should stop doing tasks in a short time, we should take more time.

