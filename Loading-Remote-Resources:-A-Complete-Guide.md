Many applications pull content from online servers, and this app is no exception. The following guide will step you through the design and implementation used in this app for loading resources from remote locations. 

# Data Structure Implementation

In this guide, we'll be loading Announcements. Announcements are one of several different types of information presented to the user in this application. An announcement is equipped with the following fields:

1. An identifer, assigned to it by the server's database.
2. A title.
3. A description, or body of text with markdown formatting.
4. A poster, or author of the announcement.
5. A date of creation, in an ISO string format.

### Creating the Model Class

All data models get their own class, which must conform to the `RGSDataModelDelegate` protocol. The protocol specifies the following must be defined:

* `static var entityKey: [String: String]`: A dictionary mapping a property name to that used in the ManagedObject representation in Core Data. Core Data is the persistent storage solution used with this app. Usually, key-value pairs share the same value. Some words are reserved though, and so differences crop up. Finally, every `entityKey` dictionary must contain a `entityName` key matched to the string name of the entity used with Core Data. [See more about Core Data here](https://github.com/RUGSoftEng/Winter-Summer-School-iOS/wiki/Creating-Core-Data-Entities).

* `func saveTo (managedObject: NSManagedObject)`: When saving an instance of a model to persistent storage. All properties must be saved to an `NSManagedObject` instance. 
* `init? (from json: [String: Any])`: All models must be able to initialize themselves from JSON representations.
* `init? (from managedObject: NSManagedObject)`: All models must be able to initialize themselves from a `NSManagedObject` representation.

Let's start by adding announcement properties to the class.

    class RGSAnnouncementDataModel: RGSDataModelDelegate {

        /// MARK: - Properties.
        var id, title, description, author: String?
        var date: Date?

    }

Next, we define our announcements `entityKey`:

    class RGSAnnouncementDataModel: RGSDataModelDelegate {

        //// MARK: - Properties.
        ...
    
        /// The model entity key.
        static var entityKey: [String : String] = [
            "entityName"    : "AnnouncementEntity",
            "title"         : "title",
            "description"   : "announcementDescription",
            "poster"        : "poster",
            "dateString"    : "dateString",
            "id"            : "id"
    
        ]
    }

Next, we'll implement the required `init (from json: [String: Any])` initializer. This method is supposed to take a JSON encoded data model and initialize the class from the given fields. 

Parsing the JSON form of the Announcement data model is basically the same as indexing a dictionary. The JSON is cast as a dictionary of strings to objects of type `Any`, and then we coerce them into the type we want. This type is almost always a string, or another dictionary of form `[String: Any]`. 

    class RGSAnnouncementDataModel: RGSDataModelDelegate {
    
        /// MARK: - Properties.
        ...
    
        /// The model entity key.
        ...

        /// Initializes the data model from JSON.
        /// - json: Data in JSON format.
        required init? (from json: [String: Any]) {
        
            /// Mandatory fields.
            guard
                let id          = json["_id"] as? String,
                let title       = json["title"] as? String,
                let description = json["description"] as? String,
                let author      = json["author"] as? String,
                let dateString  = json["date"] as? String
            else { return nil }
        
            self.id = id
            self.title = title
            self.description = description
            self.author = author
            self.date = DateManager.sharedInstance.ISOStringToDate(dateString, format: .JSONGeneralDateFormat)
        }
    }



Mandatory fields are processed in the `guard ... else { return nil }` clause. If any such fields cannot be initialized, the initialization fails with `nil` return. 

The keys with which the JSON dictionary is indexed are hardcoded in. These could probably be abstracted into their own dictionary, but at some point the abstractions become burdensome and this seemed effective enough.

After this, we implement the initializer for `NSManagedObject`. This object is the representation of the model returned by Core Data when the `DataManager` singleton extracts all entities carrying the `entityName` defined earlier. Extracting values is not too much different from that of initializing from JSON.

    class RGSAnnouncementDataModel: RGSDataModelDelegate {
    
        /// MARK: - Properties.
        ...
        /// The model entity key.
        ...
        /// Initializes the data model from JSON.
        /// - json: Data in JSON format.
        ...
    
        /// Initializes the data model from NSManagedObject.
        /// - managedObject: NSManagedObject instance.
        required init? (from managedObject: NSManagedObject) {
            let entityKey = RGSAnnouncementDataModel.entityKey
        
            // Mandatory fields.
            guard
                let id          = managedObject.value(forKey: entityKey["id"]!) as? String,
                let title       = managedObject.value(forKey: entityKey["title"]!) as? String,
                let description = managedObject.value(forKey: entityKey["description"]!) as? String,
                let author      = managedObject.value(forKey: entityKey["author"]!) as? String,
                let dateString  = managedObject.value(forKey: entityKey["dateString"]!) as? String
            else { return nil }
        
            self.id             = id
            self.title          = title
            self.description    = description
            self.author         = author
            self.date           = DateManager.sharedInstance.ISOStringToDate(dateString, format: .JSONGeneralDateFormat)
        }

    }

With our initializers complete, we conclude with the implementation of the `saveTo` function. 

The `saveTo` function effectively does the opposite of the `NSMangagedObject` initializer. We simply save the properties of the class to the `managedObject` instance using the keys defined in the `entityKey` dictionary.

    /// Saves all fields to the given NSManagedObject.
    /// - managedObject: The NSManagedObject representation.
    func saveTo (managedObject: NSManagedObject) {
        let entityKey = RGSAnnouncementDataModel.entityKey
        managedObject.setValue(title, forKey: entityKey["title"]!)
        managedObject.setValue(description, forKey: entityKey["description"]!)
        managedObject.setValue(author, forKey: entityKey["author"]!)
        managedObject.setValue(id, forKey: entityKey["id"]!)
        let dateString = DateManager.sharedInstance.dateToISOString(date, format: .JSONGeneralDateFormat)
        managedObject.setValue(dateString, forKey: entityKey["dateString"]!)
    } 

For the sake of brevity, this isn't shown inside the class here, but rest assured it should be simply placed amongst the other methods we already defined.

The next section will cover fetching the models from the remote location.

### Creating the Support Methods

Once you have created the appropriate classes for the data model you wish to present, you must then write the supporting methods for parsing, loading, and saving the data. Convention in this project is to attach these methods as static functions in a class extension, written in the same file. The structure is shown below.

    class RGSAnnouncementDataModel: RGSDataModelDelegate {
        ...
    }

    extension RGSAnnouncementDataModel {
    
        /// Parses a array of JSON objects into an array of data model instances.
        /// - data: Data to be parsed as JSON.
        static func parseDataModel (from data: Data, sort: (RGSAnnouncementDataModel, RGSAnnouncementDataModel) -> Bool) -> [RGSAnnouncementDataModel]? {
            ...
        }
    
        /// Retrieves all model entities from Core Data, and returns them in an array
        /// sorted using the provided sort function.
        /// - context:  The managed object context.
        /// - sort:     The mandatory sorting function.
        static func loadDataModel (context: NSManagedObjectContext, sort: (RGSAnnouncementDataModel, RGSAnnouncementDataModel) -> Bool) -> [RGSAnnouncementDataModel]? {
            ...
        }
    
        /// Saves all given model representations in Core Data. All existing entries are
        /// removed prior.
        /// - model:    The array of data models to be archived.
        /// - context:  The managed object context.
        static func saveDataModel (_ model: [RGSAnnouncementDataModel], context: NSManagedObjectContext) {
            ...
        }
    }

Now, none of these method names are enforced by a protocol. This is because they must return instances specific to each class. However, it is strongly encouraged to follow this convention if adding more content or performing maintenance.

We will begin with writing `parseDataModel` for our announcements.