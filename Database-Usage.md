#Database Usage 

For cooperative annotation tasks or general management of annotations in a database, nova now supports [MongoDB](https://www.mongodb.com).

##Setup 

If you like to setup your own annotation server, you can basically need to do these 3 steps.

1. First you need a [MongoDB](https://www.mongodb.com) Server running, either on a local machine or on an external Server.
A guide on how to set up a MongoDB Server on different platforms (e.g. your local PC or an external Server) can be found in the offical [documentation](https://docs.mongodb.com/v3.2/installation/) or in  various tutorials found on google.

2. You need to create an admin or root user and enable auth. A guide can be found [here](https://docs.mongodb.com/v3.2/tutorial/enable-authentication/)

3. Thats it, now you need to add data to your database. Media, such as videos or audio files can be stored on an external source, such as an sftp server and be referred within the database. Currently the following protocols are supported (but may get extended in the future)

- sftp
- httpGet (such as Dropbox or other direct links, also needs some more testing)
- httpPost (you might to adjust the code a bit to match the parameters your dataserver requires)

To authenticate as admin within nova, you first need to click Database->Load session from database, and enter the crendentials of your server and the login/password of the admin user you created in step 2. If everything is set up properly you should see a new menu entry in Database called Database->Admin: Manage Database. You need to authenticate again with the database when you close and reopen nova to get back to the admin menu.

Within the manage database window you are able to add/delete/edit new databases (e.g. for a new corpus), and new collections (e.g. for a session within a corpus). You can add media to a session from the sources described above). Further you can assign a media type, role and userid to each media element. Users that are allowed to connect to your database can further be management with a variety of roles. 

This document will be updated with more details in the future.


### Loading


### Storing
