The purpose of the Reader class is to receive input from the server and either print to the client or end the game. 

# Responsibilities
* Recieves input from the server
* Processes the input and either
* * Prints the string from the server to the Client 
* * Ends the game

# Functions
## run
* Listens for input from the Server.
* Stops running when it receives input from the server. 

## protocolDecoder
* runs when input has been received from the server.
* Process the string in a Switch case: 
* * If it is "*" then it prints the string from Server.
* * If it is "->" then it prints the string from server. 
* * If it is "gameLoungeRunning is false" then it ends the game. 
* * If it is none of the above, it just prints the string from the server anyways, 