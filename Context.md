# ErrorContext
A React Context that is used to keep track of and display any errors. It is also responsible for displaying Toasts on the bottom left corner of the screen.
the `ErrorProvider` Component wraps all the Routes in the `App.jsx` file. This ensures that the data and functions are available to all it's children. It contains both the Error modal and the Toast popup.

The Error Modal is displayed if any one of the children calls the `setError()` function. The error is then displayed on top of the page
The `setToast()` function also works in a similar manner.

***
# UserContext
A React Context that is used to store the information of the user that is currently logged in. The structure is as follows:
```
const [currentUser, setCurrentUser] = useLocalStorage("current_user", {
        name: "",
        username: "",
        instance: "",
        id: "",
        token: "",
        avatar: "",
    });
const [isLoggedIn, setLoggedIn] = useLocalStorage("logged_in",false);
```
Basic user details along with their logged in status is stored here. The `UserContextProvider` Component wraps `ErrorProvider` Component in `App.jsx` and subsequently wraps all the Routes.