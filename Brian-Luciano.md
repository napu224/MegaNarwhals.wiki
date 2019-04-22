Brian Luciano

# First meeting with Nick Ratliff:

We talked with Nick and went over his "big vision" for the project and the priority of what functionalities he wanted more than others. Overall this project seems very doable and I see this as a fun way to learn how to learn how to build apps.

# First SCRUM meeting:

Talked about our first meeting with Nick and what he expects of us. We are looking into programming platforms to make an Android and iOS app at the same time.

# Second SCRUM meeting:

We decided to use REACT Native to code our project. We are working on splitting up the work and getting a basic UI ready for our next meeting with Nick. Along with using REACT Native we are also looking into a database that will be able to work with both Android and iOS phones.

# Second meeting with Nick

We had a basic UI to show Nick and see if he liked what we had come up with. He enjoyed our creativity and said we were getting his idea and liked our creativity with it. He basically gave us full creativity of the project and just wanted us to let him know if we had any questions about requirements and that we didn't need to have formal meetings every week at his office and that we can FaceTime if we didn't want to drive to his office. We let him know that we were going to be doing a lot of writing assignments for this class and with midterms coming up we may not be able to make much progress in the next couple weeks, but that we would let him know when we get start adding more to the app to show him.

# Third SCRUM meeting

We talked about our last meeting with Nick and how the project is coming along and how we wouldn't be able to work much because of all the assignments and midterms coming up in other classes. He understood and told us to email him when we make more progress or have any questions.

# Architecture assignment meeting

We met to complete our architecture assignment and discuss more about the overall architecture of our project. We finally agreed on a database design and what information we needed to save and why we needed it. We also have a vision for how the rest of the UI should work and are just waiting for time to implement it.

# After spring break SCRUM

We all slacked pretty hard over spring break, but I think it was much needed. This week I plan on getting a leaderboard page in order and setting up another meeting with our customer Nick Ratliff. 

# Next SCRUM meeting

Due to being sick and busy with other classes I wasn't able to work on the leaderboard page, I will have plenty of time this weekend to get a backend working at least.

# Coding the leaderboard

I spent a long time getting the backend of the leaderboard working. I had a lot of issues with formatting and getting the information to display properly. Right now I just have dummy information with a list of objects, which will be realtors, and they have a name, and number of potential, active, and past interactions. The leaderboard prints the name and order of the realtors who have the most interactions based on a button you click to be either potential, active, past, or all. There is no styling yet and I still need to figure out how I will be getting this information into the objects I need from the database.

# Refactoring the Pending and Log page

I spent a couple days re factoring the code for the log and pending page. I changed to the styling and the object used to display each item. I also changed the the structure of the page being displayed so once the database is set up, everything that needs to be displayed will be displayed and isn't hard coded anymore. Also I figured out how to expand and collapse each button to make the user experience better and that code can be used on the contact page as well. Being able to expand and collapse a button is very useful for our UI because we want each page to appear clutter less so having a lot of buttons everywhere can look messy and be discouraging for users. That's why I spent so much time trying to get buttons to be able to expand and collapse when touched. The only issue I have with the expand and collapse function is I can't seem to dynamically set the height to an undetermined height. This is fine for these pages since the only part that is going to be expanded will have a static height, but the contact page might need a dynamic height for the expand and collapse function since we don't know exactly what we will be showing as a "report" for each contact.

# Contact page

One of the largest challenges with this page is getting all of the contacts from the phone, this has been a problem because we don't know how to get permissions yet. Also, we don't know how the reporting will go for each contact yet.

# Navigation bar

We had a self implemented navigation tool created with react buttons, however I found a new, pre installed navigation tool that looks a lot better. After styling, we now have a pretty navigation bar that will help the user, only thing we need now is new icons that make sense for each page instead of the default options.

# Meeting with Nick

After a long time we met with Nick again and was able to show him all the progress we have made since showing him the basic wireframe. Some of the comments he had were to make the buttons color coded so it was easy to tell which category you were placing each interaction in, also he wanted the leaderboard page to be "prettier" which was already a plan and isn't completely styled yet anyways. We also got his input on how the reporting in the contact page should work and that can also be implemented once the database is finished.

# Contact Permissions

I was able to find code online that helped me set up contact permissions for our app. Now the user will be prompted to allow contact permissions when they first navigate to the contact page. The only issue is the app has to force restart after being allowed permissions and this isn't something I have been able to work around, but that shouldn't be a big issue. For the report of each contact we are waiting to get the database up so we can present each contacts report as best as we can.

# SCRUM Meeting

Everything seems to be coming along fine besides the database. We basically have all the functionality created that we can without knowing exactly how the data from the database is going to look. Although we have the database design all done, it is hard to tell how the arrays and other parts of the array are actually going to function. So instead of jumping the gun and implementing things we are waiting for the database to be up and running so we can test it with fully functional data.

# Database implementation

Since our original architecture assignment we noticed some issues with the design of our database so we decided to fix the design before implementing. Our original design was only storing a cumulative number of interaction types for each realtor, when in reality we needed to keep a timestamp of each interaction and then label that interaction in a certain category. We made that change and also added a status of pending for when the interaction hasn't been categorized yet. Now each contact has a log of dates and each date has rows with different timestamps and that timestamp has a status code which refers to either pending, prospecting, active, past or misc. After we finalized this design we began implementing Firebase into our code. We first focused on the database authentication for users signing in and signing up. This was done by Josh and then I met up with him to help with the implementation of the database for the pending page. We decided to do this page first since the pending page code can easily be used for the log page as well. We made good progress with storing the data correctly and got most of the code for pulling the data finished. We decided to stop for the night because it was late and we both needed to finish our developer notes by the morning. We let the rest of our team know the progress we made and Bradley said he would work on some stuff tonight and then we are going to meet up after class tomorrow to hopefully finish the database implementation.

# What is left besides the database

We ran into a major defect really late in the semester where we can't get call log information from Apple iPhones. Because of this, the main functionality of our app may not work. There is a possible work around, but it isn't pretty and we do not know if we will be able to implement it in time for our presentation. This work around would require us to give the app permission to receive all calls from the phone and be able to make calls. This way whenever a call is received by a realtor, the call will be routed through the app and we can get a single call's information and push the name, number, and timestamp to the database with a status of pending. Then, whenever a realtor would need to make a call they would have to go to the contact page of the app and initiate a call from there. Bradley is working on implementing call log permissions for Android phone's tonight and if that doesn't work we will try to go with this work around, which would be required for iPhone's anyways. However, we are just trying to get something working by the time we pass over our app to Nick on Wednesday. Fortunately, Nick doesn't plan on using our app in his company, but rather use our app as a proof of concept or minimum viable product to show a professional app developer what he wants the app to look like and how he wants it to function. 

# Final Presentation

We plan on using most of our coding presentation for the final presentation with a few edits. First, we plan on taking out the showing the code since that isn't necessary for our customer to see or understand. We also are going to have a better example video with all of our updated code and database running. We also may add a real time example where the audience will be able to see the database changing in real time. We are going to be practicing our presentation Tuesday at Presentation U.


word count: 1874