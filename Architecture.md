## Overview
This page gives brief overview about the technology stack such as programming languages, tools or services which will be used to build the Fitness Connect application.

## Technology Stack:

### Languages:

## Development Tools:

-IDE: Used Visual Studio as the primary integrated development environment (IDE) for C# development.

-Version Control: Employed GitHub for source code management and collaboration.

## Platforms:-

-Hosting Platform: Chose Microsoft Azure as the cloud hosting platform for deploying the fitness application.

-Database Platform: Utilized Azure SQL Database for efficient and scalable data storage.

## Frameworks and Languages:

-Back-end Framework: Developed the back end using ASP.NET Core, a robust and cross-platform framework.

-Front-end Framework: Employed Bootstrap for responsive and mobile-friendly front-end development.

## Programming Language:

- Primarily used C# for back-end development.

## Libraries and Integration Patterns:

-Signal R: Implemented Signal R for real-time communication in the chat module.

-Entity Framework: Leveraged Entity Framework for object-relational mapping and database access.

-Integration Patterns: Utilized RESTful APIs for seamless integration between microservices and external systems.

-Development Languages: C#: Primary programming language for server-side development. HTML, CSS.

-JavaScript: Used for building the web-based user interface.

## Source Code Management: 

### Implemented GitHub:-

-Utilized GitHub for version control, issue tracking, and collaboration.

-Employed feature branches and pull requests for controlled integration.

-GitHub is also used to provide our progress, status and issues, and sprint management.


## Build and Deployment Tools: 

-GitHub: Configured CI/CD pipelines for automated builds and deployments.

-Visual Studio Publish Wizard: Used for simplified deployment of the web app on Azure.

## Database Technologies:- 

-MSSQL: Utilized Microsoft SQL Server for relational database management.

-Azure SQL Database: Employed as a cloud-based, scalable database solution.

## Other Tools:

-Postman: Utilized for API testing and integration validation.

### Tools:

- Visual Studio Code (for development)

- Git for version control

- Postman for API testing

## Infrastructure:

-Deployed on Azure App Services for ease of management.

-Engineered stability through redundancy and load balancing.

- Cloud Hosting: Firebase Hosting or Amazon Web Services (AWS)

- Database Hosting: Firestore

## Solution Design:

- Architecture: The system follows a modular architecture, with separate components for user management, workout planning, social networking, and fitness tracking.

- Database: Firestore is used for storing user profiles, workout plans, social posts, and fitness data. It provides flexibility for schema changes and scalability.

- Real-time Communication: Cometchat is a Saas platform that provides tools to build real-time chat and notifications, ensuring instant updates on user interactions.

- User Authentication: Firebase Authentication for secure user authentication and authorization.

## Architecture and Design:

### MVC Pattern:

-Model: Represents the application's data and business logic. Entities and data access logic are encapsulated within the model.

-View: Represents the user interface and presentation layer. Utilizes HTML, CSS, and JavaScript to render the client-side components.

-Controller: Acts as an intermediary, handling user input and updating the model and view accordingly. C# code within the ASP.NET Core framework is employed for server-side controller logic.

## Dependency Injection (DI):

-Dependency Injection Container: Utilized a DI container to manage the injection of dependencies, improving modularity and testability.

-Services and Components: Injected services and components, such as data access services or external API clients, into controllers or other dependent classes.

## Identity Management:

-Authentication and Authorization: Integrated ASP.NET Identity for managing user authentication and authorization.

-User Management: Leveraged identity management to handle user registration, login, password recovery, and role-based access control.

## Application Layers:

## Presentation Layer (View): MVC Pattern:

-Model: Represents the application's data and business logic. Entities and data access logic are encapsulated within the model.

-View: Represents the user interface and presentation layer. Utilizes HTML, CSS, and JavaScript to render the client-side components.

-Controller: Acts as an intermediary, handling user input and updating the model and view accordingly. C# code within the ASP.NET Core framework is employed for server-side controller logic.



