Each Client represents a user that can join the server, and therfore the game. 

# Responsabilities
*  Connects the user to the gameLounge.
*  Welcomes the user to the game at directs them connect a game. 
*  Connects the user to the server. 
*  Sends user input to the server. 
* * * *  Connect 
* * * *  IP adress
* * * *  Nickname
* * * *  Start
* * * *  All letters the user submits. 
*  Receives input from the server
* * * *   
 
# Functions
## main
* Creates new Client object. 
* Introduces the User to the game. 
* Receives user input and reacts to:
**"Connect":** Asks for the user to input IP adress( which is given directly by the server creator) and connects to the given IP address.  
**"Login":** Asks user to input a preferred nickname, and sends it to server. 
**"Exit":** Which exits the user from the Client. 

## closeApplication
## connect
## login
