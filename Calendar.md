The Calendar folder combines the original work of by moodydev (Please see the [Application Folder Wiki Page](https://github.com/catiel/Breaking-Democracy/wiki/Application-Folder) for more information). 

# VideoGame
Holds the different minigames a user can encounter from clicking on a calendar event.
* ShootShoot: A game based of the video game Asteroid where the place tries to destroy all the asteroids on the screen.
* TypeType: A prototype of a game used to simulate hacking.

# __snapshots__
* Holds snapshot testing for Calendar.

# Other Files
* CalendarUI.css: Adds CSS elements to the HTML and Javascript in Calendar.js and EventPopup.js.
* Calendar.js: Holds the functionality for the calendar component such as rendering the calendar and events. The calendar also allows the user to click on events to start mini-games.
* CalendarApp.js: Renders the Calendar Component
* Calendar.test.js: Testing using for Calendar.js.
* Event.js: Represents an event in the calendar. This is where users will be able to start mini-games and influence candidates.
* EventList.json: Holds all the events possible in the game. To add a new event simply append another event to the end in the following syntax: `"ID NUMBER": {"id": ID NUMBER, "day": DAY OF EVENT, "month": MONTH OF EVENT, "year": YEAR OF EVENT, "message": DESCRIPTION OF EVENT}`. The file can also be edited using the [Editor Application](https://github.com/catiel/Breaking-Democracy/wiki/Editor-Application)
* EventPopup.js: Creates the popup after the user has clicked an event button in the calendar.
* Situations.json: Holds all the situations possible in the game. A situation is used after the user has clicked an event button. The user will then be prompted with two situations he or she would like to attempt. Different situations will eventually cause different mini-games. To add a situation you follow similar syntax as events: `"ID":{"id":ID, "situation": SITUATION, "Choice1": CHOICE 1, "Choice2": CHOICE 2}` The file can also be edited using the [Editor Application](https://github.com/catiel/Breaking-Democracy/wiki/Editor-Application)