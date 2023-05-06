# 1. Create/Edit playlist and add track action
## Issue
This issue requires a new feature which will have the Spotify API for creating playlists and adding songs to playlists. For now there is only an instrument to see playlists of a user, but not create them.
The issue can be found at https://github.com/mathkruger/litefy/issues/48. 

## Requirements
As a user, I want to create a new playlist so that I can group songs which I want to listen to together. 
As a user, I want to add a song to a playlist, so that I can group songs which I want to listen to together. 

As a reference we can use the Spotify feature. In the library there should be a button for playlist creation. Then a form where a user can specify information about a new playlist appears.

<img width="273" alt="Screenshot 2023-05-05 at 15 27 13" src="https://user-images.githubusercontent.com/46561409/236487651-0f71d55b-655b-434e-bbbe-b7da4f884fae.png">
<img width="272" alt="Screenshot 2023-05-05 at 15 27 28" src="https://user-images.githubusercontent.com/46561409/236487683-d86abd0e-eba4-4512-8db1-f7ceb80d4cf8.png">

To add a song to a playlist there should be a button near the song “Add to playlist” which allows the user to select a playlist from the list.

<img width="444" alt="Screenshot 2023-05-05 at 15 27 45" src="https://user-images.githubusercontent.com/46561409/236487908-3569b80c-9ff6-4529-a167-7aaa50d77047.png">
<img width="296" alt="Screenshot 2023-05-05 at 15 28 03" src="https://user-images.githubusercontent.com/46561409/236487918-e4b47213-0797-4877-82e4-49287bce78b1.png">
<img width="294" alt="Screenshot 2023-05-05 at 15 28 16" src="https://user-images.githubusercontent.com/46561409/236488066-c9fb03c5-41f6-47d4-a01a-f4809af76d19.png">




## Source code files
New feature affected several components: ContentListComponent (/srs/app/components/content-list) to add the possibility of adding songs to a playlist, LibraryComponent (/srs/app/pages/library) for creating playlists.
Indirectly some configuring files were changed to registration of new components and import of dependencies. Styles for new components were added to styles.css. 
All changes are not presented in a detailed way here because there are 23 files changed in the pull request https://github.com/mathkruger/litefy/pull/120.
## Design of the fix
New feature can be represented in following use case diagram:

<img width="526" alt="Screenshot 2023-05-05 at 15 28 27" src="https://user-images.githubusercontent.com/46561409/236488179-ec0efa27-d9db-49b9-9567-0dfc9547680d.png">



## Fix source code

<img width="609" alt="Screenshot 2023-05-05 at 15 28 40" src="https://user-images.githubusercontent.com/46561409/236488260-c77c4f3d-5301-404a-8340-82f938385faa.png">

We needed to add two components: CreatePlaylistComponent (form to fill information about new playlist) and SelectPlaylistComponent (dialog box with playlist selection). ContentListComponent has changed since we needed to add a button to a song to add this song to a playlist, LibraryComponent has changed since we added a button for creating playlists. 

Finally, the feature looks like this. A new button for creating playlists was added to the library and after clicking it a form for filling information about new playlist appears.


<img width="644" alt="Screenshot 2023-05-05 at 15 29 20" src="https://user-images.githubusercontent.com/46561409/236488360-084a5992-0739-4477-b2c9-1b7ab7c5b45e.png">
<img width="642" alt="Screenshot 2023-05-05 at 15 29 32" src="https://user-images.githubusercontent.com/46561409/236488368-fdb4de59-e5cf-4d33-80e8-42ee916c9abe.png">



For songs a new button was added to add songs to playlists, after clicking this button a list of playlists appears and a user can select one.


<img width="310" alt="Screenshot 2023-05-05 at 15 29 44" src="https://user-images.githubusercontent.com/46561409/236488388-15016c68-042a-496c-8c3d-d80a6ab17423.png">
<img width="328" alt="Screenshot 2023-05-05 at 15 29 52" src="https://user-images.githubusercontent.com/46561409/236488400-c4cb116b-82c9-4d66-be0e-51733a0b7449.png">


