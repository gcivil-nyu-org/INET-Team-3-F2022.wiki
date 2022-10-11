## High Level Context Diagram

![SE Context Diagram (2)](https://user-images.githubusercontent.com/91228559/194976260-c0dbfdea-da6b-4718-87a1-0c680e11247d.jpg)

## User personas

### User
In our program, users are people who are either novice or experienced bikers and are interested in organizing or attending biking events in NYC. Users can register on our application and manage their personal information. Users can make new connections and can discuss with those connections about different events. Users can also log their workout activity and share it with their friends. Users can also view information related to bike lanes, bike parking and vehicle collisions in NYC.

### Administrator
The administrator needs to continuously monitor posts and comments on the discussion forum and should take appropriate action against posts that are either reported by other users or are inappropriate for our application.
 
## Epics

### 1. Account Registration and Management - User
* As a User, I want to be able to create an account by providing an email address, username and password.
* As a User, I want to be able to log into my account using my username and password.
* As a User, I want to be able to reset my account via email if I forget my password or username.
* As a User, I want to be able to create, edit, and update my account profile.


### 2. Create and attend biking events - User
* As a User, I want to be able to create public and private biking events and add details about the events such as date/time and location.
* As a User, I want to be able to see all the events happening nearby me on within a certain radius on a feed and on a map.
* As a User, I want to be able to flag events which I am going to attend.
* As a User, I want to be able to see all events that I have been invited to and/or that I am planning to attend.
* As a User, I want to be able to communicate about the event with the creator or with other participants in the comments section of the event page.
* As a User, I want to be able to report any public events that appear to be illegitimate, in that they lack critical information such as date/time location, and that the event creator refuses to update with critical information

### 3. Socialize with friends - User
* As a User, I want to be able to add friends by username.
* As a User, I want to be able to look at my friend’s list in my profile.
* As a User, I want to be able to invite friends to the events I created.


### 4. Log and review workout activity - User
* As a User, I want to log information about how far I've biked
* As a User, I want to log information about how long I've biked
* As a User, I want to view stats about how long and how far I've biked over a specific time period
* As a User, I want to share my workout activity with my friends.


### 5. Use discussion forum - User
* As a User, I want to be able to answer any questions that Users or bikers new to the city may have. 
* As a User, I want to be able to review any locations where I've biked or flag any issues that bikers may face in a certain area
* As a User, I want to be able to report any posts/comments that are inappropriate for the forum (either because they are spam or because they are offensive)

### 6. Report lane issues - User
* As a User, I want to be able to report information on any issues I’ve encountered while biking, including location, time, and a brief description


### 7. Access data on NYC bike lanes, bike parking, Citi Bike stations, and vehicle collisions - User
* As a User, I want to know where bike lanes are in NYC
* As a User, I want to know about free places where I can park my bike in NYC
* As a User, I want to know about any areas of the city that have experienced a higher than normal frequency of vehicle collisions involving bikes
* As a User, I want to know the location of Citi Bike stations where I can pick up/drop off Citi Bike rentals


### 8. Moderate Posts - Administrator
* As an Admin, I should be able to pin certain posts that answer specific questions or comments around a specific topic.
* As an Admin, I can review comments and posts that users have reported and, if necessary, remove inappropriate posts.


### 9. Moderate Events - Administrator
* As an Admin, I should be able to review events reported by Users to confirm whether they appear to be legitimate events
* As an Admin, I should be able to remove events reported by Users if they are deemed to have been created by spam or bot accounts, or if they are otherwise illegitimate


### 10. User Management - Administrator
* As an Admin, I can communicate with Users who have questions about the app’s functionality, who have reported issues with the app, who have reported other User posts/comments, or who have had reports filed against their posts/comments
* As an Admin, if a User is continually publishing spam or inappropriate posts/comments to the discussion forum or to other Users’ pages, I can restrict or disable their account

