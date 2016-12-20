#Database Setup

For cooperative annotation tasks or general management of annotations in a database, nova supports [MongoDB](https://www.mongodb.com).

If you like to setup your own annotation server, you can basically need to do these 3 steps.

1. First you need a [MongoDB](https://www.mongodb.com) Server running, either on a local machine or on an external Server.
A guide on how to set up a MongoDB Server on different platforms (e.g. your local PC or an external Server) can be found in the offical [documentation](https://docs.mongodb.com/v3.2/installation/) or in  various tutorials found on google.

2. You need to create an admin or root user and enable auth. A guide can be found [here](https://docs.mongodb.com/v3.2/tutorial/enable-authentication/)

3. Thats it, now you need to add data to your database. Media, such as videos or audio files can be stored on an external source, such as an sftp server and be referred within the database. Currently the following protocols are supported (but may get extended in the future)

- sftp
- httpGet (such as Dropbox or other direct links, also needs some more testing)
- httpPost (you might want to adjust the code a bit to match the parameters your dataserver requires)

To authenticate as admin within nova, you first need to click Database->Load session from database, and enter the crendentials of your server and the login/password of the admin user you created in step 2. If everything is set up properly you should see a new menu entry in Database called Database->Admin: Manage Database. You need to authenticate again with the database when you close and reopen nova to get back to the admin menu.

Within the manage database window you are able to add/delete/edit new databases (e.g. for a new corpus), and new collections (e.g. for a session within a corpus). You can add media to a session from the sources described above). Further you can assign a media type, role and userid to each media element. Users that are allowed to connect to your database can further be managed with a variety of roles. (read to read-only access, readWrite to allow to save to the database, dbAdmin to manage the database (e.g. creating new annotation schemes) and userAdmin,that additionally is allowed to create and manage new users. Users can be added, edited and deleted. E.g. their password or email can be changed at any time. The user admin window looks like this: 

![Admin Users](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/12/adminuser.png)

# Working with Databases

In the following we will explain how to access data from a database.

## General Structure

A corpus is represented by a single database. It holds a list of recorded sessions (linked to a set of media files), a list of annotators (the people who are allowed to create annotations), a list of schemes (see last section), and a list of possible roles (a role describes the function a person adopted within the recording session, e.g. "expert" vs. "novice"). For each session an annotator can have exactly one annotation per scheme and role. Only administrators can create new schemes/roles, delete annotations of other users and assign annotation tasks to a specific user.

## Load Sessions

To start an annotation go to 'Database->Load Session'. The following dialog shows up:

![load](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova_load_session-4.png)

In the top row enter the server (for localhost it is "127.0.0.1:27017" by default) and the credentials (e.g. the admin account or an acccount that has been created by an admin). Pressing 'Connect' will establish a connection to the server (check 'Remember' to automatically connect next time). If the connection was successful you will see a list of all databases hosted by the server that the user account has been privledged rights to. If you select a database the according sessions are loaded. Now select a session and its annotations will be displayed. For each annotation scheme, role and annotator are shown. You will see a column 'Finished', which marks whether an annotation is already completed or needs further editing. The two checkboxes below the list allow to filter only your annotations ('Mine only') and only annotations that are in an unfinished state ('Unfinished only'). This helps to quickly find out which annotations need your attention. If you really want to you can delete your annotations by clicking the '-' button on the top right (no undo!). To select several annotations hold down the 'Ctrl' or 'Shift' button. In the same way you can select media files you want to display during the annotation process from list on the very right. If downloading the media files requires authentication enter username and password below the list. Now hit 'Ok' to load the selected annotation and media files. If you don't have local copies of the media files yet, they will be downloaded from the server. Depending on the size of the files this may take up a couple of minutes.

Note: you can select annotations of other users, but when you save them again they will be stored under your username and possibly override your existing annotation! You can prevent the case that you accidentally edit a wrong annotation by turning on the 'Mine only' filter.

Hint: as an admin you also get a little + on top of the annotation list. You can use this button to asign an existing annotation to another user. This way the annotation will be visible under "show mine only" when a user selects a session. In the future we plan to assign complete new tiers to users. 


## Save / Finish Annotation

To save changes in the selected tier press 'Ctrl + S'. If you are connected to a database you can store all open annotations select 'Database->Store Session' from the menu. Once you are finished you should selected 'Database->Store Session and mark as finished' (or hit 'Shift + Ctrl + S'. This will set the 'IsFinished' flag to true.