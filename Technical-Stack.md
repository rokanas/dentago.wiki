### Table of Contents
- [Presentation Layer (Web-App Client)](#presentation-layer-(web-app-client))
- [Logic Layer](#logic-layer)
- [Data Layer](#data-layer)

# Presentation Layer (Web-App Client)
`Javascript:` well established language for developing web applications, with a large range of educational resources / documentation, external libraries and frameworks.

`Vue.js` and `Vite:` dynamic UI framework with intuitive syntax and reusable component-based architecture. Allows us to handle dynamic content and also has comprehensive documentation.

`BootstrapVue:` framework that aids in efficiently making the web app responsive and compatible across browsers / devices, with a large range of freely available design templates.

`Axios:` promise-based HTTP Client for Node.js and the browser. On the server-side it uses the native Node.js HTTP module, while on the client (browser) it uses XMLHttpRequests.

`Google Maps API:` for displaying the map on the home page

`Vue3 Google Maps` library: a simple library for communicating easier with the Google Maps API when using Vue3


# Logic Layer
`Express.js:` greatly simplifies the process of building REST API

`Node.js:` well established runtime environment that allows us to use Javascript server-side (for our database service component) and provides development ease and scalability.

`Mongoose:` Node.js-based Object Data Modeling library for MongoDB, allowing us to design our database’s schema at the application layer of our system.

`MQTT:` well established Java client for MQTT, a lightweight, efficient network messaging protocol that is highly scalable and enables loose coupling between communicating components

`Shared Subscriptions:` a core feature of MQTT 5 which enables multiple MQTT clients to share a single subscription on the broker. It allows messages on a topic to be distributed among multiple instances of the booking service, thereby improving load balancing and fault tolerance in the system.

`Mosquitto:` lightweight open source (EPL/EDL licensed) message broker that implements the MQTT protocol versions 5.0, which we use (and also 3.1.1 and 3.1). Suitable for IoT-style communication, such as frequently exchanged data.

`Opossum:` circuit breaker for Node.js-based components that executes asynchronous functions and monitors their execution status. It is designed to fail fast and graciously prevent the system from collapsing when unexpected problems occur.

`JSON Web Tokens:` compact and self-contained way of securely transmitting information between parties as a JSON object. Our system uses them primarily for authentication.

`Replica Sets:` group of “mongod” processes that maintain the same data set. They enable redundancy and high availability for our MongoDB database. Our system uses a managed version of these via MongoDB Atlas, a service that simplifies deploying and managing the database. 


# Data Layer
`MongoDB:` well established database with a simple, flexible schema, high scalability and high performance (fast queries) at scale. Its NoSQL schema is suited to our use case.
