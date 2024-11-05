# UML Class Diagram
![uml_diagram.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/uml_diagram.png)

The UML class diagram illustrates an API-oriented architecture comprising four primary components: Models, Viewsets, Serializers, and Services. Each component plays a crucial role in the system's functionality:

- **Models**: These define the data structure and encapsulate business logic for key entities such as Admin, Startup, Deal, Investor, and Dataroom. Models are the backbone of the application, ensuring data integrity and consistency.

- **Viewsets**: Serving as API endpoints, viewsets manage HTTP requests and perform CRUD (Create, Read, Update, Delete) operations. They are essential for handling client interactions and ensuring seamless communication between the frontend and backend.

- **Serializers**: These components are responsible for converting complex data types, such as model instances, into JSON format and vice versa. Serializers facilitate data exchange between the client and server, ensuring that data is correctly formatted and validated.

- **Services**: This layer contains additional business logic required for complex operations that go beyond the basic CRUD functionalities. Services enable the implementation of intricate business processes and workflows, such as deal management, investor-startup interactions, and administrative oversight.

This architecture supports a RESTful API design, promoting efficient data management and communication between the backend and a separate frontend application. The diagram highlights the relationships between these components, demonstrating how data flows through the system and how complex business processes are executed. This setup is crucial for enabling key features like deal management, investor-startup interactions, and administrative oversight.