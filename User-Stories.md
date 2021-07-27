## Sign Up
* As a new visitor to RollBound, I would like to sign up and log in to the website
    * When I am on the `/signup` page: 
        * I would like to enter my desired username, email, image url for my account profile picture, and password.
        * Once I submit this information, I would like to be redirected to the home page and be logged in as my new account.
    * When I enter nothing into the signup form: 
        * I would like the website to display information telling me that I am missing information in the areas I missed.
        * I would like to try again without having to refill the entire form.

## Log In
* As a returning visitor to RollBound, I would like to log in to the website
    * When I am on the `/login` page: 
        * I would like to enter my email and password into the form.
        * I would like to be redirected to the home page as the account I logged in with after I enter the correct information.
    * When I enter nothing or incorrect information into the login form: 
        * If I entered nothing, I would like the website to display information telling me that I am missing information in the areas I missed.
        * If I entered incorrect information, I would like the website to tell me that I entered in correct information in the areas that are incorrect.
        * I would like to try again without having to refill the entire form.

## Demo User
* As a new visitor to Rollbound, I would like to see a button that reads "Demo" that signs up and logs me in as a demo user.
    * Whether I am on `/login` or `/signup`:
        * I would like to see a button that reads "Demo".
        * When I click on the Demo button, it will log me in as demo user and redirect me to the home page.

## Log Out
* As a logged in user, when I would like to log out I would like to see a button on the top of the page that can log me out and redirect me to the unauthorized splash page.
    * While on any page:
        * I can log out when I click on the log out button and be redirected to the landing /login page.

## Campaigns
* As a logged in user, I would like to create a campaign and have it render on the home page and my campaigns page.
    * While I am either on the home page or my campaigns page:
        * I would like to see a button named "Create a Campaign".
        * Once I click this button, I am redirected to a form where I fill out information regarding the campaign's title, cover image, and description.
            * If I fill out the form with invalid information or miss a field:
                 - I would like the website to tell me where I need to correct my information.
                 - I would like to try again without having to refill the form.
        * Once I submit this information, I would then like to be redirected to the campaign's profile page which I just created.
* As a logged in user, I would like to update a campaign and have it render on the home page.
    * While I am on the home page, my campaigns page, or the campaign's profile page:
        * I would like to see a button named "Edit".
        * Once I click the button, I would like to be redirected to a form with the fields filled with the information the campaign currently has.
             * If I fill out the form with invalid information or miss a field:
                 - I would like the website to tell me where I need to correct my information.
                 - I would like to try again without having to refill the form.
        * Once I submit this information, I would then like to be redirected to the campaign's profile page which I just updated.
    * While I am on the home page, my campaigns page, or the campaign's profile page but do not host the campaign:
        * I do not want to see the edit button. 
* As a logged in user, I would like to delete a campaign and have it render on the home page.
    * While I am on the home page, my campaigns page, or the campaign's profile page:
        * I would like to see a button that says "delete"
        * Once I click this button, I would like to see a modal render asking me if I want to delete this campaign with a confirm or cancel button.
        * If I click the cancel button or outside of the modal:
            - The modal goes away
        * If I click the confirm button:
            - The modal goes away
            - I am redirected to the home page where the campaign should no longer be present
    * While I am on the home page, my campaigns page, or the campaign's profile page but do not host the campaign:
        * I do not want to see the delete button. 

## Characters
* As a logged in user, I would like to create a character and have it render on my characters page.
    * While I am on my characters page:
        * I would like to see a button named "Create a Character".
        * Once I click this button, I am redirected to a form where I fill out information regarding the character's name, level, class, race, alignment, background, image, and backstory.
            * If I fill out the form with invalid information or miss a field:
                 - I would like the website to tell me where I need to correct my information.
                 - I would like to try again without having to refill the form.
        * Once I submit this information, I would then like to be redirected to the character's profile page which I just created.
* As a logged in user, I would like to update a character's information and have it render on the my characters page.
    * While I am on either my characters page or the character's profile page:
        * I would like to see a button named "Edit".
        * Once I click the button, I would like to be redirected to a form with the fields filled with the information the campaign currently has.
             * If I fill out the form with invalid information or miss a field:
                 - I would like the website to tell me where I need to correct my information.
                 - I would like to try again without having to refill the form.
        * Once I submit this information, I would then like to be redirected to the character's profile page which I just updated.
    * While I am on a character's profile page but did not create it:
        * I do not want to see the edit button. 
* As a logged in user, I would like to delete a character and have it render on the my characters page.
    * While I am on the my characters page, or the character's profile page:
        * I would like to see a button that says "delete"
        * Once I click this button, I would like to see a modal render asking me if I want to delete this character with a confirm or cancel button.
        * If I click the cancel button or click outside of the modal:
            - The modal goes away
        * If I click the confirm button:
            - The modal goes away
            - I am redirected to the my characters page where the character should no longer be present
    * While I am on a character's profile page but did not create it:
        * I do not want to see the delete button. 

