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

* `handleAuth()` - Step 2 of 2 in logging in the user. It takes in the `client_id`, `client_secret` and the authorization code to [return the user's access token](https://docs.joinmastodon.org/methods/oauth/#authorize) which will be necessary to make many of the API calls used in this project. Finally the newly obtained `access token` is used to [verify the credentials](https://docs.joinmastodon.org/methods/apps/#verify_credentials) of the logged in user. This completes the login process and the user is redirected to the [Home Route](https://github.com/Vikalp-Social/mystodon/wiki/Routes#home).

**The entire procedure of logging in a user is explained [here](https://docs.joinmastodon.org/client/authorized/) with an example**

***
# MediaDisplay
**Props (passed from the Status Component)** 
* _mediaList_ - list of all media attachments to be displayed in the Status Component

**Uses a carousel imported from the `react-bootstrap` library to display images and videos**

***
# MiniStatus
**Props (passed from the Reply Component)** 
* _instance_ - instance which the status was posted from
* _post_ - data of the status

**States**
* _text_ - stores the content of the status that is displayed in the reply modal

***
# Navbar
**States**
* _search_ - stores the query to be searched
* _show_ - to show/hide the dropdown menu which appears by clicking profile image on the top right of the site

**Functions**
* `handleSubmit()` - submits the search query and redirects the user to the Search Route that displays the appropriate results.
* `handleLogOut()` - logs the use out and redirects to the login page. Clears and resets the variables stored in the browser's local storage.

***
# Reply
**Props** 
* _show_ - to show/hide the modal
* _close_ - to hide the modal
* _instance_ - the instance that the status is from
* _post_ - data of the status that is being replied to 
* _mentions_ - usernames of all the users mentioned in the original status  

**States**
* _replyText_ - stores the text of the reply to be posted. It is initialised by listing out all the user's mentioned in the original post.
```
const [replyText, setReplyText] = useState(() => {
        let str = `@${props.post.account.acct} `;
        props.mentions && props.mentions.map((mention) => {
            if(mention.acct !== currentUser.username){
                str += `@${mention.acct} `;
            }
        })
        return str;
    });
```
The user who posted the status is tagged first, followed by all the other mentions (if any) made by this user.

**Functions**
* `handleReply()` - uses the mastodon API to [post the reply](https://docs.joinmastodon.org/methods/statuses/#create) to the original status. It is the same as posting a status, with the only change being the use of the `in_reply_to_id` parameter in the body of the request.

***
# SearchAccount
**Props (passed from Search Route)**
* _user_id_ - id of the account being displayed
* _prof_ - profile picture/avatar of the account being displayed
* _username_ - username of the account being displayed
* _fullname_ - username displayed in a username@instance format
* _emojis_ - custom emojis present in the user's name or bio
 
**States**
* isFollowing - stores whether the account is being followed by the current user or not

**Functions**
* `checkRelation()` - [checks the relationship](https://docs.joinmastodon.org/methods/accounts/#relationships) of the current user with the account (Following/Not Following)
* `handleFollow()` - uses the mastodon API to [follow the user](https://docs.joinmastodon.org/methods/accounts/#follow)
* `handleUnfollow()` - uses the mastodon API to [unfollow the user](https://docs.joinmastodon.org/methods/accounts/#unfollow)

***
# SearchTag
**Props** 
* _name_ - name of the tag
* _talking_ - number of users posting about the tag

**States**
* _isFollowing_ - stores whether the tag is being followed by the current user or not

**Functions**
* `checkRelation()` - [checks the relationship](https://docs.joinmastodon.org/methods/tags/#get) of the current user with the account (Following/Not Following)
* `handleFollow()` - uses the mastodon API to [follow the user](https://docs.joinmastodon.org/methods/tags/#follow)
* `handleUnfollow()` - uses the mastodon API to [unfollow the user](https://docs.joinmastodon.org/methods/tags/#unfollow)

***
# ShareModal
**Props (passed from Status Component)**
* _show_ - to show/hide the modal
* _close_ - to hide the modal
* _link_ - the uri of the status

**uses the `react-share` to import the share buttons to various social media (Whatsapp, Reddit, Telegram, etc.)** 

***
# Sidebar
**States**
* _message_ - stores the text of the status to be posted

**Functions**
* `handleSubmit()` - [upload media](https://docs.joinmastodon.org/methods/media/#v2) attached to the post to Mastodon using the mastodon API
* `postStatus()` - [post the status](https://docs.joinmastodon.org/methods/statuses/#create) to Mastodon using the mastodon API

***
# Status
**Props** 
* _instance_ - the instance that the status is from
* _reblogged_ - whether the status is a reblog or not
* _post_ - data of the status/the status that was reblogged
* _postedBy_ - account of the user who posted the status
* _isUserProfile_ - if the Status Component is being rendered in the Profile Route
* _mentions_ - usernames of all the users mentioned in the status 
* _delete_ - function that handles the [deleting a status](https://docs.joinmastodon.org/methods/statuses/#delete) using the mastodon API
* _reply_ - whether the status is a reply
* _thread_ - whether the status is part of a thread

**States**
* _isEditing_ - show/hide the EditStatus Component 
* _Replying_ - show/hide the Reply Component
* _share_ - show/hide the ShareModal Component
* _text_ - stores the content of the status
* _isFavourited_ - stores whether the status is liked by the current user or not
* _isBoosted_ - stores whether the status is boosted/reposted by the current user or not

**Functions**
* `handleClick()` - navigate to the StatusPage Route of the status that was clicked on, redirects to the original status if clicked status was a reply
* `handleUserClick()` - navigate to the Profile Route of the user when the username on the status is clicked
* `handleFavourite()` - uses the mastodon API to [favourite](https://docs.joinmastodon.org/methods/statuses/#favourite)/[unfavourite](https://docs.joinmastodon.org/methods/statuses/#unfavourite) the status
* `handleBoost()` - uses the mastodon API to [boost](https://docs.joinmastodon.org/methods/statuses/#boost)/[undo boost](https://docs.joinmastodon.org/methods/statuses/#unreblog) of the status
* `formatData()` - format the number of likes/comments/reblogs based on their quantity

***
# UsernameEmoji
**Props (passed from Status/SearchAccount/Profile Route Components)**
* _name_ - username of the user
* _emojis_ - custom emojis present in the user's name or bio
 
**States**
* _name_ - stores the username of the user
* _emojis_ - stores an array of identified emojis present in the user's name or bio

**Functions**
* `emojis()` - identifies the emojis present in the username and appends them to the emojis array. All custom emojis are displayed in the `:shortcode:` format. We find for such instances and remove them from the username. The emojis are later added to the end of the username when the component is rendered.
```
function emoji(str){
	if(props.emojis && props.emojis.length){
		var t = str
		//search for emojis in the username and replace them with blank
		props.emojis.map(emoji => {
			if(t.search(emoji.shortcode)){
				t = t.replace(`:${emoji.shortcode}:`, "")
			        setName(t)
				setEmojis(prev => [...prev, emoji.url])
			}
		})
	}
}
```