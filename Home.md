# Cookmunity (Group 10 Project)

Authors: 
1. Charles Chung - cc506@csu.fullerton.edu
2. Richard Cruz - rcruz99@csu.fullerton.edu
3. James Pham - jpham25@csu.fullerton.edu
4. Drew Croteau - requin@csu.fullerton.edu

## Overview
### Summary
This application provides a concise means of finding, learning, and contributing cooking recipes. Utilizing community driven creations or portals to other websites, users will have access to a plethora of knowledge that they themselves will self-regulate through popularity ratings.

Revision: As of the end of course 411, the community driven portion wasn't implemented. It remains a grocery support application with the ability to store recipes, grocery items, and pull recipes from an internal database using rudimentary AI principles.  

### Platforms
The application will be able to run on the majority of Android products. That being said, however, additional platforms might be taken into consideration in the future.

## Background and motivation
Food seems to be a substantial unifier in this brutal world we live in so why not try and encourage the spread of deliciousness with an application geared toward growing a community of different cultures and cuisines? We want to create an app where anyone interested in food, be it cooking, sharing their recipes, or learning about different types can come together and do so easily with the support of the Cookmunity behind them. User-driven feedback and recipe obtainability will be key functions in facilitating the success of this application.

## Features

-Grocery List (James Pham): Notes functionality intended to save desired ingredients, techniques, hardware specs, etc . . . For users to revisit at will.  

-Recipe Creation (Richard Cruz): The core functionality of the App which allows users to create and submit recipes to the community. 

-~~Search (TBD): Allows users to search for recipes or other community members.~~

-Users (Drew Croteau): User creation and credential information sent to a database.

-Local Search AI (Drew Croteau): Retrieve recipes via internal database.

-~~Ratings (Charles Chung): Allows users to rate created recipes throughout the Cookmunity to promote and validate popular dishes or users.~~

-~~Comments (Charles Chung): Allows users to comment on recipes, user profiles?, video uploads, etc . . . to create an avenue of feedback potential within the community.~~ 

-~~Video Upload (Charles Chung): Offers a way for users to upload videos to elaborate or demonstrate on recipe specifics or techniques.~~ 

-Store Locator (Charles Chung): Utilizes the internet and google maps to display a link to local stores via recycler view. 

## Progress
### Check-in 1

---

#### ***Charles Chung:***
Describe the changes made to your code since the last check-in. List any issues you encountered while you were building your application and solutions if you already solved them. Document any design changes or modifications in the features of your project and provide the reasons behind the change.

#### Todo list:
1. Look for potential connection to YouTube Data API
2. look for how to do REST APIs
3. Maybe connection to MonogoDB if needed 

---

#### ***Richard Cruz:***
Created the recipe creation branch for the github repository, added a single recipe class within my branch to start on the creating a recipe feature.

#### Todo list:
1. Implement most of the recipe class
2. Implement a way to temporarily store recipe data and possible show on screen
3. Have a working display and a correct layout to acquire user information for the recipe

---

#### ***James Pham:***
Created a skeleton class for GroceryList

#### Todo list:
1. Develop a UI for users to have easy access to the app's grocery list functionality.
2. Create classes that allows modification for users.
3. Have a way to child the recipe classes for users to use during the grocery list option.
---

#### ***Drew Croteau:***
Created a skeleton class for UserActivity and tested committing and pushing to my designated branch via Android Studios. 

#### Todo list:
1. Think of new functionality potential.
2. Create the foundation of user creation and data storage.
3. PRACTICE KOTLIN.

---

### Check-in 2

---

#### ***Charles Chung:***
Set up ReviewManager object

#### Todo list:
1. Look to try to complete the Review feature
2. Try to look into comments feature
3. See if any API integrations are needed

---

#### ***Richard Cruz:***
Updated recipe creation branch, implemented a basic recycler view along with its list adapter to show the list of recipe items. Also implemented databinding to help gather information to be shown in the recycler view.

#### Todo list:
1. Update Button press to add more information from the recipe, rather than just the name
2. Implement a way to interact with the recycler view items, possible update and delete selected items
3. update display format for recycler view and add recipe button

---

#### ***James Pham:***
Created a skeleton class for GroceryList and added functions for the class.

