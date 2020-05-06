The Timeline folder holds all the information used for the Timeline component. The Timeline component records all events completed by the user. To see more information on events please refer to [User Documentation](https://github.com/catiel/Breaking-Democracy/blob/master/UserDocumentation.docx) and the [Calendar Component Wiki Page ](https://github.com/catiel/Breaking-Democracy/wiki/Calendar).

![timeline](https://github.com/catiel/Breaking-Democracy/blob/Nick/Screenshots/Timeline.png)

# __snapshots__
* Holds snapshot testing for Timeline.

# Other Files
* Timeline.css: Adds CSS elements to the HTML and JavaScript in Timeline.js.
* Timeline.js: Holds the functionality for the Timeline component such recording events performed in the calendar.
* Timeline.test.js: Testing using for Timeline.js.
* TimelineApp.js: Renders the Timeline Component.
* TimelineData.json: Used for testing the timeline in initial stages.
* TimelineEvent.js: Used to render the circle timeline events on the components. When a user clicks on event in the calendar, as described above, the timeline will add a red or green circle to the timeline depending on how well the user scored in the event.