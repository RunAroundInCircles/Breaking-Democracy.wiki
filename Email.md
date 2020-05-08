The Email folder holds all the information used for the Email component. The Email component gives the player instructions on what to do next and will add more story as the player progresses.

![email](https://github.com/catiel/Breaking-Democracy/blob/master/Screenshots/email.PNG)

# __snapshots__
* Holds snapshot testing for Email.

# Other Files
* EchoUI.css: Adds CSS elements to the HTML and Javascript in Echo.js.
* Email.js: Holds the functionality for each individual Email
* EmailApp.js: Renders the Email Component.
* Email.test.js: Testing using for Email.js.
* EmailList.js: Renders each email and creates a list of emails on the Email Component. 
* EmailList.json: Holds all the emails possible in the game. To add a new email simply append another event to the end in the following syntax: `{"currentSprint": "WHEN EMAIL SHOULD BE RENDERED", "sender": "SENDER", "senderEmail": "EMAIL", "ccsEmail": "EMAIL", "title": "TITLE", "favorited": "False", "pinned": "False", "id": "ID", "body": "BODY", "face": "PATH TO IMAGE"},`.  The file can also be edited using the [Editor Application](https://github.com/catiel/Breaking-Democracy/wiki/Editor-Application)
* EmailReader.js: Renders each individual email and the face image associated with the email
* EmailUI.css: Adds CSS elements to the HTML and Javascript in Email.js.

# How to add email icons:
* You will need to add a little code in both Email.js, EmailReader.js and EmailList.json
* import the image in Email.js and EmailReader.js
* In both files add the path to the picture to the url list at the top of the files.
* In the json file add the path in the face property.
*In both the javascript files add to the if statement in the renderImage Method:
    
   `  else if (this.props.face == url[/*current number*/]){
			return (
				<div>
					<img className="sideImage" src={/*import of picture */} alt="face"/>
				</div>
			);
		}
`