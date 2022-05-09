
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
