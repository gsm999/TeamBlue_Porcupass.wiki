The Porcupass extension is a Google Chrome extension that is downloadable and available to users. It is going to work by taking the email and password information from the webpage the user is on to automatically add it to the Porcupass app. It uses Javascript, HTML, and a .json manifest file. The user experience is as follows:

* The user navigates to a new webpage
* The user creates a new account for said page
* The extension pops up and auto-fills the information
* The user confirms the information is correct
* The information gets added to the app's data base for the user to have on the app

For this version, it simply takes manual input.

The UI experience is as follows:

* The user clicks the log in button, taking them to a new page that they can log in at and saves their information on their chrome account
* The user is greeted with a popup sent using an injection script that asks to add the new information to the app
* The user inputs the store name, their email, and their password
* The user confirms their information and the popup closes

Other functionality includes:

* When the user enters a new log in page, Porcupass sends a message asking if they want to add it to the app
* Porcupass sends a timed message reminding users to change old passwords