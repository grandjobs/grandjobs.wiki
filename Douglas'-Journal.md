### 1/11/19 (0.5 hours)
Started my development journal, confirmed location and time for first meeting with sponsor

### 1/11/19 (2.0 hours)
Spent some time going through the git bootcamp. I haven't used GitHub too much previously so this is probably taking me a bit longer than it will for others, but I'm trying to learn all that I can!

### 1/15/19 (2.0 hours)
Spent an hour and a half going through the *correct GitHub tutorial (still slow going, man git is complicated). Additionally met with the team for 30 minutes to talk about some immediate goals relating to the prospectus and upcoming sponsor meeting. Spent half an hour working on some prospectus info.

### 1/16/19 (1.5 hours)
Met with our sponsor to help loosely define some goals for the app for about an hour. Then did some work on the prospectus for about another half hour (background section).

### 1/17/19 (1.0 hour)
Virtual meeting with the group to do some more work on the prospectus (finalize/review). I filled out my anticipation of growth section and did some starter work on the anticipated tooling/platforms section.

### 1/24/19 (0.5 hours)
Telephone conference with sponsor to help clear up some vague points about the major criteria for the app. Flushed out some more specific functionality goals.

### 1/26/19 (2.5 hours)
Spent some time downloading and getting familiar with several technologies, Node.js, React Native, and Expo.

### 1/27/19 (5 hours)
Spent lots of time working on feasibility study, researching React Native, Expo, and potential uses of Google Maps API's.

### 1/30/19 (5.5 hours)
Did quite a bit of project setup work today. Various tasks completed include: additional research into React Native and expo (more so the former), created a bare-bones app framework to start coding in and pushed it to GitHub, initialized our Firebase DB and did research into organizational structure for DB implementation in a React Native app, lastly started getting familiar with using Expo as a tool for development and testing. Long day....whew.

### 1/31/19 (1.5 hours)
Spent about an hour researching various aspects of React Native, then a half hour starting up a JS file to populate our DB with placeholder data.

### 2/1/19 (2.0 hours)
Did more work on the data generation file. Started integrating data from randomuser.me. Did research on data manipulation within Firebase.

### 2/3/19 (3.5 hours)
Spent about an hour and half trying to get a working Google API key (what a pain) then spent another two hours playing with Google API calls trying to extract bus route information.

### 2/6/19 (2 hours)
Met with team and discussed our application and assigned areas of focus to each member. Discussed potential issues and new ideas that can potentially be implemented.

### 2/8/19 (5 hours)
Spent many hours digging through GTFS (General Transit Feed Services) and ridetherapid.org/infoPoint webpages to implement fetch calls to pull bus stop data into our database. Did it though....finally. Currently only pulls information for the 50 for proof of concept but is easily expandable to do all routes by changing a few loop variables. I'm exhausted though so it can wait for another day. Cheers.

### 2/9/19 (1 hour)
Got the Sprint 1 report document started up with Kanoa. Got some headers laid out and tried to write as much as I could in an hour before work.

### 2/10/19 (3 hours)
Worked extensively on Sprint 1 report and Sprint 2 backlog.

### 2/12/19 (1.5 hours)
Met with sponsor for an hour to talk about current status and get a bigger picture of project goals (SUPER PRODUCTIVE MEETING :) Then had a mini team meeting afterword to talk next steps and discuss some issues with a forced merge.

### 2/13/19 (3.5 hours)
Modified dataGen.js to populate all bus routes into Firebase; next steps before merging firebase-setup include implementing error checking throughout the file and adding comments/cleaning up irrelevant portions of code. Did some research into passwords and such which evolved into research into authentication as a whole through Firebase. Next steps include further research into users/authentication via Firebase. Ran into issues checking out master with the intent of creating a scene for login testing however these issues were addressed during the course of our 2 hour team meeeting. Team should have a better more unified idea of how to merge/branch. GO TEAM.

### 2/16/19 (1.5 hours)
Spent time changing dataGen.js from spaghetti code into something readable. This involved abstracting most of the fetch calls into their own functions which returned a promise and then using those returned promises in another function. Also changed the file name to busGen.js to more accurately reflect the work actually being done.

### 2/18/19 (5.5 hours)
Really dove down into the authentication issue today. The idea was to first add users to Firebase(hence the 'add user to Firebase function' issue) but after some rudimentary research into users in Firebase it became apparent that adding an user would be integrally woven into the authentication process. Spent extensive time researching the phone authentication functionality of Firebase before realizing that it was not doable through React Native. Firebase offers drop in solutions for Android, IOS, and web so it seemed to me that the web solution being Javascript would be easily implemented in React Native. This is not the case as the Web solution requires a recaptcha supporting element which does not work in mobile development. The react-native-firebase module gives a workaround to this but the module unfortunately is not supported in Expo. After hours of reading I found that it was in the process of being added to Expo but in-process is the same as 'not available right now' so I needed to find another solution. I have found and begin to implement a workaround posted at https://stackoverflow.com/questions/51218315/does-expo-support-firebase-phone-auth/52350212#52350212.

### 2/20/19 (2.5 hours)
Met with the team for our weekly team meeting. Talked about progress we had each made updating each other on roadblocks and stuff. We then work-shopped app flow for the user setup scenes, specifically transportation information. Finished proof of concept for an user logging in via their phone. Next steps will be understanding better the solution in regards to state which seems to be a large part of logging in.

### 2/23/19 (1 hour)
Started up documentation for Sprint 2 report. Created backlog items for Sprint 3.

