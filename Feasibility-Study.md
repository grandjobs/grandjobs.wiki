## Team Grand Jobs
Ryan Walt, Douglas Wallin, Kanoa Ellis, Michael Weir

## Presentation
https://docs.google.com/presentation/d/1CxkE75nax1ucECvGfJDloUATFbUN7ZCvH232bT04Zos/edit#slide=id.g4e091a799f_0_434

## Overview
We are looking to build a mobile application that allows job seekers to search for employment based on two main things: location and skills. Starting with the skills, we plan on having a list of predefined "yes or no" questions for the user to answer as they make their account. Based on how they answer these questions, the application would automatically generate a list of "skill categories" that describes this user. Next, the user would define how close/far they would ideally like to work. We are thinking this can be represented in terms of an x mile radius from the users desired location, or possibly from a x minute drive from the user desired location. Along with this, we would ideally also like to have the user choose bus lines that they have access to. We would then be able to display jobs that are in walking distance from stops on that bus line. Another thing to note is that the user will be notified when there is a new job in there area that matches their listed skills. 

## Languages
The main language for this application is going to be written in JavaScript, because JavaScript is the primary supported language used in the React Native framework. For the layout/feel of the application we will be using HTML and CSS and for parsing information from API calls/storing information we will be working with JSON. React Native does support dropping into native platform languages such as Swift, Objective-C, and Java for optimization but we do not anticipate using these in our application.

## Frameworks, Libraries, and API's
Our client did not have any specific technologies in mind when describing the goal of the project for us so we have settled on several that we believe will be helpful. We will be working with JavaScript in the React Native framework to avoid the necessity of having to maintain two codebases (one for IOS and one for Android). By using React Native with the Node.js libraries we can simply write our app in JavaScript. Additionally, we will be using the Expo toolkit to help us have instant re-compilation of our app while testing and developing in conjunction with the Expo app. Expo also provides many useful libraries for things like push notifications which will be critical to the development of our app. Lastly we plan on using Google Maps APIs for establishing latitude and longitudes for various bus routes and the stops along those routes (more on this in the database section).

## Code Repository Organization
The code for this project will be hosted on the GrandJobs github organization. One of the important organization methods for this project will revolve around branch names and functions. Each branch name should represent the whether it is a feature or a fix, and then what that feature/fix is. Once that branch goal is reached, it should then be merged to master where everyone can pull the change. For example, if I had to add a feature that would be a login screen for the user, rather than naming the branch “Ryan,” I would give it the functional name  of: “feature/login_page.” If I was fixing a bug, a branch might look like: “fix/login_bug.” This set of rules would allow for an easy overview of all of the branches that we would have, so we can see which branch is fulfilling what purpose. 

## Preliminary Database Structure
For our database we will be using Firebase, a schemaless database built by google. Firebase stores the whole database as a schemaless JSON object which will work perfectly for the data we want to store for our app. As far as our initial design for data storage layout we will be separating the data into primarily three components: BusInfo, Users, and Employers/Jobs. The BusInfo component will store information about bus stop locations sorted by route. The Users component will store all the users and their skills, phone number, and a few other pieces of data. Finally the Employers component will hold some basic info about the employers and then info about jobs they have listed.

## System Organization
The first interaction with the database is with the employers uploading their job location to the application. This will be converted to latitude and longitude coordinates and sent to firebase for storage. Other information about the job will also be stored as well (skills, description, pay, etc...)
When the consumer uploads information about the area in which they would like to work, the database will be scrapped for the appropriate job listings within their defined area. If the user defines that they have access to bus routes XYZ, then the jobs within the area of the bus routes will also be scrapped for the user. Ideally, we would only need to access one database and one API. The API updates also would not be involved on the user end. This would be a separate script that would update the database accordingly. 
![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/Feasibilty.png "Graph")

## Development

Our application will be developed locally on our computers through react native. We will real-time compile and test our application for development using the Expo toolkit. This will allow us to create prototype-versions of our project to then be put onto our apple and android devices. The application will then be tested with sample data through Firebase and mobile interactions. JavaScript, Node.js, HTML and CSS code will be developed through the help of GitHub hosting which will be constantly tested and updated.

## Non-Trivial Requirements

### Bus Route Data
We will be using Google Maps APIs for establishing latitude and longitudes for various bus routes and the stops along those routes. This data will then be kept within Firebase. Essentially, we will create maps directions request from one end of the line to the other and transfer each stop in the resulting json response to an attribute of the bus route object in our database. This data will then be used to show a user the bus routes necessary to commute to a job posting.