#### Todo list:
1. Develop a UI for users to have easy access to the app's grocery list functionality.
2. Have a way to child the recipe classes for users to use during the grocery list option.
3. Work on the functions to add, delete and load in recipe ingredients into their grocery list.

---

#### ***Drew Croteau:***
Created a Firebase DB and connected it to the application. Setup navigation potential via fragments and created a basic login screen. Fiddled with theme aesthetics for .xml's. 

#### Todo list:
1. Confirm that the application can store and retrieve data to the Firebase DB.
2. Implement button functionality for login and register.
3. Set up a register fragment for users to create an account.
4. PRACTICE KOTLIN . . . (And Android Studio XD).

---

## Snips, Screenshots, and video links for Check-in 2

---

Basic login fragment and recipe creation interaction.  
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/login.PNG]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/basicRecipeCreation.PNG]]

---

### Check-in 3

---

#### ***Charles Chung:***
Finalized Layout for add review layout. This include a comment field and rating out of 5 stars.

#### Todo list:
1. Hopefully make it functional by next check-in
2. Saving the reviews and comments on Firebase 
3. Start developing View reviews for each recipe  

---

#### ***Richard Cruz:***
Changed my recycler review to accept a list of Recipe objects rather that accepting a list of strings, Each recipe item will have its name, ingredients and step for its information. Working on switching to a new activity screen based on the item clicked on in the recycler view, where it would show the selected recipe information.
#### Todo list:
1.  Finalize switching to a new activity screen based on item click
2.  Implement a delete/ edit for the items in the recipe recycler view
3.  Edit the layout to feel more polished and then possibly add in Live Data

---

#### ***James Pham:***
Fixed Errors with RecyclerView and the add button. Changed design to look better. Added a longclicklistener to remove items from grocerylist.
#### Todo list:
1.  Be able to add recipe items to the list.
2.  Save single list in another fragment called Grocery Lists.
3.  Navigate GroceryList to the main UI.

---

#### ***Drew Croteau:***
Confirmed Firebase connectivity through user logins (to already authorized users in the database). Developed 3 fragments: Opening (Done, subject to revision), Register (skeleton), and Menu (skeleton). Implemented full navigation between these fragments. Added a back button on all fragments for backward navigation (as seen in labex03).

#### Todo list:
1. Develop the register skeleton class to allow users to make an account on the app and for those credentials to be stored in Firebase.
2. Implement an observer class to keep track of whether or not a user is logged in.
3. Beef up the cosmetics and polish the existing code (if applicable).
4. Start developing the menu class.

---

## Snips, Screenshots, and video links of Progress for Check-in 3
![GroceryListExample](https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/GroceryListExample.png)
---

Full login navigation to menu and register fragments:  
https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/PROGRESS.md

---

### Check-in 4

---

#### ***Charles Chung:***
Added OnClickListener so the recipe page one can click on the each of the reviews in detail. Still in the error stages but will be fully implemented in next check in 

#### Todo list:
1. Fix all the remaining errors
2. Explore Finishing LiveData stuff
3. Try to put together all of our code together to test the whole app

---

#### ***Richard Cruz:***
Added onClickListener to the recycler view adapter. This allows the recycler view items to be interactable, the app will open a new activity screen that passes and displays the recipe data of the clicked item in the recycler view. Started on creating a database for recipe creation that will be used to store the recipe data.

#### Todo list:
1. Dynamically store data into the recycler view using the database 
2. Implement Live data using the recipe creation database
3. Allow existing recycler view items to be editable

---

#### ***James Pham:***
Added a Grocery List Menu for making multiple grocery lists with RecyclerView and DataBinding. Implemented a remove ImageButton for both ingredient lists and grocery lists. Worked on navigating from an ingredient list to a grocery list.

#### Todo list:
1. Figure out how to navigate an item made from Recycler View into the Ingredient Fragment.
2. Fix numbering when removing lists.
3. Navigate teammates recipe class into grocery list 

---

#### ***Drew Croteau:***
Implemented register view and functionality. Created a set display name fragment for users to choose a moniker after registration. New navigation: Opening -> Login -> Register -> SetDisplayName -> Login -> Menu.