### High-level Context View, Container View, Component View:

- Users interact with FitnessConnect through web and mobile applications.

- Frontend communicates with backend services for user data, workout plans, and social features.

- Real-time chat and notifications are handled by the messaging service.

- Integration with fitness APIs provides exercise data and metrics.

- Data is securely stored in the Firebase database.

![](https://github.com/dwarshb/FitnessConnect/blob/master/wiki_images/Context(3).jpg)**Context View**
![](https://github.com/dwarshb/FitnessConnect/blob/master/wiki_images/Container(3).jpg)**Container View**
![](https://github.com/dwarshb/FitnessConnect/blob/master/wiki_images/Component(3).jpg)**Component View**


## Non-functional Requirements:

- Performance: The system should handle concurrent user requests efficiently and maintain low latency for real-time interactions.
- Security: Robust security measures are implemented, including encryption, authentication, and authorization.
- Scalability: The platform must scale horizontally to accommodate a growing user base.
- Reliability: High availability and fault tolerance are essential for uninterrupted service.
- User Experience: The UI/UX must be responsive, intuitive, and visually appealing.
- Data Privacy: User data is treated with the utmost privacy and compliance with relevant data protection regulations.

## Deploying:

- Azure Account Setup: Create an Azure account, using the Stevens account for this project.

- Resource Group Creation: Set up a resource group in Azure to organize and manage related resources.

- Web App Creation: Within the resource group, create a web app. Specify details such as app name, .NET version, and zone during creation.

- SQL Server Setup: Under the same resource group, create an SQL server in Azure.

- SQL Database Creation: Create an SQL Database under the resource group. Link the database to the SQL Server previously set up in Azure.

- Visual Studio 2022: Open Visual Studio 2022.

- Project Preparation: Clean and rebuild the project in Visual Studio.

- Publishing Setup: Right-click on the project and select the "Publish" option.

- Publishing Wizard: In the wizard, choose Azure as the publishing option.

- App Service Selection: Select the App Service created in Azure under the specified resource group.

- SQL Server Configuration: Choose the SQL Azure Server previously set up in Azure.

- Web App Publication: Publish the web app from Visual Studio.

- Browser Opening: After successful publishing, the web app will automatically open in the browser.


## Assumptions:

- Users have access to modern web browsers and smartphones.
- Users will have an internet connection for accessing FitnessConnect.
- Third-party fitness APIs are available and can be integrated for exercise data.

## Security:

- Authentication and Authorization: Implemented authentication to ensure that only authorized users can access the application.

- Utilized. NET's identity management system manages user identities, validates credentials, and grants access based on roles and permissions.

- Identity Management: Leveraged identity management features provided by .NET, such as ASP.NET Identity or Azure Active Directory (if applicable).
Stored user identity information securely, including hashed passwords and other relevant user details.

- Secure Communication: Enabled HTTPS for secure communication between clients and the server, encrypting data in transit.
Ensured that sensitive information, such as login credentials, is transmitted securely over the network.

- Input Validation: Implemented proper input validation to prevent common security vulnerabilities like SQL injection and cross-site scripting (XSS).
Validated and sanitized user inputs before processing them to protect against malicious input.

- Authorization Checks: Performed authorization checks at both the server and client sides to ensure that users have the necessary permissions for requested actions.

- Implemented role-based access control to restrict access to specific functionalities based on user roles.

- Security Headers: Set up appropriate security headers in HTTP responses to enhance browser security.
Headers such as Content Security Policy (CSP), Strict Transport Security (HSTS), and X-Content-Type-Options contribute to a more secure browsing experience.

- Password Policies: Enforced strong password policies to ensure that robust passwords protect user accounts.
Encouraged or enforced the use of a combination of uppercase and lowercase letters, numbers, and special characters.

- Session Management: Implemented secure session management to prevent session-related vulnerabilities.
Used secure, random session tokens and implemented session timeout policies

