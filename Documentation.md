# HTTP API

We have implemented our **HTTP API** with **Spring Web MVC** framework that provides Model-View-Controller (MVC) architecture and ready components that can be used to develop flexible and loosely coupled web applications. The MVC pattern results in separating the different aspects of the application (input logic, business logic, and UI logic), while providing a loose coupling between these elements.

In order to document our **HTTP API**, we use **Swagger** wich is an open source software framework backed by a large ecosystem of tools that helps developers design, build, document, and consume RESTful Web services. 
To have access to this documentation, click [here](http://35.234.129.175/swagger-ui.html).

# Application

To access our **Web App** users have to follow this IP http://35.197.237.157 (deleted deployed gcp server) and login in with one of these username/password combinations: 

| Username      | Password  |
| ------------- |-----------|
| admin         | password  |
| user          | password  | 

On the other hand, users can also consume resources from the **HTTP API** directly without going through the **Web App** by accessing http://35.234.129.175/api. In this case, they must also send an Authorization header with their bearer token.