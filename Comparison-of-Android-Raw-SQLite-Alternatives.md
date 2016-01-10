I don't mind using SQLite, but...OK, I do mind.  
It's the year 2016; Why is Google still recommending developers write SQL statements to update objects in a database?  
Because they don't have an Object Relation Mapping database?  
Also, I am guessing that ORM is the correct term.  

All I want to do is serialize a POJO to persistent storage, and deserialize it back to an POJO.  
Is this too much to ask?  
Apparently it is.  

I don't want to use raw Hibernate or Serializable.  
I want something smart and efficient, that only updates the fields that have changed, and not the entire object.

In no particular order, here are some solutions that I am looking in to, with various pros and cons listed:

    //  Realm: https://realm.io/docs/java/latest/
    //      https://github.com/realm/realm-java
    //      Lesser of the evils
    //      Pros:
    //          Required no changes to the manifest
    //          Magic happens at compile time and doesn't slow down start up
    //          Has notification events for when the object changes
    //          I believe it is SQLite backed and only updates individual fields
    //      Cons:
    //          It has limited/no support for List/Array of items
    //          It is a bit manual to set up a RealmObject w/ getters and setters
    //          getter/setter introspection limits flexibility of field names
    //          It compiles a bunch of proxy code that required setting jumbo = true
    compile 'io.realm:realm-android:0.87.2'
    //
    //  Couchbase Lite: http://developer.couchbase.com/documentation/mobile/1.1.0/get-started/couchbase-lite-overview/
    //      https://github.com/couchbase/couchbase-lite-android
    //      Pros:
    //
    //      Cons:
    //          It updates the entire object and [I think] versions every change!
    //compile 'com.couchbase.lite:couchbase-lite-android:1.1.0'
    //
    //  SnappyDB
    //      https://github.com/nhachicha/SnappyDB
    //      Pros:
    //      Cons:
    //compile 'com.snappydb:snappydb-lib:0.4.0'
    //
    //  Paper
    //      https://github.com/pilgr/Paper
    //      Pros:
    //      Cons:
    //compile 'io.paperdb:paperdb:1.1'
    //
    //  Iron
    //      https://github.com/FabianTerhorst/Iron
    //      Pros:
    //      Cons:
    //compile 'io.fabianterhorst:iron:0.5.4'
    //
    //  ActiveAndroid
    //      https://github.com/pardom/ActiveAndroid
    //      Cons:
    //          Something I read that the license is weird
    //          Slow to start up, and requires a bunch of meta-data in the manifest
    //
    //  Sugar http://satyan.github.io/sugar/getting-started.html
    //      https://github.com/satyan/sugar
    //      Cons:
    //          Similar to ActiveAndroid, close to start up and requires a bunch of manifest meta-data
    //
    //  Sprinkles
    //      https://github.com/emilsjolander/sprinkles
    //      Cons:
    //          Hasn't been updated since May 2014
    //
    //  ORMlite
    //
    //  GreenDAO http://greendao-orm.com/
    //      https://github.com/greenrobot/greenDAO
    //      Pros:
    //          Fairly low level wrapper around SQLiteOpenHelper
    //      Cons:
    //          You have to generate the Dao object schema in a separate plain java program
    //
    //  DBFlow
    //      https://github.com/Raizlabs/DBFlow
    //      
