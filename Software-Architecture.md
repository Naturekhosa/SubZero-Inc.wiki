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
