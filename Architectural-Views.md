The attachments below contain the diagrams for the following views:

# Logical View
The logical view is concerned with the functionality provided to users and focuses on the decomposition of the system into a set of key abstractions, namely objects and classes. Swap Shop allows users to be able to create a profile (registration), in which they can use to login, create a listing as well as browse through available listings posted by other users and contact users who have listed an item they wish to swap, via a chat system. 
The logical view consists of the login and registration screens, create a listing screen, screen to browse through available listings as well as the chat system screen.

(Logical View is represented in UML using class diagrams and state diagrams)

### State Diagram
* Represent the condition of the system or part of the system at finite instances of time
* Behavioural diagram and it represents the behaviour using finite state transitions
* Use it to state the events responsible for the change in state (we do not show what processes cause those events) and to model the dynamic behaviour of the system. 
*Help us to understand the reaction of objects/classes to internal or external stimuli.

![login](https://user-images.githubusercontent.com/85756239/169689597-c8ae8295-f628-48fd-82ab-8fd35fcc6029.png)
![Untitled Diagram drawio](https://user-images.githubusercontent.com/85756239/169696125-7cdbccfc-9ed5-4ec1-9077-000e9b31c040.png)

### Class Diagram

* Structural Diagrams under the umbrella of UML Design Diagrams.
* A type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.
* Purpose: to show the static structure of classifiers in a system. 
* Provides a basic notation for other structure diagrams prescribed by UML.      



# Development View

The development view is concerned with software administration from the 
point of view of the programmer. The View focuses on components: modules of classes that represent independent systems or subsystems with the ability to interface with the rest of the system. 
Swap Shop's components allow for the user to do functionalities included in application such as create a profile (registration), login, create a listing as well as browse through available listings posted by other users. Components such as Items, the Users (Accounts), the database, etc. all combined make up for how the system works together in Swap Shop. 
(Represented in UML using component diagrams)

### Component Diagram

* Describes the organization and wiring of the physical components in a system.
* Drawn to help model implementation details and double-check that every aspect of the system's required functions is covered by planned development. 
    
![Component Diagram](https://user-images.githubusercontent.com/101630176/169707568-cab9374e-4c7e-4248-bf5b-ad6b082ee973.jpg)


# Process View
The process view is concerned with the dynamic aspects of the system,explaining the system processes and how they communicate. The View focuses on the runtime behaviour of the system. In the Swap Shop application, 

(Represented in UML using activity diagrams and sequence diagram)



### Activity Diagram

* Illustrate the flow of control in a system and refer to the steps involved in the execution of a use case. 
* Model sequential and concurrent activities using activity diagrams. Essentially, the diagrams depict workflows visually using an activity diagram. 
* Focuses on the condition of flow and the sequence in which it happens. As designers, we describe or depict what causes a particular event using an activity diagram. 
* Portrays the control flow from a start point to a finish point showing the various decision paths that exist while the activity is being executed. 

### Sequence Diagram

* Type of interaction diagram because it describes how—and in what order—a group of objects works together. 
* Used by software developers and business professionals to understand requirements for a new system or to document an existing process.
* Shows, as parallel vertical lines (lifelines), different processes or objects that live simultaneously, and, as horizontal arrows, the messages exchanged between them, in the order in which they occur. 
*Allows the specification of simple runtime scenarios in a graphical manner. 
* One of the primary uses of sequence diagrams is in the transition from requirements expressed as use cases to the next and more formal level of refinement. 
* Use cases are often refined into one or more sequence diagrams.

# Physical View

The physical view is concerned with the physical distribution of the system,as well as the physical connections between distributed parts. It depicts the system from a system engineer’s point of view. 
Swap Shop's physical connections allow for the user to do functionalities included in application such as create a profile (registration), login, create a listing as well as browse through available listings posted by other users. The physical connections include the Swap Shop application itself and the database used to store all relevant information and perform various calculations.
(Represented in UML using deployment diagrams)


### Deployment Diagram

* Used to visualize the topology of the physical components of a system, where the software components are deployed. 
* Used to describe the static deployment view of a system. They consist of nodes and their relationships. 
* Important for visualizing, specifying, and documenting embedded, client/server, and distributed systems and also for managing executable systems through forward and reverse engineering. 
* Is a special kind of class diagram, which focuses on a system's nodes. 

Graphically, a deployment diagram is a collection of vertices and arcs. Deployment diagrams commonly contain Nodes and other Notations such as dependency, association relationships as well as notes and constraints.


![Untitled Diagram drawio(1)](https://user-images.githubusercontent.com/85756239/169698234-b4cdd5c4-f90a-4738-a9a3-a9ba9eebff3d.png)
![Untitled Diagram drawio(2)](https://user-images.githubusercontent.com/85756239/169698701-5cb8399d-7ce9-46a0-8c31-bf324e4d7398.png)

# Scenarios (View)

### Use Case Diagram

A use case diagram is a graphical depiction of a user's possible interactions with a system. A use case diagram shows various use cases and different types of users the system has and will often be accompanied by other types of diagrams as well. The purpose of a use case diagram in UML is to demonstrate the different ways that a user might interact with a system; to capture the dynamic aspect of a system. Use case diagrams are used to gather the requirements of a system including internal and external influences. These requirements are mostly design requirements. Hence, when a system is analyzed to gather its functionalities, use cases are prepared and actors are identified.

![Use Case Diagram](https://user-images.githubusercontent.com/101630176/169707624-e4df71b9-e5bf-4027-800a-1a728cd6dd20.jpg)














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

