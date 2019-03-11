### Prepared by: Douglas W., Kanoa E., Ryan W., and Michael W.

## Introduction:
This report details the intended progress, progress reflection,  and problems encountered during Sprint 3; as well as the projected progress for Sprint 4.
## Intended Progress:
### User Info Page:
The user info page will display all of the information that the user has given to the application. Along with this, the user should be able to modify all of the information that they gave the application (Except for the phone number). 

### Finish user login pages:
Pages that still need to be added: transport type (public or car), home distance, bus distance, bus routes. Once these pages are done, the user can be lead to the main job pages. All information on these pages should also be passed to the main screens.
### Maps resize bug:
There is a bug where the map will reset itself whenever a marker is placed. Ideally we do not want this behavior in the application.

### Firebase Authentication Concepts:
Once we made the decision to use Firebase’s preexisting suite of authentication tools the next logical step was to investigate how Firebase handles authentication. The idea being that a fuller understanding of the API will help us deploy a more robust authentication solution for this project.

### Pass UID to Account Setup:
A basic skim of the Firebase authentication portal in the Firebase console revealed that the each user has a globally unique UID which is a hash code that correlates to an users authentication profile. We will be using this to identify user records in our database so we must find a way to extrapolate this to be able to pull the correct user records when somebody signs in and thusly display them the correct homepage, skills list, bus route selections, etc.

### Make the Authentication Solution “Pretty”:
After implementing a proof of concept for the user sign in via phone number next we need to make it styled to match the rest of the apps graphical design.

### Employer Info and Homepage:
Once we solidified the outlook of how an employer should see our application, we began creating and finishing up the pages for collecting information and creating a job-listing posting. Along with this we began creating the homepage displays for both the employers and job seekers. With this, we will be able to begin loading information and finalizing design.

### Add skills to application:
Our sponsor informed us that she is able to gain access to a list of skills that can be used to define our user base. We would ideally like to implement that list into the application.

	
## Progress Reflection:
### User Info Page:
The user info page is now up and running. Currently all of the user information is displayed, and when the user goes to “edit,” they are redirected to appropriate sign up page where they can change whatever information they would like. I will most likely change this in the next sprint for something a bit more practical. 

### Finish user login pages:
The users are now able to log in and give all of the information that we would need for the application. All of this information is also brought all the way to the user info page, so it can be pushed to the database with ease. This will hopefully make integrating my changes with firebase somewhat simple.

### Maps resize bug:
This was something that I decided to move past for this sprint. This bug was not something that is of major concern, and I felt my focus was to be put to better use on main concepts for now.

### Firebase Authentication Concepts:
After doing extensive research we as a team have a much better understanding of how Firebase handles user authentication especially as it pertains to react native. The paradigm for using it in a react native application is the following: user data is kept anonymized and secure in our database by simply tagging user records with their hash code(UID). In this way we as developers will be able to extract the appropriate users data by querying Firebase with the UID stored in the user object that is returned when a succesful login is made via the authentication API. Anyone who is somehow able to get access to our applications database(which is unlikely) would find themselves with records that are simply anonymous providing them no real useful information.

Something worth noting in this subsection is our lack of understanding of login persistence. In subsequent relaunches of the application after logging in the user object which contains the UID is maintained. We are not sure exactly how this happens but from research online it appears to be something built in to smartphones. The user object is unique to the device and does not appear to be built in to the actual executable so for now we have decided that this is a non-issue. We just thought this was worth noting in the case that way down the road it is something that the continued development team wishes to address.

### Pass UID to Account Setup:
This task ended up being quite simple as the UID is handed to us via the user object returned by the authentication API call. From there it was simply a matter of passing that UID between scenes to be used by the app.

### Make the Authentication Solution “Pretty”:
Styling the authentication solution to match the rest of the app was somewhat trivial. Getting the buttons to appear as desired and understanding some of the style sheets already being used by other team members produces some minor speed bumps but they were overcome. In future sprints we plan to move to a singular stylesheet to be used throughout the app instead of having a style sheet variable in each file.

### Scrum Methodology Understanding:
As we have progressed through our Sprints our understanding of the agile Scrum technique has increased. We are getting a better understanding of how to create our issues and update them accordingly in ZenHub. We have realized that issues should be small, specific, and trackable via deliverables.

### Employer Info and Homepage:
With each sprint we are finding new things we would like to include within gathering information and design. Now that we are more familiar and on the same page on the outlook of our application we have been able to progress greatly.

### Add skills to application:
Unfortunately, our sponsor was not able to provide us with the list, so we are pushing this back for a later sprint. It is unsure of when this will be, so it will most likely be added in the middle of another sprint. We do however have tentative plans to create a small script to allow us to build us a stand-in list to start demonstrating the app’s functionality and allow further testing/design decisions. 


