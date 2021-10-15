Welcome to the standup-alchemy-fullstack-alchemist wiki!

# [To The Google Docs == ==> Standup Activity Log](https://docs.google.com/document/d/14lwTOZOd0abTN7Q7SUoSnPd-a4E07vCpkS1QLsUrh8s/edit?usp=sharing)

## Day 14, Sprint Retrospective
> _Written : Fri Oct 15, 2021

Benjamin Linthicum: While my application was just about completely functionally complete (perhaps some more useful commands could be added to admin), the logging and Junit testing suffered as a result of the time crunch and are the most immediately glaring flaws of my project. In terms of functionality, some of the last features added were rushed such that they were not very sanitary. “Transgressions” should probably be a one-to-one relationship between employees, but is implemented with only a single foreign key pointing to the employee (as opposed to a foreign key in both tables), and no triggers to auto-create them alongside employees (they had to be created manually through sql commands, not the java app). While their functionality once created is near-perfect, fixing these corners I cut to accelerate their development in time for presentation would be an obvious next step in the long-term maintenance of this code.

Umer Zahid: Sprint 0: Created the project0. Got some of the features done. Some validation of data needs to be reviewed and tests need to be done deeply. Next sprint I will add categories like saving or checking account. Users should get approval through email with their account number. Make a more user friendly menu. 

Justin Chang: I realized that I needed to test my project for more weird inputs that were not accounted for. Handling more different user inputs would have made my app work a lot better during presentation. Only until the very last minute, I found that I forgot default blocks for my switch cases. Next time I’ll make sure to check and look over my code more carefully.

Blake Dobbins: My project needed more unit testing and input validation. I put in a lot of time, so I don’t think putting in more is the solution. Maybe I should have reduced the scope of features the project included. I should also try to use my time more efficiently. That will come with practice as I get more comfortable coding and finding and understanding answers online. I most liked the fact that my project was meeting a real world use case. I couldn’t find any online programs that do what my project does, so people could actually find it useful. 

Jameson Wang: I think I need to polish the details in the project. Also I should write more Unit tests for the project. I also handle better input validation for example, if the field requires a number type what happens if I enter the English alphabet. Make it a project more like the production software project rather than a pet project. I need to learn more about the testing skills to ensure a better quality of the software. I hope the software have a better interface/UI.


## Day 13 Reflection
> _Written : Thu, Oct 14, 2021 : Day 14_

1. Jameson Wang: Reviewed the JavaScript knowledge points and worked on Project 2. Today I am going to study the lecture and review the lecture.

2. Blake Dobbins: Yesterday we continued to cover Javascript. I got a lot more of project 0 working. All that’s left now giving the other users additional functionality, logging and testing.

3. Justin Chang: Yesterday I finished many parts of project 0 and today I plan to finish it all up and clean up my code.

4. Umer Zahid: Yesterday I worked on the admin user account of project0 and completed that part. Today i am planning to finish testing

5. Benjamin Linthicum: Yesterday I completed many aspects of Project 0, including registration and login functions. Today, I simply need to modify those parts to add encryption, and then complete some of the other functions like bank account approval, bank account creation, transfering funds, etc. 

6. Sam Zirbel : Yesterday I greatly improved the functionality of my Project 0. Today I hope to finish the last few topical aspects of the project.


## Day 12 Reflection
> _Written : Wed, Oct 13, 2021 : Day 13_

1. Jameson Wang: Worked on Project 0. Today I am going to complete and test more of Project 0.

2. Blake Dobbins: We went over HTML, CSS and a little bit of Javascript yesterday. I built a lot of the part of project 0 that handles the tables other than users. Today I’ll work on finishing them up and hopefully start working on the additional functionality of the other two types of users.

3. Justin Chang: Yesterday I worked more on project 0 and today I will do the same.

4. Umer Zahid: Yesterday during stand up found some exceptions in project 0. I fixed them after the stand up . today plan is to do testing and complete the rest of project for presentation.

5. Benjamin Linthicum: Yesterday, I did a lot of work on the controllers for project 0, creating a general skeleton of it that needs to be filled in with service implementation. Today, I will do more of project 0.

6. Sam ZIrbel : Yesterday I worked on the user login functionality of the application; New user, delete, etc. Today I hope to complete all the functionality of my application.


## Day 11 Reflection
> _Written : Tue, Oct 12, 2021 : Day 12_

1. Jameson Wang: Reviewed the Quiz 2. Worked on Project 0. Today, I am going to study the lecture and continue to work on Project 0.

2. Blake Dobbins: I reviewed week 2 material more in preparation for yesterday’s interview practice. I also finished setting up user instantiation. Today I’ll work on filling out the functions users can call to act on the database.

3. Justin Chang: Continued working on project 0 and reviewed things I didn’t feel comfortable with from one on ones. Today I’ll keep working on the project.

4. Umer Zahid: Yesterday I worked on project0. Today planning to work on it again.

5. Benjamin Linthicum: Yesterday I continued work on connecting my database to my java application. Today, I will have to complete that and then implement the logging and testing.

