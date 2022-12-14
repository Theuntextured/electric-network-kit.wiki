# Creating Connections

In the player character, start with a line trace from the camera, as shown:

![image](https://user-images.githubusercontent.com/69459631/207609038-52e0e8b7-d163-4598-aed5-e23d41787e24.png)

Then check that the target actor has the BP_ElectricConnectionPoint component.

Then, create a variable of type BP_ElectricConnectionPoint object reference, in my case it is called "ConnectFrom." Use a validate get and if it is valid, call "CreateConnection" to it with Other set to the newly found component, if it is not valid, set it to the found component.

![image](https://user-images.githubusercontent.com/69459631/207610035-89fa6051-3016-447d-a913-94635a4da9a5.png)
 
The connection will now be created.

# Removing Connections.

Duplicate the following nodes, changing the key bind:

![image](https://user-images.githubusercontent.com/69459631/207611159-40b36f8b-11e9-41f5-9bd5-0996fa3ce61b.png)

From the getComponentByClass call ClearConnections. 

![image](https://user-images.githubusercontent.com/69459631/207610974-56f908c3-2783-4906-a03e-c003ab24b46f.png)

All connections will now be removed.