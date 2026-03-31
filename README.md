# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [✅] Commit: `Create Subscriber model struct.`
    -   [✅] Commit: `Create Notification model struct.`
    -   [✅] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [✅] Commit: `Implement add function in Subscriber repository.`
    -   [✅] Commit: `Implement list_all function in Subscriber repository.`
    -   [✅] Commit: `Implement delete function in Subscriber repository.`
    -   [✅] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
**1. In the Observer pattern diagram explained by the Head First Design Pattern book, Subscriber do we still need an interface (or trait in Rust) in this BambangShop case, or a single Model struct is enough?**
Answer: In the pattern diagram, Subscriber need an interface that has update() method, where all Concrete Subscriber should implement that method. This method specify how that subscriber instance want to be notified when the publisher has an update. However, in this case, all subscriber is have the same form, all of them have the same attribute, 'url' and 'name'. Therefore, I assume, all subscriber instance want to be notified in the same way as the other. Hence, no need to make an interface in this case.  

**2. id in Program and url in Subscriber is intended to be unique. Explain based on your understanding, is using Vec (list) sufficient or using DashMap (map/dictionary) like we currently use is necessary for this case?**
Answer: DashMap (map/dictionary) is necessary for this case to prevent the same subscriber subscribing to the same product more than once. Vec (list) can't be used in this case because it can push a subscriber that already in the Vec. 


**3. When programming using Rust, we are enforced by rigorous compiler constraints to make a thread-safe program. In the case of the List of Subscribers (SUBSCRIBERS) static variable, we used the DashMap external library for thread safe HashMap. Explain based on your understanding of design patterns, do we still need DashMap or we can implement Singleton pattern instead?**
Answer: The singleton concept in this case is implemented with lazy_static! macros, where the SUBSCRIBER DashMap is initialized first when the runtime started. Hence, the code is already implementing singleton pattern.

#### Reflection Publisher-2
**1. In the Model-View Controller (MVC) compound pattern, there is no “Service” and “Repository”. Model in MVC covers both data storage and business logic. Explain based on your understanding of design principles, why we need to separate “Service” and “Repository” from a Model?**
Answer: Separating the Service and Repository from the Model follows the Single Responsibility Principle. A pure Model should only define the data structure and its basic state. The Repository handles the specific details of database interactions, keeping data access logic completely isolated. The Service layer contains the business rules and orchestrates multiple repositories. This separation makes the overall application much easier to test, maintain, and scale over time.

**2. What happens if we only use the Model? Explain your imagination on how the interactionsbetween each model (Program, Subscriber, Notification) affect the code complexity for each model?**
Answer: If we only used Models, every struct would become heavily bloated with database queries and external business logic. The Product model would have to directly manage Subscriber records and trigger Notification network requests itself. This creates tight coupling, meaning a simple change in the notification process requires altering the core data structure. Testing a single model in isolation becomes nearly impossible due to these tangled, hard-coded dependencies. Ultimately, the code complexity skyrockets, making the application brittle and very difficult to debug.

**3. Have you explored more about Postman? Tell us how this tool helps you to test your current work. You might want to also list which features in Postman you are interested in or feel like it is helpful to help your Group Project or any of your future software engineering projects.**
Answer: Postman is essential for instantly verifying API endpoints without needing to build a frontend first. It allows us to quickly simulate HTTP requests, pass JSON payloads, and inspect the exact responses and status codes. For our advanced programming group project, the automated API testing features will be incredibly useful. Specifically, using Postman environments to manage access tokens will heavily streamline testing our authentication module. Furthermore, we can use shared collections to easily document and test the complex workflows of our transaction microservices with the whole team.

#### Reflection Publisher-3
**1. Observer Pattern has two variations: Push model (publisher pushes data to subscribers) and Pull model (subscribers pull data from publisher). In this tutorial case, which variation of Observer Pattern that we use?**
Answer: In this tutorial case, we are strictly using the Push model variation of the Observer Pattern. Whenever an event like a product creation or deletion occurs, the Main app immediately sends the notification payload directly to the Receiver app's URL via an HTTP POST request. The subscriber does not have to actively ask the publisher if there are any new updates. Instead, the publisher takes the initiative to push the data out to the subscribers the exact moment the state changes.

**2. What are the advantages and disadvantages of using the other variation of Observer Pattern for this tutorial case? (example: if you answer Q1 with Push, then imagine if we used Pull)**
Answer: If we used the Pull model instead, a major advantage is that the subscriber controls when and how much data it receives, preventing it from being overwhelmed by too many notifications at once. It also means the publisher doesn't need to keep track of every single subscriber's specific URL and active status. However, a significant disadvantage is the delay in receiving updates, as subscribers might not pull data the exact second an event occurs. Additionally, having subscribers constantly polling the publisher frequently wastes network bandwidth and server resources when there are no new updates to fetch.

**3. Explain what will happen to the program if we decide to not use multi-threading in the notification process.**
Answer: If we decide not to use multi-threading, the notification process will become synchronous and block the application's execution. The Main app would have to wait for each individual HTTP request to every subscriber to fully complete before it could finish processing the initial product creation or deletion. If there are dozens of subscribers or if one subscriber's server is slow to respond, the entire application will experience massive performance bottlenecks and timeouts. Using thread::spawn ensures the main server can immediately return a success response to the user while all the notifications are handled safely in the background.