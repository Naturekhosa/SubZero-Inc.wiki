The attachments below contain the diagrams for the following views:

1.1 Logical View – State Diagram

A state diagram is used to represent the condition of the system or part of the system at finite instances of time. It’s a behavioural diagram and it represents the behaviour using finite state transitions.              
We use it to state the events responsible for the change in state (we do not show what processes cause those events) and we use it to model the dynamic behaviour of the system. Moreover, state diagrams help us to understand the reaction of objects/classes to internal or external stimuli.

![login](https://user-images.githubusercontent.com/85756239/169689597-c8ae8295-f628-48fd-82ab-8fd35fcc6029.png)
![Untitled Diagram drawio](https://user-images.githubusercontent.com/85756239/169696125-7cdbccfc-9ed5-4ec1-9077-000e9b31c040.png)

1.2 Logical View – Class Diagram

A class diagram is a type of UML design that falls under Structural Diagrams under the umbrella of UML Design Diagrams. It is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects. The purpose of a class diagram is to show the static structure of classifiers in a system. The diagram provides a basic notation for other structure diagrams prescribed by UML.      



2. Development View – Component Diagram

A component diagram, also known as a UML component diagram, describes the organization and wiring of the physical components in a system. Component diagrams are often drawn to help model implementation details and double-check that every aspect of the system's required functions is covered by planned development.     

















![WhatsApp Image 2022-05-09 at 2 38 40 PM](https://user-images.githubusercontent.com/101325069/167412718-ce9c18e6-96ca-48a3-ad48-cb48292a78a8.jpeg)
 

## Logical View
- The logical view is concerned with the functionality provided to users
- Focuses on the decomposition of the system into a set of key abstractions, namely objects and classes
- The logical view consists of the login/reg screens
- Allows users to create and browse listings
- Represented in UML using class diagrams and state diagrams

## Development View
- The development view is concerned with software administration from the point of view of the programmer
- Focuses on components: modules of classes that represent independent systems or subsystems with the ability to interface with the rest of the system.
- Represented in UML using component diagrams
- Usermodel and UserListingdModels

## Process View
- The process view is concerned with the dynamic aspects of the system, explaining the system processes and how they communicate
- Focuses on the runtime behaviour of the system
- Represented in UML using activity diagrams and sequence diagrams

## Physical View
- Activity diagrams show the workflow of a system
- Blocks represent actions
- Diamonds represent decisions
- Bars represent forks/joins of concurrent activities
- Circle represents start
- Outlined circle represents end of process
- Similar to state diagrams, but show system activities rather than object states


The App makes use of the 'userModel.dart' class in order to send and retrieve data to and from the database. It has the following attributes   
  String? uid;
  String? name;
  String? surname;
  String? username;
  String? email;
  String? province;
  String? city;
these attributes are declared in the constructor.
The class makes use of two functions, the 'toMap' and 'fromMap' 
The toMap function links all the attributes into a map to be sent to the database
The fromMap function retrieves the data from the database as a map and sets the data values to the above attributes 

The App also makes use of the 'userListingModel.dart' class in order to send and retrieve listings to and from the database. It has the following attributes   
  String? uid;
  String? listingProvince;
  String? listingCity;
  String? listingID;
  String? itemName;
  String? category;
  String? description;
  String? imageURL;
  String? listingTime;
  List<String>? subCategories;

these attributes are declared in the constructor.
The class makes use of two functions, the 'toMap' and 'fromMap' 
The toMap function links all the attributes into a map to be sent to the database
The fromMap function retrieves the data from the database as a map and sets the data values to the above attributes 
