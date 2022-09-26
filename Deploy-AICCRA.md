# Deploy AICCRA 
To perform the deployment of AICCRA on the Machete server, you must perform the following steps specified in the manual. 

## Previous tools
Prior to the execution of this manual, it is necessary that you have the data of host, username and password of the server, in the same way it is necessary to have the software called Putty


## Server Host, Username and Password

You will find the host, username and password data in the deployment server.txt file which is hosted on the #dev-marlo-aiccra slack channel. 
You will find it pinned to the channel and you can access it by go into the #dev-marlo-aiccra channel (1) and then clicking on Pinned (2) button, where the list of pinned files will be displayed. 
Finally, you just must click on the file (3).

![image](https://user-images.githubusercontent.com/17478511/192330031-1fe9234b-eef3-4cd0-85ad-2d245a64d916.png)

 
The data you will need is as follows (the rest of the file you can ignore):
•	prod host
•	prod user
•	prod pass
Note: Have this information handy because it will be requested several times throughout the process.

## Download Putty software

In case you don't have the putty software, you can download it from the following link:
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

You can select option 1 to download the installer, or just download the executable by selecting option 2

![image](https://user-images.githubusercontent.com/17478511/192330106-2ef10b41-d6c7-4f1a-9cde-60791b90c7ca.png)
 
## Configurate connection in Putty

You should open putty, you will see the following window
 
![image](https://user-images.githubusercontent.com/17478511/192330913-965a0cf4-c73f-4796-933a-d209d02bda0d.png)


To create a new connection in putty, you must enter the host (host prod) in the indicated field (1) and press the open button (2) to establish the connection.
Note: Optionally you can save this connection by clicking on the save button after having:
-	The field (1) filled with the host information 
-	The saved Sessions field filled with a custom name for your connection.
 
![image](https://user-images.githubusercontent.com/17478511/192330287-4cbffaaf-9192-4132-9cd1-635b0872a7b1.png)


## Send reset message in the AICCRA system to users

Users should be informed that the system will be rebooted (except in the case where the system is not available).
To carry out this process you must go to [AICCRA](https://aiccra.marlo.cgiar.org/), login in and go the System Admin section, located in the upper right part of the screen.
 
![image](https://user-images.githubusercontent.com/17478511/192330339-fec08afb-b4ff-444c-b80a-3eca29e7ea1a.png)


Then you must select the Notifications option in the menu on the left side.
 
![image](https://user-images.githubusercontent.com/17478511/192330376-180788c0-9147-4dff-8dcd-178c6ce193c6.png)


You must copy the content of Message #1 and paste it in the indicated text field (system reset message) (1). 
Finally, press the Send Message button (2) to send the message.
 

![image](https://user-images.githubusercontent.com/17478511/192330393-51e4d3c1-691b-4d7e-92cf-c1e9368ee616.png)


## Deploy AICCRA in server

Click the “Open” button and then a command line window will appear. If this is the first time connecting to the server, a different window asking to trust the server will show up. Hit “Yes”.

![Untitled](https://user-images.githubusercontent.com/17478511/192338003-28537e4a-ba5c-469a-a90c-a40b72b0722e.png)


Enter the provided credentials and now you will be on the server.

In Putty when you enter the server (pressing the open button in the previous putty step), the following window will appear where you must enter the password (host pass).

Note: To enter the password you must copy the text from file (in the normal way) and paste it only pressing right click in this screen.

 
![image](https://user-images.githubusercontent.com/17478511/192330632-9e4fbd39-2fa4-4e8e-ac1b-9aa6677c6cd1.png)



After entering the password, the following window appears
 
![image](https://user-images.githubusercontent.com/17478511/192330656-576616d8-3bf8-4a8c-b7c4-1db002bdc342.png)


To perform AICCRA deployment, you need to run the following command:
sudo bash home/marlo_admin/AICCRA/scripts/deploy_aiccra.sh
To run the command, you must type it and press the enter key.

Note: you may be able to find this command in the history of the last executed commands (so you don't have to type it), to access the history, just press the up key on your keyboard until you find the command.

After pressing enter you will only have to wait approximately 6 minutes, and the AICCRA deployment will have been carried out if there is no previous error in the code or server.

 
![image](https://user-images.githubusercontent.com/17478511/192330715-33f52d4b-a184-4e0c-a19d-1ec3b7cff4b7.png)



## See the tomcat log

Additionally, you can see the tomcat log obtained by the following command:
sudo tail -F /opt/tomcat-aiccra/logs/catalina.out
Note: To stop seeing the tomcat log, simultaneously press the control + c keys

In case you are asked for a password to see the tomcat log, enter the password (host pass). To enter the password, you must copy it from the text file (in the normal way) and to paste it you just have to right click in this screen.
![image](https://user-images.githubusercontent.com/17478511/192330772-819952fe-5550-4a16-9ee0-343bfbeb321b.png)
