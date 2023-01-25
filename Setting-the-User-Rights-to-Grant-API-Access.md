Each user who wishes to access data through the API must be given specific permissions to do so.  These permissions are provided on a project basis.  That is, a token is specific to a single project.  To grant a user API access, follow these steps:

1. **Navigate to your REDCap home page and log in.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL1_zps291f7361.png)

2. **Click on the tab for "My Projects" and select a project for which you wish to grant access to the API**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL2_zps2e87d0e4.png)

3. **Select a "User Rights" option from the left navigation pane.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/Rights1_zpsf44dad1c.png)

4. **Click on a user name to make the User Actions balloon appear.  Select "Edit User Privileges"**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/Rights2_zps0f05a8bb.png)

5. **Click on the appropriate options for the user's access to the project data and API import/export access**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/Rights3_zpsf285947c.png)

_Remember that in REDCap versions earlier than 6.0, API exports default to 'Full Data Export.'  As strange as it seems, a user with "No Access" in the Data Export Tool may still download the complete and identifiable data through the API if API access is given.  Only in Version 6.0 and later does the API mirror data export rights._