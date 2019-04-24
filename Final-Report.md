## Final Report
Prepared by: Michael Weir, Douglas Wallin, Ryan Walt

## Abstract:
The city of Grand Rapids is at a state where a large portion of the population is looking for jobs, while employers are also looking to hire. Unfortunately, there is an issue with connecting job seekers to employers in a fast, meaningful way. It is unclear why this issue is happening throughout the city, but there needs to be a simple way to get seekers and employers in contact with each other.

The Grand Jobs application has the goal of connecting users and employers to each other based purely on skills and location. Each user defines themselves with a set of skills, while the employer creates a job and defines the sets of skills that they desire for that position. Users are then pushed jobs that they have a “skills match” with. Employer and user data is stored using Google’s Firebase platform. We use Firebase to handle static hosting, cloud functions, our realtime database, and user authentication.

## Grand Jobs:

Our application seeks to address several issues with the current job seeker/employer paradigm. It is true there are already many existing job seeking platforms, however almost all of them have barriers to entry that prevent users to getting involved, and furthermore have levels of complexity that intimidate users to not keep up to date on their profile.

When we say barriers to entry, we are talking about things that unintentionally or intentionally filter out certain user groups. For example certain questions are asked during the profile setup for almost all of these competing applications. Questions like “Do you have a criminal record” and “Did you graduate high-school” that scare off users when they see them. From case studies our sponsor found that these questions cause many interested applicants to drop off before even finishing up due to feeling excluded even though many employers may be willing to hire applicants even if they answer those questions with the ‘wrong’ response. Additionally many applicants have little to no reading comprehension, a lack of trust with giving out their information, trouble using a computer; the list goes on.

Our application solves these problems by paring down the signup process to just a phone number and a few basic questions (what shift do you want to work and for what term of employment). We also move many things from being mandated by the account setup process to the point of contact or being optional. These things set us apart from our competition.


### React Native and Expo:

Initially we were given the freedom to create the application in whatever we deemed necessary, with the focus being mainly on Android mobile users. We decided to look into other options in order to provide our sponsor with multiple implementations of our application that would be functional for both iOS and Android devices. Our project works with JavaScript through the React Native framework to avoid the necessity of creating two code bases (one for iOS and one for Android). Additionally, we used the Expo toolkit to help us have instant re-compilation of our application while testing and developing in conjunction with the Expo application. Expo also provides many useful libraries like easily-implementable push notifications which was critical to the development of our application.

### Firebase, Back-end and Security:

For all of our backend server functions we chose to use Google’s Firebase suite. Firebase is a very cool technology that offers a plethora of server side technologies to bring a mobile app to life. They offer a free tier which made testing easy and accessible and a scalable pricing model for deployment which means that the app will be ready for production from a backend point of view. 

The Firebase suite provided us with several invaluable tools to get right into development. We utilize their realtime database in conjunction with the reactivity of React Native to display the latest synchronous data in our application. We use their static hosting functionality to store our captcha page for our phone only sign in; and we also utilize their authentication tools for both our job seeker and employer sign in solutions. Lastly in the event that this app goes to further development, Firebase offers even more tools to take this app to the next level: cloud functions, crashlytics, performance metrics, and many more

### Bus Route Data:

As one of the features of our app we allow job seekers to specify bus routes that they have access to. In the event that an user does not have a car but does have access to buses, this will allow us to match them with jobs that may be out of range from their home but in range of a bus stop they have access to.

We do this by maintaining a record of all bus stops in Firebase with their latitude and longitude sorted by the route that they are tied to. We were able to get this data via a database of public transit data located at https://transitfeeds.com/.

### Google Maps:

Google maps is used in a few different places for a few different reasons throughout our application. The first use is for the user to view where they want to set their home location on the map. This usage is also repeated later in the application with the job listings. When a user wants to view the information on a job posting, they are again able to see where the job is located on the map. Google Maps is also used for address autocomplete for both the user and employers. This helps us grab the latitude and longitude positions for any location typed into the application, and it helps us guarantee that the user will be entering a valid address. 

### Front-end Application:

The front end components are developed through JavaScript and CSS. Because we were using react native, many of the “modules” that are found throughout the application are already designed by another developer. This can be seen with things like the maps and scrollable cards. The ability to modify these modules is always available throughout CSS. 

### Performance:

Along with creating a fully functional mobile application, one of our main goals was to have a complete, dependable performance. With the completion of our functionality came the requirement that it was dependable for every user, no matter the device. Our application supports all iOS and Android devices where screen size is a non-issue. When creating our components, we wanted to make sure that all users would be able to interact with them appropriately and experience full functionality. Our fonts and component sizes are appropriately chosen in order for the majority of users to be able to experience full performance. Our login authentication and pages for both a job seeker and employer are crash-free and dependable with auto refreshing homepages and reliable navigation swiping/pressing. 

