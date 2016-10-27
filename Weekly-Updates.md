Sprint 1 - Week 1 - 9/8/16
This week I added the description of my project to the readme, added installation instructions to the readme, and added a description of the project wiki. I also downloaded Android Studio.
I'm looking to getting a hello world program on the built in emulator to work, as well as look for a different emulator as the built in one is slow and leaks memory.
I was blocked this week by Microsoft Visual Studios and Xamarin not working, as there were too many errors that kept popping up. Finally I just decided to move to Android Studio.

Sprint 1 - Week 2 - 9/15/16
This week I downloaded the GenyMotion emulator, which came recommended from classmates. I managed to get a "Hello World" test to be printed on the main page of the android emulator. I also added Main Menu page, Options page, and a Group Info page. From the Main Menu page I added buttons that bring the user to the Options page, and a button from the Options page to bring the user back to the Main Menu page. I also added a button from the Group Info page to bring the user back to the Main Menu Page.
This weeks top priority is creating a rough draft and hopefully implementing a database to be used throughout the program. Additionally I want to create a lazy load ListView on the Main Menu page to showcase all the groups the user is a part of. See Trello board for an example of what this will look like. 
The only thing blocking me this week is getting the database completed and working, as most of my project depends on that.

Sprint 1 - Week 3 - 9/22/16
This week I didn't get as much done as I had hoped. I met with Dobies Wednesday and finished up my database schema that I plan on using for the app. When I tried to create a new activity page for the Start Group page, I kept receiving obscure errors that said that the activity could not be found - causing the app to crash. However in the directory that holds all the activity java files, it appeared there and within the path search. I will attempt to fix this error next week and hopefully move forward with creating activity pages and linking them together with buttons. In addition, creating a scrolling listView and implementing the database are also two things I want to try and get done next week.

Sprint 2 - Week 1 - 9/29/16
This week I attempted to finish up working on the ListView with editable TextBoxes to showcase the added usernames to a group. However I found that it was much more complicated than it looked, and that many other people online found that it didn't work as well as it should. The biggest gripe was that focus would be gained and lost haphazardly when scrolling through the ListView. Because of this I am instituting two simple buttons instead. One of the buttons will add a user to the group, and the other will remove a user from the group. There will be a large TextView number to the right of the buttons that display the current number of users that will be in the newly formed group. The group size currently is limited from 2 to 10 inclusive. I also decided to use SQLite as my database instead of DynamoDB from AWS. This is because AWS was asking me for a credit card to use their DynamoDB in case I ever used more data than the free version gives. However I know I will never break through that ceiling and I didn't want to give Amazon my credit card just so I could use DynamoDB. I wrote all of the SQL commands to create the tables in a seperate java class, and am looking into ways of allowing the different activites to access all of the tables seamlessly.

Sprint 2 - Week 2 - 10/6/16
Didn't achieve much this week due to midterms.

Sprint 2 - Week 3 - 10/13/16
Didn't achieve much this week due to Fall Break

Sprint 2 - Week 4 - 10/20/16
Worked more on the database. Created objects for all tables in database and getters and setters for each. Testing different methods of implementing database hoping to find something that allows multiple activities to pull from a single database. 

Sprint 3 - Week 1 - 10/27/16
Managed to link the database to the Main Activity by adding another class in between the database and the main activity class. Tested the databases ability to work on other activities by accessing the same information and it worked. Going to update the CRUD functions and add the rest of them for use in the activities. Will also continue to add the activity pages once the database is completed.