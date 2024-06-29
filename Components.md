# EditProfile
**Props (passed from the Profile route component)** 
* _show_ - to show/hide the modal
* _close_ - to hide the modal
* _display_name_ - display name of the user
* _note_ - note/bio of the user

**States**
* _displayName_ - stores the display name of the user which is later used to edit/update using the API
* _note_ - stores the note/bio of the user which is later used to edit/update using the API

***

# EditStatus
**Props (passed from Status Component)** 
* _show_ - to show/hide the modal
* _close_ - to hide the modal
* _content_ - original content of the status
* _id_ - id of the status

**States**
* _statusText_ - stores the content of the status which is later used to edit/update using the API

***

# LoginPage
**States**
* _instance_ - stores the instance entered by the user in the form while logging in
* _loading_ - a variable to enable/disable the loading spinner

**Functions**
* `handleSubmit()` - Step 1 of 2 in logging in the user. Uses the mastodon API to [create a user application](https://docs.joinmastodon.org/methods/apps/#create), then redirects the user to the authorization page of the instance entered by the user which provides an authorization code. Stores the `client_id` and `client_secret` received so that it can be used in the next step.

* `handleAuth()` - Step 2 of 2 in logging in the user. It takes in the `client_id`, `client_secret` and the authorization code to [return the user's access token](https://docs.joinmastodon.org/methods/oauth/#authorize) which will be necessary to make many of the API calls used in this project. Finally the newly obtained `access token` is used to [verify the credentials](https://docs.joinmastodon.org/methods/apps/#verify_credentials) of the logged in user. This completes the login process and the user is redirected to the Home Route.

**The entire procedure of logging in a user is explained [here](https://docs.joinmastodon.org/client/authorized/) with an example**

***
# MediaDisplay
**Props** 
**States**
**Functions**

***
# MiniStatus
**Props** 
**States**
**Functions**

***
# Navbar
**Props** 
**States**
**Functions**

***
# Reply
**Props** 
**States**
**Functions**

***
# SearchAccount
**Props** 
**States**
**Functions**
***
# SearchTag
**Props** 
**States**
**Functions**

***
# ShareModal
**Props** 
**States**
**Functions**

***
# Sidebar
**Props** 
**States**
**Functions**

***
# Status
**Props** 
**States**
**Functions**

***
# UsernameEmoji
**Props** 
**States**
**Functions**