#### Todo list:
1. Rework fragment.xml files for rotation cases and destroyed user input if not submitted.
2. Work on functionality and design of the menu fragment.
3. Start merging team member classes and create navigation from menu.

---

## Snips, Screenshots, and video links of Progress for Check-in 4

Navigation from Ingredients list to Grocery List and added remove buttons

![](https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/GroceryListUI.jpg)
![](https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/IngredientsList.jpg)


Registration demo: 
https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/PROGRESS.md

--- 

### Check-in 5

---

#### ***Charles Chung:***
Finished implementing the advance recycler view. I have create a live data class to potentially make it easier to refresh the recycler view list. But so far it is still on paper.

#### Todo list:
1. Implement add a comment feature and connect it to the recycler view
2. See if we can associate a firebase account to the users respective reviews. 
3.  Merge team code to start forming the app.

---

#### ***Richard Cruz:***
Finished converting my old recycler view to be one used with a database using room, livedata and diffutil. Using fragment navigation as my recycler view items used onClicklisteners to display the full recipe item information when selected.
#### Todo list:
1. Implement edit feature for the recipe item selected on the recycler view
2. Implement a way to upload a selected recipe to be shared with the users of our app (through the firebase)
3. Finish up the design of my fragments and merge with the rest of my team

---

#### ***James Pham:***
Worked on advance recyclerView to navigate from an item to another fragment (Still not complete). Remove now changes numbering on list. 

#### Todo list:
1. Figure out how to navigate an item made from Recycler View into the Ingredient Fragment.
2. Merge into team members classes.
3. Navigate teammates recipe class into grocery list 

---

#### ***Drew Croteau:***
Developed the menu fragment (not completely finished with the view), added user logout functionality on the menu to backward nav to the login frag. Set ImageViews in the menu for onClick potential to start navigating to team member functions. Everything's in place, just need to start merging and polishing.

#### Todo list:
1. Merge team member classes and navigate from the menu.
2. Develop a user profile page with basic information stored and retrieved from Firebase.
3. Potentially implement Firestore functionality for storage of user recipe creation, grocery list, and ratings data.
4. Polish UI -- Implement animated background (for fun).

---

## Snips, Screenshots, and video links of Progress for Check-in 5

Menu:  
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/menu_rough.PNG]]

--- 

### Final Documentation 

---

#### ***Charles Chung:***
Was originally gonna try to implement ratings and comments section. But we found that a little bit too difficult to do after seeing the amount of communication it was going to take. Therefore, I decided to implement a Store Locator instead. The Store Locator takes your current location and provides a list of markets that are nearby via a Google Maps intent.

---

#### ***Richard Cruz:***
Implemented recipe creation feature for our cookmunity app. The main fragment has a recycler view that shows all of the created recipes for the user, at the bottom of the screen there are two buttons, one that will delete all recipes in the list and the one create a new blank recipe that will be added to the recycler view. Each recipe in the recycler view also have trash icon that the user may select to delete that recipe. The user may then edit a recipe by clicking a recipe in the recycler view, navigating to a new fragment. The other screen will show the info of the selected recipe which is name, ingredients and instructions. This information is all editable needing to press the save button at the bottom of the screen before returning to the previous screen. The saved changes will update the recycler view in the previous screen. 

---

#### ***James Pham:***
Created the UI for the user's grocery list and information.  Each ingredient has a remove button to delete it if unnecessary. Additionally, each ingredient can be clicked and takes the User to the information window where they can customize the details of the ingredient. In the information window users may save their new updated info into the database.

---

#### ***Drew Croteau:***
Implemented AI component utilizing Local Search (Collaboration with CPSC 481). Recipe bot generates a recipe based off user input (desired ingredients 0-3) through parsing an internal MutableList full of Strings (recipes). Setup the backend Firebase for user login and registration, the fragments and views corresponding to each. Developed the menu fragment and the profile fragment.

---

## Snips, Screenshots, and video links of Progress for Final Documentation
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/GroceryListInfo.png]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/GroceryListFinalUpdate.png]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/opening.png]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/menu.png]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/profile.png]]
[[https://github.com/CSUF-CPSC411-2021F/group-project-group-10/blob/master/Progress_Screenshots/recipebot.png]]

--- 