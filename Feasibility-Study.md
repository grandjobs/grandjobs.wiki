## Team Grand Jobs
Ryan Walt, Douglas Wallin, Kanoa Ellis, Michael Weir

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

## Development

## Non-Trivial Requirements