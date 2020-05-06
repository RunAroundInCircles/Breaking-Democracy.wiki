The Echo folder holds all the information used for the Echo component. The Echo component is similar to other social medias where the player will see how their actions change the opinions of voters and other information during the election.
![echo page](https://github.com/catiel/Breaking-Democracy/blob/Nick/Screenshots/echo.PNG)
# __snapshots__
* Holds snapshot testing for Echo.

# Other Files
* EchoUI.css: Adds CSS elements to the HTML and Javascript in Echo.js.
* Echo.js: Holds the functionality for the Echo component such as rendering different social media posts.
* EchoApp.js: Renders the Echo Component.
* Echo.test.js: Testing using for Echo.js.
* EchoList.js: Renders each Echo post and creates a post on the Echo Component. 
* echo.json: Holds all the echoes possible in the game. To add a new echo simply append another event to the end in the following syntax: `{"body": MESSAGE, "name": TOPIC OF POST, "at": SENDER ,"time": TIME OF POST, "currentSprint" THE 2 WEEK INTERVAL THE ECHO WILL APPEAR IN},`.  The file can also be edited using the [Editor Application](https://github.com/catiel/Breaking-Democracy/wiki/Editor-Application)
* echoUI.css: Adds CSS elements to the HTML and Javascript in echo.js.