### UI Design:

With our project being a proof of concept, our application’s main focus is on functionality. We choose to have a simplistic UI and sidebar navigation. Each screen is composed of a css stylesheet that is consistent throughout the application to avoid any confusion for the user. Each screen consists of containers that are responsible for maintaining the components within a view. These containers allow the application to display properly on any device, due to the our implementation of scroll views and screen dimensions. Scroll views allow the user to scroll-and-drag through our pages which prevent any components from being cut off of a screen. Using percentage screen dimensions, our components are consistent with each sized screen such as an iPhone 4 to an iPhone X. For both the job seeker and employer, we dynamically display cards with information from our database. These can be modified and deleted through our edit and dismiss buttons. 

Specific to an employer, we created a swiper view which allows for a listing to be created through form filling and simplistic swipe navigation. Each screen requires new information to be filled out through appropriate-sized text input components. When a user approaches the skills and certification requirement views, buttons are used to provide the user with easily touchable options that are made through a pre-compiled list. Once the employer has successfully completed each form requirement, we display a view of the listing. This is the exact display that a job seeker would see if they were to discover the listing within their distance range. Lastly, the listing can be confirmed and a notification card is dynamically created on the employers homescreen. This is where the employer can remove a listing if no longer wanted.

The seekers main pages are built out of cards. These cards are always scrollable, and they server the purpose of displaying basic information. We can see an example of this with the user explore page. Each of the cards provide basic information about the job: company name, job title, location, skill match percent, etc… When the user clicks on this card, then they can view the remaining information about the job posting (including getting in contact with the employer). The same idea goes for editing the users information. 

During the account setup, the user is presented with text boxes, interactive labels, maps, and swipeable pages. While these are not the most visually pleasing elements that could have been in the application, it still meets the goal of having a function, simple UI. 

### Areas of Technical Growth:

### Michael: 

Reading through documentation on each of the technologies we used, I was able to familiarize myself enough to then grow my knowledge based on my own experiences. For example, at the initial date of the project I was unsure on how to properly use react native. While researching through documentation and other implementation uses of the framework, I was able to begin progress on the mobile application. With each sprint, I learned several new functions of react native that I did not know prior by testing, implementing libraries and trial and error. 

For the first several sprints, we focused mainly on the navigation and page layouts of each screen. I researched different types of UI and experimented with several implementations. Ultimately we decided on a sidebar navigation through the use of a react-native library.

Before this semester, I had no prior experience with JavaScript or Expo. With JavaScript being a non-compiled language, we were able to use the program Expo in order to live-demo our application. This aided the process greatly since we were able to view our application on our phones or simulators (iOS or Android) at anytime. 

Creating sprint reports and presentations as well as actively journalling all progress  made on the application has helped me develop my technical documentation skills and communication skills.

### Ryan: 

React Native is a platform that was completely foreign to me before the start of this project. Now, it is a framework that I feel very comfortable working with. I am far from being fluent with the platform, but I can definitely work through problems in an efficient manner. I now plan on using react native to develop mobile applications in the future.

One of the languages that I had very minimal experience with was javascript. Because React Native is so heavily influenced with javascript, I became very familiar with the inner workings with javascript. It is not my most prefered language, but it is now a language that I feel comfortable working in. 

Another thing that I improved on over time was git usage. I normally work with all personal projects in git, but that is only me as the only person on the repo. Working with others in this repo helped me handle merge conflicts in a much faster manner. I also now plan on using zenhub for future projects as well. It is a very powerful tool when it comes to project organization.

### Douglas:

Working on this project I have grown as a software developer a great deal. Right from the start we started working in a framework that I had no experience with: React Native. This was my first time ever developing a mobile app so not only did I have to learn about mobile applications functionality, but I also had to learn the React way of programming using components and the associate lifecycle methods. We also used Expo to work in for smooth testing and live updates which was another technology I had never used and had to get familiar with.

React Native uses Javascript primarily, which is a language I only had a base level experience with. In the course of development I became very comfortable with Javascript syntax and common functions. It is still not my preferred language but I would say that I am now capable of being a Javascript developer.

Another thing that I learned from this project was how to work with a team of developers. Previously in my coding career I had primarily worked on projects alone which is an entirely different dynamic as opposed to working on a team. Things such as role dynamics, distribution of work, and choices of technology were all things that I had to learn in the context of a group. Design choices in particular were something that I learned to do in tandem with my groupmates.

Lastly I learned a great deal about Github and the git workflow. As a solo developer I had never really used git for version control because I didn’t need to. I was able to develop what I wanted to develop, when I wanted to develop it, and how I wanted. Version control software was not necessary because I was comfortable in my own space. Working with the team on this collaborative effort I learned how to use git, make branches for different features, and make pull requests to effectively merge into a codebase developed by others without stepping on anyone's toes.

