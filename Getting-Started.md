#Getting Started

*Note:* This page is for 2.X.X.X versions of E.Deezer or later. [Previous Version](#V1)


#V1

*Note:* This **only** applies to 1.X.X.X version of E.Deezer. [Current Version](#Getting Started)

The easiest way to get started is download our [Nuget Package](www.nuget.org/packages/E.Deezer)

All functions are provided with these 2 namespaces:

    E.Deezer        //Base connection objects
    E.Deezer.Api    //Deezer API objects

### Accessing the Deezer API

To start accessing the Deezer API you'll need to create a **DeezerSession** object. Once created you'll need to a **DeezerClient** with the newly created session. You can use the Deezer API with the Client. The following snippet shows how to create a Client.

**_Note_** The **DeezerSession** will handle OAuth requests for the application. This has not been implemented yet so although the parameters are required they are currently not used.

    //A username to use with Deezer
    //NOTE: Not currently used. Can be set to string.Empty
    string USERNAME = [USERNAME];

    //Your application ID on developers.deezer.com
    //NOTE: Not currently used. Can be set to string.Empty
    string APPLICATIONID = [APP ID];

    //Your application secret on developers.deezer.com
    //NOTE: Not currently used. Can be set to string.Empty
    string APPLICATIONSECRET = [APP SECRET];

    //Requested application permissions
    //Can except multiple (DeezerPermissions.Email | DeezerPermissions.History)
    //DeezerPermissions.OfflineAccess is equivalent to all permissions
    //See permissions section of developers.deezer.com
    DeezerPermissions PERMISSIONS = DeezerPermissions.Email;

    //Create a session with this information
    DeezerSession Session = new DeezerSession(USERNAME, APPLICATIONID, APPLICATIONSECRET, PERMISSIONS);


    //Use this session to create a DeezerClient
    //Use this to access the Deezer API!
    DeezerClient Client = new DeezerClient(session);
