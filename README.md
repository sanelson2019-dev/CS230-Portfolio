# CS230-Portfolio
A curated collection of computer science coursework, software engineering projects, and architectural design artifacts demonstrating core competencies in software development and design patterns.


### 1. Client Summary and Software Requirements
The client for this project was The Gaming Room, an organization looking to expand its reach by delivering a multi-platform gaming experience. They required the design of a web-server-based game application titled "Draw It or Lose It". In this game, teams of players view image clues and must guess the hidden topic or phrase before the competing team. The primary software constraint was that the application had to be cross-platform. It needed to run seamlessly on a single centralized server database while being perfectly accessible to end-users across various operating systems, hardware platforms, and modern web browsers.

### 2. Documentation Strengths
In developing this software design document, I was particularly successful at clearly structuring the architectural evaluations and building a clean domain model. I effectively broke down complex design constraints—such as data persistence, memory management, and multi-player concurrency—into digestible sections. Furthermore, I successfully mapped out the relationships between games, teams, and players using precise UML representations. This structure clearly showed how a singleton design pattern could enforce uniqueness across game instances.

### 3. Value of Design Documents in Coding
Working through the software design template *before* writing code was immensely helpful because it established a strict blueprint that eliminated guesswork during development. By outlining the architectural patterns and design constraints upfront, I already knew how the classes should interact and where potential memory bottlenecks might occur. This pre-planning prevented scope creep, minimized architectural bugs, and allowed me to focus purely on implementing efficient, secure code rather than trying to figure out the systemic structure on the fly.

### 4. Areas for Revision and Improvement
If I could choose one part of the document to revise, I would expand on the security and secure coding practices within the platform evaluation section. While the document successfully details cross-platform functionality and constraints, it leaves room to dive deeper into protecting user data in transit, handling multi-user input validation, and preventing unauthorized access to the game server. To improve it, I would add a dedicated security section mapping specific threat models to mitigation strategies, such as encrypted WebSocket connections and robust token authentication.

### 5. Interpreting and Implementing User Needs
I interpreted the user's needs by focusing heavily on accessibility, responsiveness, and seamless multiplayer synchronization. Users want a game that loads quickly, updates in real time, and works whether they are on a mobile device, a tablet, or a desktop computer. I implemented these needs by recommending a client-server architecture using lightweight web technologies. 

Considering the user's needs is vital because software success is entirely tied to user experience (UX) and retention. If a design ignores the end-user's technical limits or workflow, the application becomes frustrating to use, leading to immediate abandonment and a failed project for the client.

### 6. Software Design Approach and Future Strategies
My approach to designing this software was anchored in object-oriented design patterns and thorough constraint analysis. I systematically analyzed the client's business goals, translated them into functional requirements, and then selected the technical architecture that best balanced cost, scalability, and platform independence. 

In the future, when analyzing and designing similar software applications, I will continue to utilize strategies such as:
* **Rapid Prototyping**: Building quick mockups to validate architectural assumptions early.
* **Component-Driven Domain Modeling**: Mapping data schemas rigorously before picking a framework.
* **Agile Requirements Gathering**: Using continuous user feedback loops to ensure the design document evolves alongside shifting user expectations.