### Text Analysis
Analysis of user skills and phone number, as well as employer information will be implemented using JavaScript. This information will allow employer postings to be properly matched with the skills provided by a user/job seeker. This information will also be displayed within job postings by an employer, as well as a profile for each user. Firebase makes collecting and retrieving this data simple with easy interactions to sort and pull each type of data.

### Mobile Application 
Our project requirement is to launch a mobile application that will obtain information from a user to allow them to view collected data within our database from employers that best suits the users skills. For this, we will create a production-level product that will be launchable on both iOS and android platforms. This will be accomplished through the use of Firebase and the React Native framework. 

## Wireframes
![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/questions.png "Questions")

Basic yes/no questions that the user can quickly answer to get a sense of what skills they are able to bring to an employer. This will be easier on the user to identify what they are good at (rather than just manually entering the skills that they think they have.)

![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/range.png "Range")

The user should be asked how far away they are willing to work from their home. This should be a value that the user can adjust at any time.

![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/job.png "Job info")

The user should be able to clearly see what a job description would be, along with the skills that make them qualified for that position. Contact information should also be right at the users fingertips. An ability to see where the employers location lies on the map would also be ideal.

![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/notification.png "Notification mock-up")

The application should check for new job openings at least once a day. Once a job has been found, the user should be notified of the opening. From here, the user has the option to look further into the job if they would like. 

## Division of Labor
The Division of labor within our team is going to overlay heavily. Michael and Ryan have both previously worked within mobile development and are familiar with the database aspects of the project. Given their skillset, they are suited to manage and overlook data storage through Firebase and implement this for the project. All members are in the process of learning the react native framework which leads to overlay within the basic structure of the application. This includes all back end functionality and creating the application display. Kanoa and Douglas have an interest in data and algorithm analysis in which they can both aid the team when creating the skill attribute to employer posting interactions. All members will assist in design and overall application functionality.

## Work Policies
As mentioned in our code repository organization section, we will be using our GitHub organization grandjobs for all development stages of the project. For each local development change the repository will be merged with the updated version of the application. When updated, the most recent commit will represent the most updated version of our project. Our application will not be launched during the development process and will be tested locally only.

## Test Plan
System testing will be done for all functionality/features of the application. Functionality testing will be accomplished by using the Expo toolkit to export the application onto our team’s mobile devices. This will then allow us to test functionality as well as diagnose crashing errors.

## Deliverables and Milestones

**Sprint 1**

Research React Native and the Expo Toolkit to gain familiarity.

Creation of a initial designs for login, home and both questionnaire screens/frameworks.

Sponsor critiques of framework ideas/functionality.

Discover what is the best way to conduct each feature of our application (APIs, etc).

**Sprint 2**

**Our team expects to compile a more extensive list of Sprint 2 components as we progress through Sprint 1.**

Implementation of Firebase within our application with basic data being uploaded to the database.

Advancements in design/questionnaire screens.

Research how to implement Google API to discover bus routes.

Login screen/initial load of application finished.

Creation of profiles for users/employers.

Begin skills to employer matching algorithms.

**Sprint 3**

**Our team expects to compile a more extensive list of Sprint 3 components as we progress through Sprints 1 and 2.**

Using Firebase to upload data and retrieve data to then be used within the application.

Implementation of user skills to interact with employer via matching algorithm.

Implementing Google API to gather basic bus data to then be uploaded to Firebase.

Implementing location data to be used within finding jobs posted from employers.

**Sprint 4**

**Our team expects to compile a more extensive list of Sprint 4 components as we progress through Sprints 1, 2 and 3.**

Full implementation of each “gather information” screen successfully uploaded to Firebase.

Bus route information stored within Firebase, begin figuring out how to implement this idea within the use of our application.

Using location data to tie each job posting to a location and storing this data.

Implementing a location radius to be used when locating potential job postings.

Finalizing ideas of profile skills, suggestions to user of potential skills.


**Sprint 5**

**Our team expects to compile a more extensive list of Sprint 5 components as we progress through Sprints 1, 2, 3 and 4.**

Finalizing application design scheme of all screens.

Finalizing bus route implementation.

Implementing notifications when application is unopened but running within phone background.

Finalizing all uses of Firebase. 

Further testing of all functionality to debug any problems.


