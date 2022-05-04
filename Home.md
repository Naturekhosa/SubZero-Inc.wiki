#Welcome to subZero Inc. Wiki!!!

# packages are listed and explained below
## So far our app contains the following screens under SubZero-Inc/lib/screens/

### Account_details.dart
- This activity allows a user to click an view their account details, listings, reset password or logout. It contains the Account Details Button which redirects the user to a page where they will be able to view and edit their account details, the user can also upload a profile picture. The will be "Your Listings" Button which redirects the user to a page where they will be able to view and edit the listings which they have created. There will also be a reset password button to allow the user to reset their password for security purposes. 

### details_screen.dart
- This activity is for display the details of a listing.

### forget_password_screen.dart
- This activity is for resetting the password in case a user forgets it.

### Splash_screen.dart
- This activity displays our logo and app name to the user.

### registration_screen.dart
- This provides an interface and functionality to allow the user sign up with various details such as their name, surname, email address, city and suburb which they reside, etc.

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

In the client-server model, the server is often designed to operate as a centralized system that serves many clients. The computing power, memory, and storage requirements of a server requirements of a server must be scaled appropriately to the expected workload. Load-balancing and fail-over systems are often employed to scale the server beyond a single physical machine.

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
* In the 1-tier architecture, all client/server configuration setting, user interface environment, data logic, and marketing logic system are existed on the same system. These types of services are reliable but it a very difficult task to handle because they contain all data in different variance. This architecture also contain the different layers.

![](https://www.perfmatrix.com/wp-content/uploads/2019/10/Software-Architecture-Type-1tier.png)

### 2-Tier Architecture.
* 2-tier architecture provides the best client/server environment that helps to store user interface on the client system and all the databases is saved on the server machine. Business logic and database logic are existed on the client otherwise server, but they are required to be maintained. When data logic and business are gathered on the client terminal then it is known as "fat client thin server architecture". but if Business logic and Data Logic are controlled at the server machine then it is known as "thin client fat server architecture".

![](https://www.softwaretestingclass.com/wp-content/uploads/2013/01/two-tier-architecture.png)

In this architecture, client and server machines are connected directly incorporation because if the client is firing any input for server terminal then in between should not any intermediate. So it delivers the output with the fastest rate and to ignore misunderstanding between the other clients. For example- online ticket reservations program, in which 2-tier architecture is used.

### Benefits are.
* Easy to design all applications
* Maximum user satisfaction
* Implementation of homogeneous environment.
* Best performance.

### Limitations are:
* Poor performance due to grow number of connections of each user.
* Less security.
* All clients are totally dependent upon the manufacture's databases.
* Less portability means this architecture is totally dependent upon the particular database.


### 3-Tier Architecture.
* In this 3-tier architecture, middle-ware is needed because if client machine sends the request to server machine then firstly this request is received by middle layer, and finally this request is obtained to server. So, firstly response of server is received by middle layer the it is obtained to client machine. All data logic and business logic are stored on the middle-ware. Due to use of middle-ware, to improve its flexibility and deliver excellent performance.
![](https://www.guru99.com/images/1/091318_0745_DBMSArchite3.png)
* 3-tier architecture is divided into 3 layers such as presentation layer (client tier), Application layer (Business tier) and database layer (Data tier). Client machine handles the presentation later, and finally server machine takes care pf database layer.

Benefits are:
* Best performed data integrity.
* Improved security to 2-tier architecture.
* Hide database structure.

Limitations is:
* To increase complexity of communication in between client and server because in which middle-ware is also used.

### N-tier Architecture.
* This architecture is also known as the "Multi-tier architecture", so it is scaled form of 3-tier architecture. In this architecture, entire presentations, application processing, and data management functions are isolated from each other.

### Benefit is:
* It delivers the flexible and reusable applications.

### Limitations is:
* Harder to implement because it uses the complex structures






