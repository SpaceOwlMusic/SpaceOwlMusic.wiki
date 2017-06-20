**Test Plan**

*Application Space Owl Music*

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

**Test Plan**

1. Introduction

1.1 Purpose

The purpose of the given Test Plan is the testing description of a website of Project "SpaceOwlMusic" (address of a website). The document helps to get a better understanding about the scheduled work of a testing project.

1.2 Background

SpaceOwlMusic - is a platform (social network) for listening and sharing music. Users could upload the music of different formats by themselves, then listen to music and share it. User can create a profile inside a service, indicate information about him/herself, save the static link for his page(profile); user can chat (send messages) with another users; user can upload the music to his own storage; user can listen to his own music; user can categorize his music, create the playlists.

1.3. Scope

The goal of testing the website is the thorough verification of all the features in different browsers, their versions, with the typical scripts of its usage. Some time (about 20%) will be spent testing the negative scenarios which are also able to uncover some bugs.

The final results of the testing process will be the following documents:

the report about the testing results;

documented bugs in a bag tracking system.

The testing will be manual with the help of ad-hoc method testing of a Black Box.

2. Requirements for testing

SpaceOwlMusic is to be a website, which gives us opportunity for listening and sharing music. Users could upload the music of different formats by themselves, then listen to music and share it. User can create a profile inside a service, indicate information about him/herself, save the static link for his page(profile); user can chat (send messages) with another users; user can upload the music to his own storage; user can listen to his own music; user can categorize his music, create the playlists.

3. Test Strategy

As a result of the first testing cycle with the functional tests take place, there will be some corrections and additions made and put into the Test Plan. The first cycle will give the definite understanding about the system stability and will help to define the necessary test suite  which will be executed shortly. Such method will give the opportunity to get detailed report about the product and will attract the attention towards weak spots.

The client(stakeholder) will be given all daily reports about the testing process, bugs found, propositions about the improvements should be made. All the bugs found will be added to the bug tracker for further corrections and fixes. While testing the website and Android application, ad-hoc type of software testing will be implemented in view of strict specification absence.

There are five stages of testing are planned:

    the first stage - analysis, Test Plan creation, partial fulfillment of some functional test;
    the second stage will be devoted to the detailed fulfillment of functional tests uncovering and describing the bugs;
    the third stage - cross browser testing with uncovering and description the defects(bugs);
    the fourth stage is fixed bugs check and Regression testing fulfillment;
    the fifth stage lies in User Interface (UI) testing with uncovering and description the bugs.

Such kind of testing system allows fulfilling detailed testing, fixing bugs and preventing defects on early stages.

OS:

    Windows 8.1
    Linux (Ubuntu 14.04)

Browsers:

    Google Chrome 58.0

    FireFox(latest)

    Opera 44.0

    Safari

    Internet Explorer 


Security and Load tests are not held in view of the lack of time.

3.1 Testing types

3.1.1 Functional Testing

Purpose:
Functional errors detection via functional test fulfillment.

Process description:

Registration/Logging in:

    Registration of a new user
    New user's logging in
    Anonymous user(?not registered)
    Password recovery
    User's profile edition
        Upload the user's photo
        Edit some personal information
        Limit (hide) your profile from another users

Profile:


Feedback:

    Work under correct data filling

Search:

    tracks' search
        by singers' name
        by song's name
        by albums name
        search in both languages Russian and English(?)
    friends' search
    playlists' search

Tracks:

    download/upload tracks
    adding tracks to users' music list
    add tracks to a new playlist
    rename the track
    moving tracks from one playlist to another
    hide some tracks, playlists from another users(from all users, or which aren't in your friends' circle in app)

Captcha:

    Renewal
    Validation check


3.1.2 Cross Browser Testing
Purpose:
To check the correct work and User Interface(UI) of the website in different browsers.

    Google Chrome 58.0

    FireFox(latest)

    Opera 44.0

    Safari

    Internet Explorer 

3.1.3 Regression Testing

Purpose:
To check the changes which were made in the website in order to make sure that there are no bugs in a new version in the parts where testing had already been made.

3.1.4 User Interface Testing

Goal:
To check the accordance of product's design with the specification model set.

Process Description:

    Registration form
    Mail to a user (notifications for registration, new messages etc)
    Website pages