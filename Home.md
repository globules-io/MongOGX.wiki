# Welcome to the MongOGX wiki!

>**MongOGX** is a simple JavaScript based document store/database inspired by MongoDB. It supports _local storage_ and _application data storage_ (via Cordova - [cordova-plugin-file](https://github.com/apache/cordova-plugin-file)) storage modes. It also supports encryption (via code.google.com/p/crypto-js - added to this repo).


## Supported Features

### Collections

     insert
     insertOne
     insertMany
     update
     updateOne
     updateMany
     replaceOne
     deleteOne
     deleteMany
     find
     toArray
     toJSON

### Filter Operators

     eq
     neq
     gt
     gte
     lt
     lte
     in     
     nin
     text
     regex
     mod
     all
     size
     elemMatch [no support]

### Update operators

     currentDate
     inc
     min
     max
     mul
     rename
     set
     setOnInsert [no support]
     unset

## Instantiate

    let mongogx = new OGX.Mongogx(_SELECTED_DATABASE_, _SELECTED_COLLECTION_, _OPTIONS_);	
    //_SELECTED_DATABASE_, optional, the database to select upon start, defaults to null
    //_SELECTED_COLLECTION_, optional, the collection to select upon start, defaults to null
    //_OPTIONS_, optional.

> MongOGX will create the database _SELECTED_DATABASE_ if passed and does not exist, as well as the collection _SELECTED_COLLECTION_.

### Options
    {
       storage: OGX.Mongogx.LOCAL_STORAGE | OGX.Mongogx.APP_STORAGE, //defaults to OGX.Mongogx.LOCAL_STORAGE
       format: OGX.Mongogx.FORMAT_ARRAY | OGX.Mongogx.FORMAT_OBJECT, //defaults to OGX.Mongogx.FORMAT_OBJECT
       write_concern:{
             mode: OGX.Mongogx.WRITE_DIRECT, //Only supported mode for now, default
             delay:5 //timeout before operation
       }
       encryption:false|{scheme:'AES', key:'mysecretkey'} //AES Encyption
     }

> MongOGX by default output the result of a search (_find_) as a collection (_FORMAT_OBJECT_) or as an array (_FORMAT_ARRAY_)

### Encryption

> MongOGX supports AES encryption. To write/read encrypted data, you have to declare the scheme (AES only for now) and the key, such as

     {..., encryption:{scheme:'AES', key:'mysecretkey'}}

## Getting started

     //Create instance
     let mongogx = new OGX.Mongogx();	

     //Create a db
     mongogx.createDatabase('my_project');	

     //Set as active/current db
     mongogx.setDatabase('my_project');	
	
     //Create a collection
     mongogx.createCollection('users');		
	
     //Set as active/current collection
     mongogx.setCollection('users');	

     //Insert a bunch of non normalized documents
     mongogx.insert({first_name:'Eric', age:42, sex:'male', location:{state:'ON', city:'Toronto'}, favorites:{meals:[{name:'pizza'}, {name:'pasta'}]}});
     mongogx.insert({first_name:'Tania', age:38, sex:'female', location:{state:'ON', city:'Toronto'}}); 
     mongogx.insert({first_name:'Julien', age:45, sex:'male', location:{state:null, city:'Stockholm'}});
     mongogx.insert({first_name:'George', age:55, sex:'male', location:{state:'QC', city:'Montreal'}, arts:{martial:['kickboxing', 'wresting']}});	

     let collection;

     //Find all documents given a state
     collection = mongogx.find({'location.state':'ON'});

     //Find all users older than 20
     collection = mongogx.find({age:{$gt:20}});

     //Find all males older than 20 living in Toronto
     collection = mongogx.find({age:{$gt:20}, sex:'male', 'location.city':'Toronto'});
 
     //Find all users with favorite meal matching pizza
     collection = mongogx.find({'favorites.meals.name':'pizza'});

     //Specifically target an array to match a property
     collection = mongogx.find({'favorites.meals.1.name':'pasta'});

## Cordova

> If you are using APP_STORAGE via Cordova, you must pass and wait for a callback fired when the database is ready, such as

     function onDbReady(){
           //you can now use mongogx
     }

     let options = {
          storage:OGX.Mongogx.APP_STORAGE,
          write_concern:{
              mode:OGX.Mongogx.WRITE_DIRECT, //Only supported mode for now, default
              delay:5 //timeout before operation
          },
          callback:onDbReady
     };   

     let mongogx = new OGX.Mongogx(null, null, options);  

## To do
   
     elemMatch
     Pipeline/Aggregation
     Seperate db/collections files in APP_STORAGE mode + load_concern

## Note

> Due to JavaScript limitations and my own misunderstanding of features like async await, load_concern has been removed and master resetted to v0.15. Bottom line is all data must be loaded to prevent any async state that would force to work with callbacks and/or promises which would make the querying syntax unbearable.
     


 
     