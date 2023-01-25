The steps provided here to find your API's URL assume that you already have a token for your project.  Please refer to [Finding Your API Token](https://github.com/nutterb/redcap/wiki/Finding-Your-REDCap-API-Token) for instructions to get your token.

1. **Navigate to your REDCap login screen and log in.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL1_zps291f7361.png)

2. **Click on the tab for "My Projects" and select a project for which you have an API token.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL2_zps2e87d0e4.png)

3. **Click on the API link on the left navigational panel.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL3_zpscab89b87.png)

4. **Click on the link to the REDCap API Documentation.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL4_zps628a31dd.png)

5. **Select an option under "Supported Actions," such as Export Records.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL5_zpsc54d77fb.png)

6. **Your API address will appear in the place of the gray box in the image below.**  
![](http://i1369.photobucket.com/albums/ag212/somejunk5/URL6_zps01cf5353.png)  

7. **Enter the API address into either  
`redcapConnection(url=[your_url], token=[your_token])` or set  
`options(redcap_api_url = [your_url])`**