## Problems Encountered:

### Package-lock.json:
An unexpected issue arose when trying to merge the authentication testing branch into the master branch. There were expected merge conflicts in files that had been modified such as App.js and AccountSetup.js but the package-lock.json file also had merge conflicts. This is a file that previously had never caused issues but for this merge it did. Unfortunately this file is over 8000 lines long and many of the merge conflicts were hundreds of lines long so the standard approach to dealing with merge conflicts was not going to work. We were able to get a functioning master branch by copying the package-lock file from the authentication branch, however it is unclear if this strategy will work for further merges.

### React Navigation:
We were unaware that when we would try to create a new type of navigation in our application, that this would create an issue with our existing native flux-router navigation. Luckily; when creating a drawer navigation, we found that react has an import for a drawer navigator without needing to fully commit to a drawer navigation application.

### Need for Skills List:
We are quickly approaching the time in our development where we will begin to need a list of skills to continue developing. Things like employer job creation, finalization of the user’s profile creation, the backend skill suggestion/matching algorithm, and many more will all need at least some base level skill list. As mentioned above we have tentative plans to create a small script to start building ourselves a temporary list.

## Projected Progress:

### Homepages:
We plan to finalize our designs and templates for the homepages. This will allow us to start piecing together the application.

### Employer Data:
When loading the homepage screen, we plan to have updates/notifications for the employer to begin the use of our application.

### Meetings with Sponsor and potential Employer:
We have scheduled a meeting with our sponsor and a potential employer(Cascade Engineering) to discuss next steps in development. We are looking for several things including: how employers will interact with the app, some potential skills an employer might look for to help guide us in creation/fine tuning of the skills list, and hopefully a demonstration of the apps base level functionality. We may also schedule a separate meeting with the sponsor prior to this employer meeting to help build an agenda for the meeting with the employer.

### Slider for User side:
Here we want to implement a navigation slider for the user side of the application. This will allow them to navigate to necessary pages with ease. 

### Change edit pages for user:
Currently the edit pages take the user back to the login screens. I would like for these to be separate screens that make more sense for the user to follow. 

### Template page for job info:
Create a rough template of how a job info screen may look when the user is interested in finding more.

### Polish User Authentication Pages:
Although the user authentication solution is finished and stylized it is only done at a basic level. We would still like to spend some time changing the look and feel of it a bit. Perhaps change up some of the messages and the layout of the buttons/text on the pages. This is not a priority just something we would like to have done by the end of Sprint 4.

### Create Employer Authentication Solution:
After creating the user authentication solution we now need to do the same thing for the employer. This should not be that difficult given that we already have knowledge about the Firebase authentication API and the login with email and password should not require reCAPTCHA.

### Create Add User/Employer to Firebase Function:
After finishing the employer side of authentication the next step is to create functions to translate the info gathered in account setup to Firebase records. This should be easy enough since we already have experience adding things to the database from the adventure gathering bus route information.

### Script to Create Skills List:
We want to write a small script to provide a simple interface to add skills to a temporary skill list. This will include a confirmation which does a search for partial matches in the list to prevent redundant entries.

### Lay Groundwork for Matching Algorithm:
This task is somewhat dependent on the existence of our list of skills, however we should be able to create some of the framework for the algorithm without sample data. The algorithm will be using graph theory to maintain a record of relationships of correlations between skills and then using those relationships to make suggestions to the user. Without the actual list this will most likely just be a framework.

## Update of Burndown Chart:
	
### Summary:
Below (Figure 1) is a screen capture of our burndown chart. Here we can see that we are improving with the agile methodology (especially compared to our first sprint). We can also see that there are some tasks that have not been closed out. As explained above, we are moving these issues to the next sprint.

![alt text](https://github.com/grandjobs/grandjobs/blob/master/WIKI/Capture.PNG "Burn")
_Figure 1: Sprint 1 Burndown Chart_


## Issues moved to Sprint 4:
* Upload employer data to firebase
* Maps resize bug

## Issues created for Sprint 4:
* Finalize a design for homepages
* Firebase auth for homepage data
* Create homepage welcome notifications for first load
* Slider for User side
* Change edit pages for user
* Template page for job info
* Lay Groundwork for Matching Algorithm
* Script to Create Skills List
* Create Employer Authentication Solution
* Polish User Authentication Pages

## Conclusion:
We are happy with our progress for Sprint 3. While we are still finalizing the information that we are to include in our application, we are still able to be productive and finish multiple milestones to begin working on functionality. With our weekly meetings, we are able to stay on the same page and help each other implement and finish our ideas. We plan on continuing in this direction and start working more closely in order for each of us to be satisfied with our final product.

The main objective for Sprint 4 is to get the app to a point where we can start getting employers/users involved.