## Software Engineering Code of Ethics and Professional Practice:

### 1.01. Accept full responsibility for their own work.

Work is documented through journaling each contribution made to the project, as well as commits to the github repository. Each member of Grand Jobs acknowledges each others work contributions for each sprint completed. 

### 2.05. Keep private any confidential information gained in their professional work, where such confidentiality is consistent with the public interest and consistent with the law.

All confidential information (passwords, emails, phone numbers) gathered through our work on Grand Jobs is secured safely in our Firebase database. This is consistent throughout the application and is within public interest.
 
### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

While creating every issue, we ensured that each objective was achievable while meeting all of our requirement goals.

### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

With each new functionality, we tested possible scenarios where a user may experience issues and fixed them accordingly. The software was then reviewed and documented to show how each snippet of code works.

### 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

The source code for the project is adequately documented in order to show the solutions adopted.

### 7.04. Review the work of others in an objective, candid, and properly-documented way.

With multiple peer evaluations, we reviewed all contributions for each group member. Along with this, at least once a week we would meet and talk together on what we were working on currently and what we plan on creating. 

### 8.03. Improve their ability to produce accurate, informative, and well-written documentation.

With every sprint report, we included informative documentation that was accurate for the current state of the project.

### 8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

With the implementation of Firebase, Google Maps, React Native and Expo, we improved our understanding of each software and referenced each related documentation when needed.


## Teamwork Reflection:

Every week our team would meet for a couple hours in order to talk about what each member is currently working on and what each member wants to achieve. Along with these meetings, we were able to meet with our sponsor at least once a sprint in order to keep up to date on what functionalities are to be implemented. When we were unable to meet in person, we were in constant contact within our slack channel where all members would respond within 24 hours of a message. A lot of our success comes from the initial meetings we had together. This is where we decided where each member should focus on the project; such as Ryan on the job seeking aspects of the application, Michael on the employer aspects, and Douglas on the backend database management and login information. With allocating each member with a specific task for the project, as well as weekly whiteboard meetings, we were able to create a successful capstone project. 

## Conclusion:

This semester, Our team was able to develop a fully-functional job seeking application based solely on a user’s skills and phone number. This application includes a login for an employer to create listings and review listing replies. Utilizing the React Native framework, our application is fully implementable for both the iOS and Android devices. Utilizing the Google technology Firebase, we implemented a expandable, real-time, cloud based back-end database where all login and user information is stored and handled. With the implementation of the Google Maps API, our application retrieves the user's location based on input or a drop of a map pin. Our application is then able to show a user the distance and most optimal bus routes to a job listing. Our application is a proof of concept; where we demonstrate that with just a phone number and the most basic of profiles, you can bridge the gap of job seekers and help-seeking employers.

## Major Challenges Encountered

Most of our team’s challenges came in the beginning stages of the project. At first knowledge, our team knew we wanted to work with React Native because we saw the benefits that the framework can bring to the project as well as the benefits of becoming familiar with React Native overall. This resulted in a major learning curve for everyone, since none of us as ever worked with any similar frameworks before. The first couple of sprints were allocated to becoming comfortable with React which then allowed us to progress faster within the later sprints. 

While learning React Native, we encountered several issues such as implementation issues that are platform based (iOS, Android). Each platform requires certain features to be implemented in order to work properly. With Android having a built-in back button functionality, we had to accommodate to iOS so that both platforms can share the same features. This was then solved with our sidebar navigation, which took several weeks to fully implement due to the learning curve of different react native importable libraries. 

While creating our initial plan for each sprint, we were optimistic about the timing of each added functionality. Due to the unforeseen setbacks within each implementation, we had to plan accordingly and re-create our timeline in order to reach our goal. We learned greatly about being more conservative with our goals and working closely in order to create a successful project timeline.

## Future Work

While creating our application, we were advised to focus on the functionality rather than the user experience (ux). Our team skill sets matched with creating the functionality rather than the ux, so we were able to accomplish this goal. However, we advise that for this project the user experience would be greatly improved with a team of ux designers to create better displays and overall experience of the application. We also recommend that the employer-side of the application to be implemented in a web based form in order to increase the productivity of filtering through replies and creating job listings. 

## Keys to Success

Our team feels that the timeline of the capstone program was appropriate in order to successfully complete our project. With the early documentation (feasibility study, prospectus) assignments we were able to see the bigger picture of the project, which allowed us to allocate our time appropriately in order to our sprint requirements. We feel that with our slack channel messaging system, weekly meetings, and bi-weekly meetings with our sponsor that we were able to have all information needed in order to complete the project in the most efficient way possible. As a team, we highly recommend the use of voice calls to communicate when needed as well as group codeshares in order to work more efficiently. 