### 2/24/19 (2 hours)
Worked on presentation materials for Sprint 2. Talked about presentation specifics and added Sprint 3 backlog items into ZenHub.

### 2/26/19 (1 hour)
Met with sponsor to talk about project progress and raise questions about skill list. The skill list was not obtained so we talked about it for the majority of the meeting and discussed the possibility of all of us meeting up with her contact at GRCC to talk as a group.

### 2/27/19 (5 hours)
Worked on understanding login behavior and authentication persistence. Came to the conclusion that the device itself is storing some sort of data about the persistence of login and that we should probably just trust it for now to move on with development. Also made the login screens more presentable as well as learned how to extract UID and identify if an user already exists in the database. Next step is to pass UID to the account setup or homepage screen.

### 3/1/19 (3 hours)
Worked on authentication. Restructured code to check if the user exists in Firebase outside of the render function. This is necessary as the paradigm for react native states that there cannot be asynchronous code inside the render block. So I had to rework the render function to display a temporary screen 'we waiting on stuff yo' while I perform my check on Firebase then update the state variables which re calls render with the appropriate pages.

### 3/3/19 (2 hours)
Re-worked the way I check to see if an user is registered. Expanded the checks to check if an the registered variable is defined, then logically if it is whether or not it is true. This eliminated the looping behavior and should be the last large structural addition to the user authentication file. Next steps will be attaching it to the user homepage if an user is registered. This should be a minor step. The scene is already logically attached to the account setup for unregistered users.

### 3/8/19 (1.5 hours)
Spent some time merging the user authentication solution into the master branch. Ran into problems with the package-lock.json file. Had to improvise, adapt, and overcome.

### 3/10/19 (2 hours)
Wrote up parts of the Sprint 3 report. Loaded issues for Sprint 4 into ZenHub

### 3/12/19 (1 hour)
Got started on the employer side of authentication. Got stopped when considering the bigger picture of how authentication fits into the app.

### 3/13/19 (1 hour)
Team meeting with the group to discuss development progress and do some work on the whiteboard about how the separate lines of development were going to start coming together.

### 3/14/19 (3 hours)
Worked on weaving current the current job seeker authentication solution into the bigger picture. Also did work re-structuring various launch elements of the app to fit into the most recent understanding of the app's flow. Did the majority of the work for the employer authentication solution.

### 3/17/19 (3 hours)
Finished up the functionality of the employer side of authentication. Implemented a double check of the password entered and also some error messages if an invalid email address or an email address already in use is entered. Also tied the solution to land users on the appropriate pages (setup or homepage). Did most of the commenting/code cleaning however a bit more is required before merging to master.

### 3/20/19 (2.5 hours)
Met with the team for a group coding session and worked on issues between IOS and Android.

### 3/22/19 (2 hours)
Worked on weaving the authentication components into the app more. Removed the temporary signout button page that pops up if the App detects a signed in user on launch. It now correctly checks to see if that user is employer or user and then directs to the appropriate homepage. User homepage not woven in yet but will be soon.

### 3/23/19 (2.5 hours)
Completed the adding users to firebase; however currently directing to the userInfoPage, but the goal is to eventually direct them to the user homepage. The app start page also now checks correctly for a seeker user but doesn't direct them anywhere yet (lack of user homepage). Last steps before merging the branch are to clean up the code, add error checking to some inputs, and add comments. Woot.

### 3/24/19 (4 hours)
Extensively restructured the seeker authentication and minimally restructured the employer authentication to better reflect react programming paradigm and also clean code. Adding input verification to user authentication. Worked with the team to develop our presentation for Sprint 4

### 4/4/19 (1 hour)
Worked with Micheal to help teach some Firebase concepts. In the process discovered and fixed a few bugs in employer authentication.

### 4/6/19 (2 hours)
Worked on figuring out how to pass the uid of a job seeker or an employer between sub-components via props. Also added some values to the employer and seeker profiles in Firebase during account setup.

### 4/7/19 (7.5 hours)
Worked extensively on various bug fixes and Firebase data integrations. Created our poster for project day and also worked on finishing up our report for Sprint 5.

### 4/10/19 (3.5 hours)
Met with the team to discuss some Firebase topics. Also discussed desired usage/implementation of the global stylesheet. Also sorted out some location issues including a dropdown address suggestion input box (powered by Google), and also a latitude/longitude to address converter and vice versa. After the meeting I got started on writing on the skill suggestion algorithm. Mostly psuedocode as I am just trying to brute force out the functionality.

### 4/11/19 (1 hour)
Met with sponsor to review and demo app progress from a big picture standpoint. Sponsor pointed out some minor changes that needed to be made to the user account setup process. Talked about getting specific language from contact at GRCC for skills list to make an useful demonstration of skill suggestion algorithm.

### 4/13/19 (2 hours)
Spent a couple hours refactoring the skills suggestion algorithm to allow for multiple levels of matching capability. Still need to figure out a way to dynamically check all possible match levels for an user.

### 4/17/19 (3.5 hours)
Met with the team to discuss strategy for end of the road deliverables. Also talked about remaining tasks we each planned on completing before the end of the project. Did some group coding working with more places where Firebase touches both sides of the app. After the meeting did some more work on the skills algorithm.

### 4/18/19 (2 hours)
Displayed our application for project day in Kennedy. While there did some tinkering with the database during lulls in traffic around our table.

### 4/21/19 (5 hours)
Totally rewired the authentication/setup user flows to reflect the changes proposed by our sponsor at the last meeting. Took a few hours to comb through files cleaning up code, deleting redundant imports, and renamed several files to reflect the new flows.

# TOTAL HOURS: 113.5