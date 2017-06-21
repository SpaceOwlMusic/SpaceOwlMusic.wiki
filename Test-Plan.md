**Test Plan**

*Website Space Owl Music*

Version: 1.1

Date: 10/05/2017

Table of Contents

1. Introduction

1.1 Purpose

1.2 Background

1.3 Scope

2. Requirements for testing

3. Test Strategy

3.1 Testing types

3.1.1 Functional Testing

3.1.2 Cross Browser Testing

3.1.3 Regression Testing

3.1.4 User Interface Testing

4. Scheduled Work

5. Final Results

5.1 Conclusion

5.2 Approvals

**Test Plan**

**1. Introduction**

1.1 Purpose

The purpose of the given Test Plan is the testing description of a website of Project "SpaceOwlMusic" (address of a website). The document helps to get a better understanding about the scheduled work of a testing project.

1.2 Background

*SpaceOwlMusic* - is a platform (social network) for listening and sharing music. Users could upload the music of different formats by themselves, then listen to music and share it. User can create a profile inside a service, indicate information about him/herself, save the static link for his page(profile); user can chat (send messages) with another users; user can upload the music to his own storage; user can listen to his own music; user can categorize his music, create the playlists.

1.3. Scope

The goal of testing the website is the thorough verification of all the features in different browsers, their versions, with the typical scripts of its usage. Some time (about 20%) will be spent testing the negative scenarios which are also able to uncover some bugs.

The final results of the testing process will be the following documents:

the report about the testing results;

documented bugs in a bag tracking system.

The testing will be manual with the help of ad-hoc method testing of a Black Box.

**2. Requirements for testing**

*SpaceOwlMusic* is to be a website, which gives us opportunity for listening and sharing music. Users could upload the music of different formats by themselves, then listen to music and share it. User can create a profile inside a service, indicate information about him/herself, save the static link for his page(profile); user can chat (send messages) with another users; user can upload the music to his own storage; user can listen to his own music; user can categorize his music, create the playlists.

**3. Test Strategy**

As a result of the first testing cycle with the functional tests take place, there will be some corrections and additions made and put into the Test Plan. The first cycle will give the definite understanding about the system stability and will help to define the necessary test suite  which will be executed shortly. Such method will give the opportunity to get detailed report about the product and will attract the attention towards weak spots.

The client(stakeholder) will be given all daily reports about the testing process, bugs found, propositions about the improvements should be made. All the bugs found will be added to the bug tracker for further corrections and fixes. While testing the website and Android application, ad-hoc type of software testing will be implemented in view of strict specification absence.

**There are five stages of testing are planned:**

*1st stage* - analysis, Test Plan creation, partial fulfillment of some functional test;

*2d stage* will be devoted to the detailed fulfillment of functional tests uncovering and describing the bugs;
    
*3d stage* - cross browser testing with uncovering and description the defects(bugs);
    
*4th stage* is fixed bugs check and Regression testing fulfillment;
    
*5th stage* lies in User Interface (UI) testing with uncovering and description the bugs.


Such kind of testing system allows fulfilling detailed testing, fixing bugs and preventing defects on early stages.


**OS:**

Windows 8.1
    
Linux (Ubuntu 14.04)


**Browsers:**

Google Chrome 58.0

FireFox(latest)

Opera 44.0

Safari

Internet Explorer 


Security and Load tests are not held in view of the lack of time.


**3.1 Testing types**

3.1.1 FUNCTIONAL TESTING

Purpose:
Functional errors detection via functional test fulfillment.

**Mandatory functionality**

Process description:

*Sign up/Sign in/Sign out:*


1.Registration of a new user

2.New user's logging in

3.A user can Log out

4.Anonymous user(not registered)


*Profile:*


User's profile edition

1.Upload the user's photo

2.Edit some personal information

3.Save the static link for user's profile


*Chat with another users:*


1.Send a message to another user


*Music:*
Upload the music:


1.Upload any mp3 track to "My music"

2.Upload any mp3 track to "Playlist"


Playlist:


1.Create a playlist

2.Upload the background picture of a playlist

3.Delete a playlist


Listen to music:


1.User could listen to music on a main page of the website, like "Top songs"

2.User could listen to music from "My music"

3.User could listen to music from the created Playlists 


**Bonus Functionality:**


1.users can choose access level for their music, playlists, personal page;

2.users can share their music (send it to the other user via messages);

3.users can bind (link)their profile to another users' services;

4.user must not update the page with messages to see the message from his friend;

5.musical tracks don't double on a service;

6.service aims to unify tracks, that is even if an uploaded file has a different name from existing on a service, it wouldn't be saved, but "imaginary link" would be provided to the exciting track;

7.user has the limit for data and can't upload/download the music beyond this limit;

8.free space in memory could be seen by the user;

9.free space could be expanded (by "buying" the access);

10.user has an opportunity to create streams or radio; 

11.the radio starts, after that any user who open the page with running the radio broadcast would listen to not the first track, but  the place where the broadcast is running;
(Radio is not waiting for its listeners. If needs the radio page broadcasts to itself[there is no users on a page]);

12.Mobile app (optimized for mobile realities).

13.Music caching, ability to manage the cache.



3.1.2 **Cross Browser Testing**

Purpose:
To check the correct work and User Interface(UI) of the website in different browsers.

Google Chrome 58.0

FireFox(latest)

Opera 44.0

Safari

Internet Explorer 


3.1.3 **Regression Testing**

Purpose:
To check the changes which were made in the website in order to make sure that there are no bugs in a new version in the parts where testing had already been made.

3.1.4 **User Interface Testing**

Goal:
To check the accordance of product's design with the specification model set.


Process Description:

1)Registration form;

2)Mail to a user (notifications for registration, new messages etc);

3)Website pages.


4. Scheduled Work

Test process begins: 12.06
Test process ends: 21.06
QA Engineer: Gevorgyan Lilit

5. Final Results

Created bug reports, test cases, check list, Test Plan.
Most Tests done successfully. 

5.1 Conclusion

5.2 Approvals

ANDREY SILCHUK 20.06.2017