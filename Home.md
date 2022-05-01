#Welcome to subZero Inc. Wiki!!!

# packages are listed and explained below
## So far our app contains the following screens under SubZero-Inc/lib/screens/
### Splash_screen.dart
- This activity displays our logo and app name to the user.

### registration_screen.dart
- This provides an interface and functionality to allow the user sign up with various details such as their name, surname, email adrres, city and surbub which they reside, etc.

### login_screen.dart
- This provides an interface and functionality to allow the user to log into the app using a valid email and password.
- The user has an option to reset their password in case they forget it.
- If the user does not have an account, they are given the option to create an account.

### create_listing.dart
- This provides an interface and functionality for the user to create a listing by providing the name,category, description and also upload the picture of the item they want to swap.

### browse_listings.dart
- This screen shows the user the items that are available to swap. The user can scroll up and down and check all the items that are available.

## We also have the main.dart under SubZero-Inc/lib/
### This is our main function which is responsible for running our app.


# Software Architecture
## Client-Server Architecture Model
The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters called clients. Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs which share their resources with clients. A client usually does not share any of its resources but it requests content or service from a server. Clients therefore initiate communication sessions with servers, which await incoming requests.

The "client-server" characteristic describes the relationship of cooperating programs in an application. The server component provides a function or service to one or many clients, which initiate requests for such services. Services are classified by the services they provide. For example, a web server serves web pages and a file server serves computer files. A shared resource maybe any of the servers computer's software and electronic components, from programs and data to processors and storage devices. The sharing of resources constitutes a service.

whether a computer is a client, a server. or both, is determined by the nature of the application that requires the service functions. For example, a single computer can run a web server and file server software at the same time to serve different data to clients making different kinds of requests. The client software can also communicate with server software within the same computer. Communication between servers such as synchronizing data is sometimes called inter-server or server to server communication.

In the client-server model, the server is often designed to operate as a centralized system that serves many clients. The computing power, memory, and storage requirements of a server requirements of a server must be scaled appropriately to the expected workload. Load-balancing and failover systems are often employed to scale the server beyond a single physical machine.

The following are typical features of a client/server application:
1. A client program can request services from multiple server programs.
2. A client program does not need to be aware of the actual subprograms that provide a service.
3. Multiple subprograms can work together to provide the service.
4. Multiple client programs can request services from a single program.
5. A server program can provide multiple services.
6. Typically, the server program runs on a machine that is remote from the machine running the client program.

## Diagram of Client-Server Architecture
![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Client-server-model.svg/1200px-Client-server-model.svg.png)

## Types pf Client-Server Architecture.

### 1-Tier Architecture
* In the 1-tier architecture, all client/server configuration setting, user interface environment, data logic, and marketing logic system are existed on the same system. These types of services are reliable but it a very difficult task to handle because they contain all data in different variance. This architecture also contain the different layers.![](https://www.google.com/imgres?imgurl=https%3A%2F%2Fwww.perfmatrix.com%2Fwp-content%2Fuploads%2F2019%2F10%2FSoftware-Architecture-Type-1tier.png&imgrefurl=https%3A%2F%2Fwww.perfmatrix.com%2Fsoftware-architecture-and-its-types%2F&tbnid=DqbjUlxfgTUxnM&vet=12ahUKEwig9_6Lgr_3AhUNaRoKHZAaBt0QMygBegUIARDAAQ..i&docid=HoiXMGCWowJLLM&w=300&h=286&q=1%20tier%20architecture%20diagram&client=ubuntu&ved=2ahUKEwig9_6Lgr_3AhUNaRoKHZAaBt0QMygBegUIARDAAQ)


