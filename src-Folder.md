The src folder holds all the main code created by the team for the application. 

# Components
React separates different objects into components. In the case of the application, we have the following components stored in the components folder:
1. [Calendar](https://github.com/catiel/Breaking-Democracy/wiki/Calendar)
2. [Echo](https://github.com/catiel/Breaking-Democracy/wiki/Echo)
3. [Map](https://github.com/catiel/Breaking-Democracy/wiki/Map)
4. [Timeline](https://github.com/catiel/Breaking-Democracy/wiki/Timeline)
5. [Email](https://github.com/catiel/Breaking-Democracy/wiki/Email)

3 Components are outside of the Components folder:
1. MainPage
2. GoodEnding
3. BadEnding

These components are described in the **Other Files** section of this page


To switch between the components the MainPage.js uses the library React Router to switch between each components.

# Resources
Holds all images and maps used in the creation of the game.

* Email Faces: All faces used in the email component
* Maps: Each district of the country is separated into 8 regions and also added to a larger `country.svg.js` file which combines all regions together.

# __snapshots__
* Holds snapshot testing for MainPage.

# Other Files
* App.css: Adds CSS elements to the HTML and Javascript in App.js.
* App.js: The start of the application and starts MainPage.js and renders the HTML of the website.
* App.test.js: Testing using for App.js.
* BadEnding.js: Implements the Bad Ending component to display the bad ending video once the player has lost the game.
* GoodEnding.js: Implements the Good Ending component to display the good ending video once the player has won the game.
* MainPage.css: Adds CSS elements to the HTML and Javascript in MainPage.js.
* MainPage.js: Holds all data shared between components. To switch between components MainPage uses React Router which allows the user to click on buttons to switch to different components. Please see the Component section for more information.
* MainPage.test.js: Testing using for MainPage.js.
* Intro.js: Implements the Intro component to display the introduction video to the player once the page is loaded.
* Intro.test.js: Testing for Intro.js
* index.css: Adds CSS elements to the HTML and Javascript in index.js.
* index.js: Used by React and React-Dom to start the application
* serviceWorker.js: Helps with loading the application and created by react to improve performance.