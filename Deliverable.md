1.  Team Logo 

![Rent-A-Mate-Logotype](https://github.com/osozzz/Rent-A-Mate/assets/66627447/452f26db-469b-4559-af5c-1e9bc7d7ab3e)

2. Definitive Verbal Model

The project aims to create a web-based e-commerce application named RentAMate, which will serve as a comprehensive platform for renting houses and apartments. It will cater to both landlords, who can list their properties, and tenants, who can explore various available options and choose according to their preferences. The goal is to provide users with a diverse and accessible selection of housing options.

The project scope will encompass the design and development of the web application, along with the implementation of key functionalities such as advanced search, detailed property viewing, user profile management, and additional features like the option to rate and leave comments on properties and landlords, integration of secure payment systems (wherever possible), and the ability to manage listings for both sellers and landlords.

The stakeholders involved in the project will include the software development team, responsible for designing, programming, and maintaining the application, as well as end-users who will utilize RentAMate to find and manage properties. Participation from sellers and landlords will also be considered, although for academic purposes, fictitious data may be used.

The benefit of this proposal lies in creating a digital environment that simplifies and streamlines the process of housing search and transactions for both landlords and tenants. Users will have access to a wide variety of housing options in one place, allowing them to find the property that best suits their needs and preferences. Additionally, RentAMate will offer an intuitive and secure user experience, promoting trust and satisfaction in all interactions.

3. Class Diagram
![image](https://github.com/osozzz/Rent-A-Mate/assets/66627447/38c57b74-9419-4430-9a73-4392c93e17cc)


4. Architecture Diagram
<img width="507" alt="image" src="https://github.com/osozzz/Rent-A-Mate/assets/66627447/3f7ccfe7-4f6d-4116-8c49-df5efb010275">

Explanation of the Diagram:

Client: Represents the user interface through the web browser or any other client interacting with the server.
Server: Where the server logic runs and data is stored. It is divided into three layers MVT:
View Layer (Views): This layer contains Django views that process client requests and generate corresponding responses. Views interact with models and templates as needed.

Model Layer (Models): Contains Django models that define the structure and behavior of the application's data, such as User, Renters, Post, Reviews, Messages, Accommodation, Payment, and SavedPost.

Template Layer (Templating): Includes HTML templates used to generate web pages sent to the client in response to requests. These templates can contain presentation logic and are combined with data provided by views before being sent to the client.