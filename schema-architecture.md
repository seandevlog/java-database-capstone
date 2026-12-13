This is a Spring Boot application that uses both MVC and REST controllers. Thymeleaf templates are used for the Admin and Dcotor dashboards, while REST APIs serve all other modules. The service layer uses two repositories, which are MySQL and MongoDB. MongoDB handles flexible prescription documents, whereas MySQL handles other stricter entities.

1. User accesses dashboards or other modules suchas appointments.
2. The server routes the app using Thymeleaf and REST controllers.
3. The controller calls the service layer.
4. The service layer handles business logic using MySQL and MongoDB repositories.
5. The repositories accesses either the MySQL database or MongoDB database.
6. The database returns the objects in reference to the models. 