For testing purposes we used [Spotify API](https://developer.spotify.com/documentation/web-api/reference/get-a-list-of-current-users-playlists).
## Submit the fix
The feature is submitted by pull request in Github https://github.com/mathkruger/litefy/pull/120. This pull request was merged into master branch and issue was closed.
# 2. Support european Portuguese language
## Issue
The issue can be found at https://github.com/mathkruger/litefy/issues/118, it describes a problem when trying to load language content in PT-eu, since it was unavailable in the program.
## Requirements
It should add a new configuration for PT-eu language in order to avoid the error described in the issue.
## Source code files
src/app/app.component.ts
src/assets/i18n/pt.json
## Design of the fix
Adaptation of PT-eu language and addition of options in the languages menu.

## Fix source code
Added new language file with PT;
Added new option with Portugal flag in available languages;
Configured support for the new language.
## Submit the fix
The merge request was submitted at https://github.com/mathkruger/litefy/pull/119.


# 3. Remake Home Page

## Issue
Create a more clear home page with User Profile, User top charts, filters by dates and most recently played tracks.
The issue can be found at [link](https://github.com/mathkruger/litefy/issues/121). 

## Requirements
* As a user, I want to login with my spotify and see my top songs and organize them by short, medium and long term. 
* As a user, I want to login with my spotify and see my top genres and organize them by short, medium and long term. 
* As a user, I want to login with my spotify and see my recently played songs. 

As a reference we can use spotify's main page where it shows some suggestions. It has to be keep in mind that the spotify API for developers don’t give access to every feature content that spotify app gives to their users.

<img width="768" alt="Screenshot 2023-05-05 at 15 38 08" src="https://user-images.githubusercontent.com/46561409/236489211-edc9b7ab-4d10-400e-af82-d125bd0d52d6.png">


## Source code files
* **home-component (ts/html/css)**

Mainly adjusted pagination, created a part to introduce the user “Howdy”, fixed the margin top where content was hidden behind the navbar. Created a top down mid align content with a left and right alignment for the user stats, added 3 buttons for the user to select which time range he wants to see the stats.

* **content-list.component (ts/css)**

Adapted the number of artists shown in the main page and also edited some styling in order to improve UI. Made the cards have a hover change of color and also adapted the margin and alignment. 

* **spotify-user.service.ts**

Changed the methods that contain the getters of the api calls to change the range according to user selection.

* **spotify-browse.service.ts**

Changed the number of suggested playlists given by the API. The goal was to show at maximum 5 playlist so no need to get 50 like before.

## Design of the fix
Besides the visualization of suggested playlists and user stats it was added a new feature that enables see stats according to time scale.

<img width="438" alt="Screenshot 2023-05-05 at 15 38 18" src="https://user-images.githubusercontent.com/46561409/236489323-d2887762-4462-4d3c-99cd-3783311a64ad.png">


## Fix source code

<img width="300" alt="Screenshot 2023-05-05 at 15 40 08" src="https://user-images.githubusercontent.com/46561409/236489506-51f72ed2-9250-4362-bc47-4a3a1fe6b0e1.png">


The idea was to give something to the user that spotify by nature doesn’t give and still continue to offer part of it.
Initially we wanted to give the top mixes of the user (generated by spotify) as a recommended playlists but it was impossible because the API doesn't give endpoints to that type of information, so we stick to the recommended playlists according to the user location.
Second part of the main page we have the User Stats that spotify by itselves don’t give it, unless in the end of the year that shows the user stats of that year. Here is shown both favorite songs and favorite artists, according to the time scale selected on the buttons above it. 
All of this adapts according to the user screen size.

![printCES](https://user-images.githubusercontent.com/46561409/236485143-4e32da39-bcf4-4e92-9054-d28753bd21bc.png)
<img width="576" alt="Screenshot 2023-05-05 at 15 25 35" src="https://user-images.githubusercontent.com/46561409/236486029-f02285f9-7dcc-4651-9f95-340aea8bd8e9.png">


## Submit the fix
The feature is submitted by pull request in Github: [link](https://github.com/mathkruger/litefy/pull/123)
