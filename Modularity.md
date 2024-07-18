# Description

Modularity is a characteristic of a software system that pertains to the organization of code into separate, independent modules. Modules are standalone code units that perform specific tasks or functionalities, characterized by being well-defined, having clear boundaries, and being able to be used or modified independently of the rest of the system.  

Within our mobile application, modularity has been implemented for the login functionality. Currently, there are 2 ways of signing into our app: Manual Login and Google Login. Both work without any dependencies between them and, for example, if you would remove all code referencing google login, manual login would work just fine. Evidence that modularity has been successfully achieved is the fact that nothing in the existing code needs to be changed. Only new code has to be added.  

# Modularity structure

Login functionality has achieved modularity through 4 modules: app, core, manual_login, login_google_login.  
Core module is dependant on app module. Modules manual_login and login_google_login are dependant on the core module.  
In core module there are 3 interfaces which need to be implemented to add new login type: LoginOutcomeListener, LoginHandler and LoginToken. These interfaces are essential to implementation of login functionality.  

In both manual_login and login_google_login module there are classes which implement LoginHandler interface which represents the most important interface in login implementation. In manual login module there is ManualLoginHandler and in google login there is GoogleLogin.  
Interface LoginHandler contains method handleLogin which takes LoginToken and LoginOutcomeListener as params. handleLogin is responsible for the implementation of the login process.  

![7f1dfb32-9ca4-4da2-aced-c61d5f164010](https://github.com/user-attachments/assets/f7e0bbed-81d5-4de2-890e-4be9b40bd197)

LoginOutcomeListener is responsible for handling the outcome of a login attempt. This interface contains two methods: onSuccessfulLogin and onFailedLogin. onSuccessfulLogin is called when the login attempt is successful and it receives the user data associated with the successful login. onFailedLogin is called when the login attempt fails and it receives a reason for the failure.  

![dc3d0781-77dd-4fa2-bf63-a5e1baa677b4](https://github.com/user-attachments/assets/89f18c45-324f-411e-ad55-63806c7b47fa)

The LoginToken interface defines a contract for objects that represent authentication tokens used in a login process. LoginToken interface contains a method getAuthorizers() which returns Map<String, String>. The method is intended to provide authorization information, such as user credentials, tokens, or other data required for authentication.  

![95a9ecf1-2ad0-456b-a939-aaf92455619b](https://github.com/user-attachments/assets/6b0b8f3e-1e31-406e-b14d-03e96c0d1677)

# Implementation

Modularity is implemented by a mutable list which contains all login handlers which are then passed to components that need them for login which is currently only LoginPage since both login types are on the LoginPage. Scalability is ensured since we can pass the handlers to any other component and it's not limited to only LoginPage.  

![fcce0b57-f3b5-4b44-b160-84fb08ddd1af](https://github.com/user-attachments/assets/c3c5f833-2774-43f6-87cc-009c904492c8)

If we want to add a new way of authentification in the future, we just need to add a new handler to the list. That new handler has to implement mentioned essential interfaces.  

# Component Diagram

![](https://github.com/user-attachments/assets/7566cbdc-b8f2-4b2a-9970-084e12209fd3)
