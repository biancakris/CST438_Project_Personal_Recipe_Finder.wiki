**User Story #1) As a user, I should be able to select a recipes based on the cooking duration.** 
* Find Recipes button is always visible from the launch of the app
* Which I click the Find Recipes button the app is directed to a sub page
* In the sub page there are different options of selecting a recipe
* Cooking Duration is a slider with a range of quick to a a couple of days
* When the slider changes the amount of recipes within that condition will update

**User Story #2) As a user, I should be able to add recipes from the find recipes, so that I can reference for a later use.**
* Find Recipes button is always visible from the launch of the app
* Which I click the Find Recipes button the app is directed to a sub page
* In the sub page there are different options of selecting a recipe
* Once the user can search for a recipe using the different options 
* Each recipe will have a add button in which the user can select to add to their recipe list

**User Story #3) As a user, I should be able to look at Grocery List based on the my ingredients, so that I can restock on ingredients for the recipes.**
* The Grocery List button is always visible from the launch of the app 
* Which I click the Grocery List button the app is directed to a sub page
* A list of the different ingredients will appear based on the missing ingredients from my ingredients 
* The user has the option to add items to the list
* The user can delete items on the list using the delete button

**User Story #4) As a user, I should be able to take photos of my receipt, so that it will add to the list of ingredients.**
* The add ingredients button is always visible from the launch of the app  
* Which I click the Add Ingredients button the app is directed to a sub page 
* The app will then have access the camera 
* Which I click the camera button the app will display the image that was just taken of the receipt
* The api will determine what ingredients were in the image of the receipt and ask the user if they would want to confirm

**User Story #5) As a user, I should be able to take a photo of an ingredient, so that it can be added to my ingredients.**
* The add ingredients button is always visible from the launch of the app 
* Which I click the Add Ingredients button the app is directed to a sub page
* Which I click the camera button the app will display the image that was just taken of the ingredient 
* The api will determine what ingredient the picture is of 
* The app will ask the user to confirm to add that ingredient to the list

**User Story #6) As a user, I should be able to easily distinguish which recipes I have the the ingredients for, so that i can use that recipe.**
* 1
* 2
* 3
* 4
* 5

**User Story #7) As a user, I want to be able to save information about my diet so that the only recipes presented to me are those that I can eat.**

**Acceptance Criteria:**

**A user should see prompt that:**
* Consist of drop downs that can me used to select diet types and food restrictions
* The information provided should be saved and used for future reference when the user searches for recipes

**Edge Cases:**
* If the user attempts to select conflicting options like being a meat eater and a vegetarian an error message should prompt the user 

**User Story #8) As a user, I want ingredients in my inventory to be reduced appropriately to what I use in a recipe I cook.**

**Acceptance Criteria:**

**A user should:**
* Not have to worry about going into their inventory and manually reducing item amounts if they are being used in a recipe
* Possibly be able to see what amounts items used in a recipe will be reduced to after cooking the recipe

**Edge Cases:**
* If the user does not actually commit to cooking a recipe, the projected final amounts of ingredients should not be saved

**User Story #9) As a user, I want to be able to manually reduce item amounts in my inventory so that I can eat/drink items that don’t require a recipe.**

**Acceptance Criteria:**

A user should be able to select an item in their inventory and:
* Reduce the item quantity to a certain measurement
* Completely remove the item from the inventory

**Edge Cases:**
* If the user tries to reduce and item more than what is available an error message should be prompted

**User Story #10) As a user I want my diet preferences to be able to be toggled when searching for recipes so that I can find recipes to cook for people with different preferences.**

**Acceptance Criteria:**

**A user should be able to search:**
* For recipes with their diet restrictions included by default
* And see “Diet Restrictions” as a toggleable option included in the various other search filters

**Edge Cases:**
* If the user has some kind of allergy to an ingredient present in a recipe they decided to not filter with their diet preferences they should still be warned of the ingredient
