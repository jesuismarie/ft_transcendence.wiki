In this wiki page, we will describe the project's technical requirements. In the mandatory part, we describe the requirements that must always be followed. We aim also to enhance the capabilities of our website by implementing the requirements specified in the Modules section.

## Mandatory Requirements

### General Requirements
1. Write a website enabling people to play Pong with friends.
2. This website must be a single-page application.
3. Your website must be compatible with the latest, stable, up-to-date version of Mozilla Firefox. Of course, it can be compatible with other web browsers!
4. The user should encounter no unhandled errors or warnings when browsing the website.
5. You must use Docker to run your website. Everything must be launched with a single command line to run an autonomous container.
6. Using libraries or tools that provide an immediate and complete solution for a global feature or a module is prohibited.
7. Any direct instruction about a third-party library or tool's usage (can, must, can't) must be followed.
8. A small library or tool that solves a simple and unique task, representing a subcomponent of a global feature or module, is allowed. 
9. We must justify any library or tool that is not explicitly approved by the project and does not contradict the project's constraints.

### Game Requirements
The primary purpose of this website is to play Pong with other players.

1. Users must be able to participate in a live Pong game against another player directly on the website. Players can either play remotely or use the same keyboard.
2. A player must be able to play against another, and a tournament system should also be available. This tournament will consist of multiple players who can take turns playing against each other. You have flexibility in how you implement the tournament, but it must display who is playing against whom and the order of the play.
3. A registration system: Each player must input their alias at a tournament's start. The aliases will be reset when a new tournament begins. However, this requirement can be modified using the Standard User Management module.
4. There must be a matchmaking system: the tournament system should organize the matchmaking of the participants and announce the next match. All players must adhere to the same rules, including having identical paddle speeds.
5. The game must still capture the essence of the original Pong (1972).

### Security Concerns
To create a functional website, there are several security concerns to be addressed:

1. Any password stored in the database, if applicable, must be hashed.
2. The website must be protected against SQL injections/XSS attacks.
3. Enabling an HTTPS connection for all aspects is mandatory for the backend or other features.
4. You must implement validation mechanisms for forms and any user input on the server side.
5. Regardless of whether you choose to implement the JWT Security module with 2FA, it's essential to prioritize the security of your website. For instance, if you create an API, ensure your routes are protected. Even if you decide not to use JWT tokens, securing the site remains critical.
6. Please make sure you use a strong password hashing algorithm.
7. For obvious security reasons, any credentials, API keys, env variables, etc., must be saved locally in a .env file and ignored by git. Publicly stored credentials will cause your project to fail.

## Modules
We introduce a new set of requirements to increase the website's capabilities further. As the scope is grand, we split them each into respective modules listed below:
1. **Web**: Use a backend/frontend framework and a database.
2. **User Management**: Standard user management and remote authentication.
3. **Gameplay and User Experience**: Remote gameplay and game customization.
4. **Cybersecurity**: 2-factor authentication and JSON web tokens.
5. **DevOps**: Microservice Architecture
6. **Accessibility**: Support on different devices/browsers.

