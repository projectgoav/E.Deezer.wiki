*Note:* This page is for 2.1.0 version of E.Deezer and later.

As of V2.1.0 you are able to provide an OAuth access token to E.Deezer which allows access to a user's information. The Deezer API **doesn't** provide an authentication endpoint without showing a webpage for users to accept your applications permissions and so you will need to provide this yourself. Read more here - [Deezer Docs on OAuth](http://developers.deezer.com/api/permissions).

##Providing an Access Token
Once an you have [[Created a session | getting-started]] the returned Deezer object provides a `login()` and `logout()` methods.

You provide your access token via `login()`. This method requires you to pass in your **access token**. You can generate one on [Deezer API Explorer](http://developers.deezer.com/api/explorer).

E.Deezer will use this token to find out what permissions it grants. This also checks if the token is valid. 

If the token is **invalid** a DeezerException will be thrown with the message: *Your access token has expired or in invalid. Deezer responded with result 300 - OAuthException*. [[Read more about Exceptions | getting-data#exceptions]]. 

**Note:** Anytime this Exception occurs, E.Deezer will clear the access token and you'll have to provide a new one.

If the token is **valid** you are able to use the [[user | user]] methods.

```
//Creating a session
var Deezer = DezzerSession.CreateNew();

//E.Deezer checks the token is valid
try { await Deezer.login("access_token"); }
catch (Exception e) 
{
 /* Process Exception */
}


//Hurray, it's worked
//Example, get the user's 'flow'
var userFavourites = Deezer.User.GetFlow();
```

##Logout
If you wish to clear the access token you can call `logout()`. This clears the access token and you'll have to provide a new one.

**Note:** Anytime a DeezerException occurs with code **300** (OAuth Exception), E.Deezer will automatically call `logout()` and clear the access token. You'll have to provide a new one again after this.