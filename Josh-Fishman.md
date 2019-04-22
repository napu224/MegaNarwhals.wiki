# First Meeting with Nick Ratliff

Our first meeting with Nick was mainly about the main points and big ideas of the project that he had in mind. He had several points that he had planned for this app to be. It started with the User types. There would be an admin, which would be Nick himself, and team members which can enter in data and track their data as well. We then discussed how each call and text would be automated for categorization. These calls would be categorized into 5 different sections. The first is just friends and family. The next is Prospecting clients. These clients would be new clients that are calling the realtors for the first time. They are the potential clients that could be wanting to buy and/or sell a house. Active clients are another category. These are the clients that the realtors currently have that are in the process of buying and/or selling a house. This is often times a process that takes several months which is why this category was included. The next category is S.O.I or Past clients. These are clients that were previously helped by Nick Ratliff or his employees who might still need to contact them for various reasons. Finally, the fifth is the junk category. This is the category for numbers such as telemarketers and other spam numbers. 
Next, we talked about how to categorize these numbers. The realtors would, unfortunately, have to manually click each new number and categorize it one time. Then, it would automatically categorize it from then on out because every call made to the realtor could be categorized based on previous data. Another thing to note is that Nick wanted this app to feel similar to MileIQ which was very quick taps to get the desired output.  
We then talked about the potential outputs for this app to have. The first and second things we talked about were similar. They each were about the length of time a category moved from one to the next. Such as how long did it take for the prospecting client to become an active client. Also, we wanted to display how long it took for the active client to become a past client. Along with this, we discussed how many interactions are going into each client as well. We then mentioned that there should be a leaderboard that displays this data. Each category would be under the leaderboard and each realtor would have an interaction count listed for each respective category. They could then compare this to one another to see how they are doing with respect to other realtors in the company. 


# Architecture Assignment Meeting

Our group met to work on the Architecture assignment. Each group member took a portion of the document to type up. Then we decided that each person will present in class about their respective portions. In this meeting, I finished up the database design. All that's needed for the back end is to use the react-native code to update the database.

# React Native Code
My portion of this assignment is primarily working with firebase and react-native. Today I researched how to get the call log from iOS and Android devices. This lead to other findings that iOS and Android may require different code to run properly and interact with firebase. I then had to research how to interact with the database with each of these. I was able to find a few websites to help with each of these issues. Now I just have to discover which website will work best or perhaps combine a few tips from each.

4.07.2019
Began implementation of device call log. There needs to be permissions that are granted for the devices to access the phone's call log. Each call log is different for the different platforms. Today I worked on the Android platform.

4.08.2019
Implemented the distinction between the platforms. 
4.19.2019
Ran through several tutorials that talked about the relationship with firebase and react native. Today I attempted to set our own name, email, and password but found that it was better to instead use firebase's authentication for emails and passwords. This way we can have accesss to the user id's and also allow Firebase to verify the accounts and passwords. Now the Signup works as intended and the login works as intended. On deck, I will be attempting to implement the user's with each of their clients' numbers and the attributes of each.

4.21.2019
Our team MegaNarwhals is meeting late today to work on this some more. So far today I have added users with their respective ID's to the database. Soon I am going to work with Brian to get the number's attributes working with the numbers as intended.

# Meeting with Nick
4.08.2019
Today our group met with our client, Nick. We showed him the progress that we had made on our app since our last meeting. Before we had a very simple wireframe so we were hoping he would be impressed with our progress. He liked where our app was going and the design of it currently. We then asked him if he would like to see any changes to it so far. He gave us these tips: 
"Color code buttons to match status colors." This was perhaps his biggest critique. Our status changes color with each selection but we currently don't have a way that the user can see which selection will correlate with which color. We will be adding that color to the status buttons in an attempt to make it easier to use.
"Default to current month for leader board". The leaderboard that we have will be able to select a range between two dates. Nick mentioned that the default for this leaderboard should be the current month (from the beginning of the month until the current date).
Change "potential" to "prospecting". The word "potential" in our app should be changed to "prospecting".
SOI- This is another acronym we need to change in our app.
"Pretty up scoreboard" The scoreboard should be more fun so the users have a sense of pride when they are "winning". We mentioned having different colors and/or different trophy icons for those that are in the lead.