These modules can sometimes modify the requirements specified in the Mandatory Part. Each component is color coded based on its priority as specified below:
1. 🟥 - high priority
2. 🟨 - medium priority
3. 🟩 - low priority
We also color code the size of the objective, major or minor as listed below:
### Web
#### 🟥 **Backend Framework Module**
In this module, we are required to use `Fastify` with `Node.js` to build the backend.
#### 🟥 **Frontend Module**
The frontend development must use the Tailwind CSS in addition to Typescript,
and nothing else.
#### 🟥 **Database Module**
The designated database for all DB instances in your project is SQLite. This choice
ensures data consistency and compatibility across all project components and may
be a prerequisite for other modules, such as the backend Framework module.
### User Management
This module addresses key aspects of user interactions and access control within the Pong platform.
#### 🟥 **Standard User Management Module**
- Users can securely subscribe to the website.
- Registered users can securely log in.
- Users can select a unique display name to participate in tournaments.
- Users can update their information.
- Users can upload an avatar, with a default option if none is provided.
- Users can add others as friends and view their online status.
- Each user must have a profile to display stats, such as wins and losses.
- Each user has a **Match History**, including 1v1 games, dates, and relevant details, accessible to logged-in users.
- Duplicate usernames/emails must be logically managed.
#### 🟥 **Remote Authentication Module**
In this module, the goal is to implement the following authentication system: Google Sign-in. Key features and objectives include:
- Integrate the authentication system, allowing users to securely sign in.
- Obtain the necessary credentials and permissions from the authority to enable secure login.
- Implement user-friendly login and authorization flows that adhere to best practices and security standards.
- Ensure the secure exchange of authentication tokens and user information between the web application and the authentication provider.
### Gameplay
These modules are designed to enhance the overall gameplay experience of the project.
#### 🟥 **Remote Players Module**
- It should be possible for two players to play remotely. Each player is located on a separate computer, accessing the same website and playing the same Pong game.
- We must offer the best user experience possible in case of unexpected interruptions and lag.
#### 🟨 **Live Chat Module**
In this module, you need to create a chat feature for users:
- The user should be able to send direct messages to other users.
- The user should be able to block other users, preventing them from seeing any
- further messages from the blocked account.
- The user should be able to invite other users to play a Pong game through the chat interface.
- The tournament system should be able to notify users about the next game.
- The user should be able to access other players’ profiles through the chat interface.
#### 🟩 **Game Customization Module**
The goal is to provide customization options for all available games on the platform. Key features and objectives include:
- Offer customization features, such as power-ups, attacks, or different maps, that enhance the gameplay experience.
- Allow users to choose a default version of the game with basic features if they prefer a simpler experience.
- Ensure that customization options are available and applicable to all games offered on the platform.
- Implement user-friendly settings menus or interfaces for adjusting game parameters.
- Maintain consistency in customization features across all games to provide a unified user experience.
### Cybersecurity
#### 🟥 **Two Factor Authentication and JSON Web Token Module**
The goal of this module is to enhance security and user authentication by introducing Two-Factor Authentication (2FA) and utilizing JSON Web Tokens (JWT).
Key features and objectives include:
- Implement Two-Factor Authentication (2FA) as an additional layer of security for user accounts, requiring users to provide a secondary verification method, such as a one-time code, in addition to their password.
- Utilize JSON Web Tokens (JWT) as a secure method for authentication and authorization, ensuring that user sessions and access to resources are managed securely.
- Provide a user-friendly setup process for enabling 2FA, with options for SMS codes, authenticator apps, or email-based verification.
- Ensure that JWT tokens are issued and validated securely to prevent unauthorized access to user accounts and sensitive data.
### DevOps
#### 🟥 **Microservices module**
The goal of this major module is to architect the backend of the system using a microservices approach. Key features and objectives include:
- Divide the backend into smaller, loosely-coupled microservices, each responsible for specific functions or features.
- Define clear boundaries and interfaces between microservices to enable independent development, deployment, and scaling.
- Implement communication mechanisms between microservices, such as RESTful APIs or message queues, to facilitate data exchange and coordination.
- Ensure that each microservice is responsible for a single, well-defined task or business capability, promoting maintainability and scalability.
#### 🟩 **ELK Infrastructure Module**
The objective of this major module is to establish a robust infrastructure for log management and analysis using the ELK stack (Elasticsearch, Logstash, Kibana).
Key features and goals include:
- Deploy Elasticsearch to efficiently store and index log data, ensuring it is easily searchable and accessible.
- Configure Logstash to collect, process, and transform log data from various sources, sending it to Elasticsearch.
- Set up Kibana for visualizing log data, creating dashboards, and generating insights from log events.
- Define data retention and archiving policies to manage log data storage effectively.
- Implement security measures to protect log data and access to the ELK stack components.
#### 🟩 **Monitoring System Module**
The goal of this minor module is to set up a comprehensive monitoring system using Prometheus and Grafana. Key features and goals include:
- Deploy Prometheus as the monitoring and alerting toolkit to collect metrics and monitor the health and performance of various system components.
- Configure data exporters and integrations to capture metrics from different services, databases, and infrastructure components.
- Create custom dashboards and visualizations using Grafana to provide real-time insights into system metrics and performance.
- Set up alerting rules in Prometheus to proactively detect and respond to critical issues and anomalies.
- Ensure proper data retention and storage strategies for historical metrics data.
- Implement secure authentication and access control mechanisms for Grafana to protect sensitive monitoring data.
### Accessibility
#### 🟥 **All Device Support Module**
In this module, the main focus is to ensure that your website works seamlessly on all types of devices. Key features and objectives include:
- Ensure the website is responsive, adapting to different screen sizes and orientations, providing a consistent user experience on desktops, laptops, tablets, and smartphones.
- Ensure that users can easily navigate and interact with the website using different input methods, such as touchscreens, keyboards, and mice, depending on the device they are using.
#### 🟨 **Browser Compatibility Module**
Expanding Browser Compatibility.
In this minor module, the objective is to enhance the compatibility of the web application by adding support for an additional web browser. Key features and objectives include:
- Extend browser support to include an additional web browser, ensuring that users can access and use the application seamlessly.
- Conduct thorough testing and optimization to ensure that the web application functions correctly and displays correctly in the newly supported browser.
- Address any compatibility issues or rendering discrepancies that may arise in the added web browser.
- Ensure a consistent user experience across all supported browsers, maintaining usability and functionality.