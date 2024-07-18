# **1. Introduction**

## **1.1. Purpose**
The purpose of this document is to describe the software requirements for a concert organizing app. In the following chapters the app's architecture will be explained, followed by an entity relation diagram and a class diagram for further explanation. After that the functional requirements will be written out to help all and any developers that work and will work on the project. The document's structure is loosely based on the IEEE 830-1998 Recommended Practice for Software Requirements Specifications.       

## **1.2. Scope**
This software will be named ConcertStager. ConcertStager will be used by concert organizers, performers and attendees alike for organizing concerts, performing and going to those concerts.

The software's front-end will be developed in Kotlin and the back-end will be developed in C# ASP.NET. 

## **1.3. Definitions, acronyms, and abbreviations**
No current definitions, acronyms or abbreviations.

## **1.4. References**
“830-1998 – IEEE Recommended Practice for Software Requirements Specifications.“ IEEE, 1998. [Online]. Available : http://ieeexplore.ieee.org/servlet/opac?punumber=5841"

# **2. General description**

## **2.1. Software Architecture Design**

![Software Architecture Design](https://github.com/user-attachments/assets/9a8a5641-2aed-4b71-850d-1a8a72aa9e25)

**User Management**  
A module responsible for creating and managing user profiles, including organizers, groups/musicians, and attendees. This will involve storing and modifying user information, such as basic data and more.  

**Concert Managment**  
A module responsible for managing the logic of musician concert applications. It will include displaying available concerts, submitting applications, and facilitating communication between organizers and musicians through a chat system.
  
**Review**  
A module responsible for the logic of rating concerts, groups, and venues.  

**Google Sign-In**  
A module for user authentication through Google Sign-In. 
 
**app**  
The main module that contains the core components of the application and has dependencies on all other modules.  

**core**  
A module that will contain shared and utility code logic.  

**Google Sign-In API**  
An API that allows users to sign in to your application using their Google accounts. It provides security because it includes a mechanism for user authentication, meaning you don't have to worry about storing user passwords and ensuring authentication yourself.  

**API**  
The API layer that allows communication between the mobile application and the backend, as well as vice versa.  

**DataAccessLayer**  
The layer that communicates with the database, executes queries, and accesses data.  

**BusinessLogicLayer**  
The layer that contains the business logic of the application, including rules for organizing concerts, user management, and more.  

**MSSQL**  
The database used by our application for data storage and processing.  



## **2.2. ER Diagrams**

### **2.2.1. ER Diagram V1**
![ER Diagram V1](https://github.com/user-attachments/assets/8b679c46-4413-4b06-a465-94179324a35b)

### **2.2.3. ER Diagram V2**
![ER Diagram V2](https://github.com/user-attachments/assets/df9b3fe4-5c14-42d5-b566-74b5f84d29a1)

### **2.2.4. ER Diagram V3**
![ER Diagram V3](https://github.com/user-attachments/assets/8f97f220-2c56-4139-96f6-ac14aa96a04b)

## **2.3. Class Diagrams**
### **2.3.1. Class Diagram V1**
![Class Diagram V1](https://github.com/user-attachments/assets/a702c37c-9331-4037-b16a-ec549290c85f)

### **2.3.2. Class Diagram V2**
![Class Diagram V2](https://github.com/user-attachments/assets/8d7c1d38-cdc2-4e42-aabe-6181ac843bbc)

## **2.4. Product functions**
ConcertStager revolves around organizing concerts in an efficient way. The software allows organizers, performers and visitors easier concert planning, application and participation. ConcertStager users will have three roles: organizer, performer and visitor. 

App functions are as follows:       
1. Logging in - Users can login in the app.
2. Profile creation - Users can create profiles.
3. Concert creation - Users can create concerts.
4. Concert discovery - Users can discover available concerts.
5. Concert rating - Users can rate concerts.
6. Concert application - Users can apply to perform at concerts.
7. Performer rating - Users can rate performers.
8. Performer selection - User can select which performers will perform on the concert.
9. Chat - Users can communicate through a shared chat.

# **3. Functional requirements**

## **3.1. Google Sign-In**

| Identifier | FR-1 |
|--|--|
| Request | The user can sign in to the system via their Google account. |
| Reasoning | Visitors can sign in using their Google accounts to participate in rating music groups and venues |
| Verification method | 1. Click on the Google icon button. <br> 2. Select or enter your Google account details. <br> 3. Click the "Login" button. <br> 4. You are successfully logged in. <br> |
| Priority (1-5) | 1 |
| Source/origin | JCC |

## **3.2. Rating of groups and venues**

| Identifier | FR-2 |
|--|--|
| Request | Rating of groups and venues. |
| Reasoning | Attendees can rate performers and concert venues after the concert and share their impressions and reviews. |
| Verification method | 1. Log in to the system <br> 2. Open the concert you attended. <br> 3. Click on "Rate musician/venue" <br> 4. Select a rating and write your satisfaction with the musician/venue. <br> 5. The rating should be visible. |
| Priority (1-5) | 3 |
| Source/origin | JCC |

## **3.3. Concert Rating**

| Identifier | FR-3 |
|--|--|
| Request | Concert Rating |
| Reasoning | Bands can rate the concert (organization, venue - as per your choice) after their performance to provide feedback. |
| Verification method | 1. Log in to the system. <br> 2. Select the concert icon on the main menu. <br> 3. Choose the concert you attended. <br> 4. Click on the "Rate" button. <br> 5. Provide a rating and write your satisfaction with the concert. <br> 6. Click "Finish." <br> 7. The rating is visible to all users. <br>|
| Priority (1-5) | 3 |
| Source/origin | JCC |

## **3.4. Chat/"wall" for coordination**

| Identifier | FR-4 |
|--|--|
| Request | Chat/"wall" for coordination. |
| Reasoning | The band can communicate with other performers and organizers through a shared chat wall to coordinate performance details. |
| Verification method | 1. Log in to the system. <br> 2. Click on the "chat" icon. <br> 3. Write a message. <br> 4. Press the send button. <br> 5. The message is visible to all group members. <br> |
| Priority (1-5) | 4 |
| Source/origin | JCC |

## **3.5. Event registration**

| Identifier | FR-5 |
|--|--|
| Request | Event registration. |
| Reasoning | Bands submit their applications to perform at specific concerts. |
| Verification method | 1. Log in to the system. <br> 2. Click on the concert icon. <br> 3. Choose the concert you'd like to apply for. <br> 4. Click "Apply for the concert." <br> 5. Fill in the required information. <br> 6. Click "Finish." <br> 7. Your application has been successfully created. <br>  |
| Priority (1-5) | 1 |
| Source/origin | JCC |

## **3.6. Finding an event and registration**

| Identifier | FR-6 |
|--|--|
| Request | Finding an event and registration. |
| Reasoning | The band can browse available concerts and apply to perform. |
| Verification method | 1. Log in to the system. <br> 2. Click on the concert icon. <br> 3. The list of all concerts is displayed. <br> 4. Click on a specific concert. <br> 5. Click on "Apply." <br> 6. The application form for the band is displayed. <br> |
| Priority (1-5) | 1 |
| Source/origin | JCC |

## **3.7. Band/Musician Profile**

| Identifier | FR-7 |
|--|--|
| Request | Band/Musician Profile. |
| Reasoning | Bands and musicians can create their profiles with biographical information and details about their work (albums, singles, concerts, etc.). |
| Verification method | 1. Log in to the system. <br> 2. Click on the profile icon in the main menu. <br> 3. Fill out the form with all the necessary information. <br> 4. Click the "Create" button. <br> 5. Profile successfully created. <br> |
| Priority (1-5) | 1 |
| Source/origin | JCC |

## **3.8. Rating bands**

| Identifier | FR-8 |
|--|--|
| Request | Rating bands. |
| Reasoning | Organizers have the ability to rate the registered bands in order to select the best ones. |
| Verification method | 1. Log in to the system. <br> 2. Select the concert icon on the main menu. <br> 3. Click on one of your concerts. <br> 4. Click on the "Applications" button. <br> 5. Click on an individual application. <br> 6. Assign a rating and write a description for the application. <br> 7. Click the "Finish" button. <br> The application has been successfully rated. <br> |
| Priority (1-5) | 2 |
| Source/origin | JCC |

## **3.9. Selection of registered bands**

| Identifier | FR-9 |
|--|--|
| Request | Selection of registered bands. |
| Reasoning | Organizers review and choose the bands/musicians who have applied to perform at the concert. |
| Verification method | 1. Log in to the system. <br> 2. Select the concert icon in the main menu. <br> 3. The list of concerts organized by the organizer is displayed. <br> 4. Click on one of the concerts. <br> 5. Click on "Applications." <br> The list of all applications for that concert is displayed. <br> |
| Priority (1-5) | 2 |
| Source/origin | JCC |

## **3.10. Description of the venue, event, and concert time**

| Identifier | FR-10 |
|--|--|
| Request | Description of the venue, event, and concert time. |
| Reasoning | Organizers enter a detailed description of the concert venue, event information, and dates. |
| Verification method | 1. Log in to the system. <br> 2. Click on the concert icon in the main menu. <br> 3. Click on the "+" icon. <br> 4. Fill out the form with the necessary information for the venue, event details, and more. <br> 5. Click "Save." <br> 6. Description for the venue and event has been successfully entered. <br> |
| Priority (1-5) | 1 |
| Source/origin | JCC |

## **3.11. Organizer/Venue Profile**

| Identifier | FR-11 |
|--|--|
| Request | Organizer/Venue Profile. |
| Reasoning | Organizers and venues can create their profiles with basic information, contacts, and event histories. |
| Verification method | 1. Log in to the system. <br> 2. Click on the profile icon in the main menu. <br> 3. Fill out the form with all the necessary information. <br> 4. Click the "Create" button. <br> 5. Profile successfully created. <br> |
| Priority (1-5) | 1 |
| Source/origin | JCC |