6. Sam Zirbel : Yesterday I have worked on linking my database with with my java application.  I have also started some test coverage.  Today I plan to complete at least one table link with its associated methods.


## Day 10 Reflection
> _Written : Mon, Oct 11, 2021 : Day 11_

1. Jameson Wang: Worked on Project 0. Connected the database. Review the knowledge on the classes. Today I am going to continue to work on Project 0.

2. Blake Dobbins: I redid a lot of project 0 to more clearly fill a 3 layer architecture. I built what might be the first iteration of tables in my database. I also reviewed all the material for week 2 on Revature pro.

3. Justin Chang: On Friday I studied the lecture material for the past week and also worked on project 0. Today I will continue working on project 0.

4. Umer Zahid. Yesturday God blessed me with baby. But it kept me in hospital on weekends. Couldn't do much related to project. Try to make it up today

5. Benjamin Linthicum: Continued work on project 0, finishing the classes and the overall design of the Java portion. Need to implement the controllers and service parts. 

6. Sam Zirbel : I have studied and prepared for the one on ones.  Additionally I went and studied more on the DAO development model for use in the project.  I then worked on designing my tables and application on paper.  Eventually I decided that I would have to limit the features that were creeping in.


## Day 9 Reflection
> _Written : Fri, Oct 08, 2021 : Day 10_

1. Jameson Wang: Worked on Project 0, used regular expressions to validate the username and password. Today, I am going to write SQL to create tables for the database.

2. Blake Dobbins: We continued learning SQL and listened to another batch’s presentation on their project 3. I did a little bit more work on Project 0 with the flex time we had at the end of the day. I plan on getting most of the project done this weekend so that next week I can just resolve whatever problems I run into with help. 

3. Justin Chang: Yesterday I created the relational database for project 0. Today I will figure out how to connect it to java programs.

4. Umer Zahid: yesterday i worked on a sql database. I created all the database tables. Today I am planning to work on jdbc.

5. Benjamin Linthicum: Started work on the database for project 0.

6. Sam Zirbel : Yesterday I worked on project zero and creating some data storage objects.  I also looked into logging functionality and file streams.  Today I plan to start linking my project with the postgres Structured English Query Language database.


## Day 8 Reflection
> _Written : Thu, Oct 07, 2021 : Day 9_

1. Jameson Wang: Studied the SQL for the demo database. Going to design and create a database for Project 0. Today I am going to study the lecture content and create a database for Project 0.

2. Blake Dobbins: We studied SQL and cloud computing. I started working on adding logging to the project but ran into some issues that I will try to resolve today. 

3. Justin Chang: Yesterday I planned out my relational database for project 0 and reviewed some of the lecture on SQL. Today I will start working on creating that database.

4. Umer Zahid: Yesterday I added  logging methods to my project. Review some SQL commands. And study the material related to SQL. Completed the QC assessment test. Today again I am planning to study material and work on a project.

5. Benjamin Linthicum: Reviewed the material on SQL, and am planning on starting work on my project 0 database.

6. Sam Zirbel : Yesterday I discovered that with the Jupiter JUnit that the test cases are not seen if declared public - use of the void modifier by itself got them running eventually.  I also reviewed the end of the lecture where we started working with SQL.  Today I plan to create a separate project branch and work on completing a version of the project without TDD.


## Day 7 Reflection
> _Written : Wed, Oct 06, 2021 : Day 8_

1. Jameson Wang: Read the Revature Pro course content. Worked on Project 0. Today I am going to study the lecture and continue to work on Project 0.

2. Blake Dobbins: We did one on ones, so I reviewed material and worked on project 0. A lot of it is now needs to interact with the database in some way. We also did a couple hackerrank challenges and made an aws account. Today I plan on taking notes and adding logging to the project.

3. Justin Chang: Yesterday I worked on the JUnit tests for project 0 and today I will work on creating the service layer.

4. Umer Zahid: Yesturday i was preparing for one on one. Then i was reading about JUnit testing. Wrote some code but still need more to learn on it as it looks like not much comfortable. Today plan is to study SQL and build some project code on it. 

5. Benjamin Linthicum: Started work on Project 0, designing the classes as well as starting JUnit testing for it.

6. Sam Zirbel : Yesterday I worked on refreshing myself on the Git commands and documenting them on my project wiki for easier future reference.  I also searched to see if there was a way to run a Test to check if a certain class extends another.  Also, a lot of studying of previous training material occurred and I believe I have memorized how to create personalized exceptions in java. Today I plan to begin TDD for the project’s scanner.


## Day 6 Reflection
> _Written : Tue, Oct 05, 2021 : Day 7_

1. Jameson Wang: Worked on Project 0 and reviewed the lecture content. Going to study the lecture today and experiment with the coding projects in the demo on Github.

2. Blake Dobbins: Yesterday was a QC day, so we had interview practice and took a quiz. Afterwards we took notes on JUnit and logback. 

3. Justin Chang: I spent the day reviewing and practicing the lecture material as well as planning my project 0 more.

