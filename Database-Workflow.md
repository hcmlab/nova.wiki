**This Document is outdated and will be updated soon!**

NovA now supports basic Database requests.

In general it requires a [MongoDB](https://www.mongodb.com) Server running, either on a local machine or on an external Server.

A guide how to set up a MongoDB Server on Windows10 can be found [here](https://code.msdn.microsoft.com/Mongo-Database-setup-on-6963f46f). For other systems please have a look at  the documentations. 

### Storing

Once the server is up and running, using the Database from NovA is pretty straight forward. First make sure you name the Tier you want to store accordingly. This can be done by clicking the Name of the selected tier as seen below:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/08/track.jpg)

A Window appears where you can rename your tier to your wishes:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/08/tier2.jpg)

Hit Ok and you should be good to go.

The simply select the tier (so it gets highlighted) and go to Database-> Store Tier to MongoDB.

A new window will appear:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/08/mongodb.jpg)

You can set the ip and port of the MongoDB Server. If it's running on localhost like in this example you can keep it 127.0.0.1 (The port is also the default port).

Further you can give your database a Name. E.g. if you want to store multiple tiers for a Session you can store them all in the same database.

Hit ok and on success you should be notified that your tier was stored.

### Loading

To load Tiers from a Database go to Database -> Load Tier from MongoDB.
Once again enter the Ip and Port where your MongoDB Server runs.

A dialogue will appear where you can select  the database/session you want to load the data from.

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/08/db.jpg)

Hit ok and another window will appear with the tiers you stored for the session. Select the tier and hit ok.
The annotations will now load in NovA.

### Deleting
With the Delete button you can delete the whole database, or if you selected a database you can delete single annotations. Please be aware that once deleted, they are gone forever.

All annotations might of course be stored additionally to a file on a local storage.

Please keep in mind that this is a very early version of this feature and might be improved in the future (if there is enough interest). E.g. it's imagineable to handle sessions instead of tiers, or to also link media to be automatically downloaded.


