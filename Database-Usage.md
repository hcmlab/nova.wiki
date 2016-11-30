#Database Usage 

For cooperative annotation tasks or general management of annotations in a database, nova now supports [MongoDB](https://www.mongodb.com).

##Setup 

If you like to setup your own annotation server, you can basically need to do these 3 steps.

1.First you need a [MongoDB](https://www.mongodb.com) Server running, either on a local machine or on an external Server.
A guide on how to set up a MongoDB Server on different platforms (e.g. your local PC or an external Server) can be found in the offical [documentation](https://docs.mongodb.com/v3.2/installation/) or in  various tutorials found on google.

2. You need to create an admin or root user and enable auth. A guide can be found [here](https://docs.mongodb.com/v3.2/tutorial/enable-authentication/)

3. Thats it, now you need to add data to your database. Media, such as videos or audio files can be stored on an external source, such as an sftp server and be referred within the database. Currently the following protocols are supported (but may get extended in the future)

- sftp
- httpGet (such as Dropbox or other direct links, also needs some more testing)
- httpPost (you might to adjust the code a bit to match the parameters your dataserver requires)

To authenticate as admin within nova, you first need to click Database->Load session from database, and enter the crendentials of your server and the login/password of the admin user you created in step 2. If everything is set up properly you should see a new menu entry in Database called Database->Admin: Manage Database. You need to authenticate again with the database when you close and reopen nova to get back to the admin menu.

Within the manage database window you are able to add/delete/edit new databases (e.g. for a new corpus), and new collections (e.g. for a session within a corpus). You can add media to a session from the sources described above). Further you can assign a media type, role and userid to each media element.

You can manage the users that are allowed to connect to your database. 





**This Document is outdated and will be updated soon!**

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