4. Umer Zahid: Prepare for QC. practice the log4j and JUnit. Watch videos and read material related to Log4j and Junit. My Internet service was acting up so i have to rely on my cellphone hotspot which kept me to work on project. Today planning to work on project and will study the lecture.

5. Benjamin Linthicum: Reviewed the lecture recording afterwards to catch a few important details I missed for building my demo.

6. Sam Zirbel : I have reviewed some of my mistakes from the QC meeting in an attempt to better answer questions in the One-On-One meeting.  Learning about Testing and TDD this past day caused revision of my initial testing notes - from herein I am going to focus more on working on project aspects touched on in class rather than going out of my way for things that have not.


## Day 5 Reflection
> _Written : Tues, Oct 05, 2021 : Day 7_

1. Jameson Wang: Searched how to store passwords. Worked on Project 0. 

2. Blake Dobbins: After the group meeting, we listened to a presentation from Revature’s chief product officer. Then, I did some challenges on hackerrank and reviewed the material from the week through revature pro. Also learned about Java factories and singleton classes. 

3. Justin Chang: I got my timesheet set up and filled out. Then I spent the rest of the day studying the lecture material.

4. Umer Zahid: Worked on the project: create classes for Admin portal, customer portal and employee portal. Try to add some method although they are not completed yet. I was stuck with database. Then watch videos on PostgreSQL.

5. Benjamin Linthicum: Did some independent research on Factory and Singleton design patterns. Additionally, I finally figured out how to fill out my timesheet.

6. Sam Zirbel : On this first Friday of the Revature training I read on what Factory and Singleton design patterns entailed.  Additionally I continued learning about TDD and trying to figure out the compatibility with Spring.  Over this past period I also prepared for the QC meeting that will be Today, Monday.


## Day 4 : 

1. Jameson Wang: Review the last days course content. Worked on Project 0. Today I am going to study the lecture and continue work on Project 0.

2. Blake Dobbins: In class we went over control flow, memory, Strings, throwables, abstract classes and interfaces. We also did a couple demos on control flow and throwables. Work on the project will start when I’m more capable.

3. Justin Chang: Yesterday I reviewed some past lecture material and also worked on the kanban board for project 0.

4. Umer Zahid: I read about scanner class and create customer class for project. I read the whole lecture again for brainstorming. Today i am planning to work on kanban board.

5. Benjamin Linthicum: Reviewed the material on exceptions, errors, and try/catch independently. Am anticipating learning about Java’s database connectivity before designing project 0.

6. Sam Zirbel : Yesterday I worked on reading documents in order to figure out TDD in java, this was instead of the previously planned code snippet regarding the scanner class which we talked about yesterday.  Today I plan to continue to flush out the mechanics of a java TDD.


## Day 3

1. Jameson Wang: Studied on the Revature Pro. Worked on Project 0. Today I will continue to work on Project 0. Study on the Revature Pro.

2) Blake Dobbins: Yesterday we completed the names.txt assignment through Git. We were assigned Project 0 and learned more about Java, especially classes and how they interact through inheritance.

3. Justin Chang: Reviewed the project 0 requirements and read up on password encryption. Today I will practice coding and work on making the kanban board for project 0.

4. Umer Zahid: I setup Kanban on git. Made the first page of bank page. Today i am planning to build open account page.

5. Benjamin Linthicum: Refreshed my memory on some of the intricacies of classes and object oriented programming.

6. Sam Zirbel : Yesterday I was started looking into the java scanner class and started setting up the kanban board, brainstorming on the project, and outlining different deliverables.  Today I plan to start work on a project code snippet using the scanner class.


## Day 2

1. Jameson Wang: Review the content of the course yesterday. I am going to learn today’s course and work on Project Zero.

2. Blake: Took notes on the lecture about basic Java components and Git. 

3. Justin Chang: Reviewed the lecture about classes, methods, and github commands.

4. Umer Zahid: On day 2, I created my first JAVA program. read about the Git. create Hackerrank account. Did my first challenge in HackerRank. I also read about different Agile Frameworks (Scrum, Kanban, and ScrumBan). Today we are getting project so i am planning to read about it and some programming.

5. Benjamin Linthicum: Listened to the lecture, refreshing my memory on some of the quirks of Java and its syntax.

6. Sam Zirbel : Yesterday I reviewed my notes from class, and then I searched around for other information on the SDLC and found the MIT open courseware website and started watching one on agile development.


## Day 1

1. Jameson Wang: Install all the software on my machines. Reviewed Agile Software Development.

2. Blake: Also installed all software, and took notes on Tim's presenation of the SDLC

3. Justin Chang: Learn about SDLC and install software

4. Umer Zahid: I also installed the VS Code, Java SDK, Maven and also set the environment variables from the system.

5. Benjamin Linthicum: Installed the necessary software. 

6. Sam Zirbel : We Learned about SDLC and that evening I installed all the necessary software listed.  Additionally I began setting up revature specific items such as my email : samuel.zirbel@revature.net