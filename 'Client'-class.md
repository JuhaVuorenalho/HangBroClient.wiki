Each Client represents a user that can join the server, and therfore the game. 

# Responsibilities
*  Connects the user to the gameLounge.
*  Welcomes the user to the game at directs them connect a game. 
*  Connects the user to the server. 
*  Sends user input to the server. 
* *  Connect 
* *  IP address
* *  Nickname
* *  Start
* *  All letters the user submits. 
*  Receives input from the server
* * * *   
 
# Functions
## main
* Creates new Client object. 
* Introduces the User to the game. 
* Receives user input and reacts to:
* * **"Connect":** Prints out to the console"Bro, write the ip you want to connect to" and calls the function 'connect'
* * **"Login":** Prints out to the console "Bro, write your preferred nickname" and calls the function'login'. 
* * **"Exit":** Which calls the function 'closeApplication'. 

## closeApplication
* Prints out to the console "Bye bros!"
* Sends to the server that the Client should exit. 

## connect
* Requests permission to the IP address.
* Creates a new thread for the Client.

## login
* Prints out to console "You typed in your nickname:" and the nickname they typed in. 
