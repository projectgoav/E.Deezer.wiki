*Note:* This page is for 2.X.X.X versions of E.Deezer and later. [[Previous Version|V1]]

Every method in E.Deezer returns an [IEnumerable](https://msdn.microsoft.com/en-us/library/system.collections.ienumerable%28v=vs.100%29.aspx) collection. This can be easier iterated over, or stored in anything that implemented the **IEnumerable** interface - i.e [List](https://msdn.microsoft.com/en-us/library/6sh2ey19%28v=vs.100%29.aspx). 

This collection will be made up with on of the following interfaces, matching to an object in the Deezer API. Each object has a selection of methods where you are able to browse further into the Deezer library.
```
var genre = await Deezer.Browse.Genre.GetCommonGenre();    //Gets the most common Genre used by Deezer
foreach(var g in genre)
{
    //For each genre, get up-to 40 of the newest releases.
    var releases = await g.GetReleases(40);

    /* Do something... */
}
```
   
*Click on one to see more information and available methods*
* [[IAlbum|album]]
* [[IArtist|artist]]
* [[IGenre|genre]]
* [[IPlaylist|playlist]]
* [[ITrack|track]]

Example:
```
List<ITrack> tracks = Deezer.Browse.Charts.GetTracksChart();
```
All methods that make an API request are prefixed **Get**.

## Custom Sizes

Most methods to obtain data from the Deezer API have 3 different versions. Methods which don't are marked in their respective object's documentation page (*See Above*). The versions are as follows:
```
Get.....();                               //(A)
Get.....(uint aCount);                    //(B)
Get.....(uint aStart, uint aCount);       //(C)
```

####A
This version will return **up-to** * 25 items, starting at very first item.    
Every request will have `index=0&limit=25` added to it.

The default value is 25, however this can be changed, using the overload `DeezerSession.CreateNew(uint aDefaultResponseSize)` method. Any calls to **A** will use this value instead.

####B
This version will return **up-to** * the number specified in *aCount* items, starting at the very first item.    
Every request will have `index=0&limit=[aCount]` added to it.

####C
This version will return **up-to** * the number specified in *aCount*, starting at the item specified in *aStart*.    
Every request will have `index=[aStart]&limit=[aCount]` added to it.

\* If you specify more items in *aCount* than Deezer has in the library Deezer will return as many as it is able to.   
[Read more about Global Parameters](http://developers.deezer.com/api/parameters)

## Exceptions

Every API request E.Deezer makes can result in 2 types of exceptions being thrown:
* Request Exceptions
* Deezer Exceptions

And as of V2.1.0:
* OAuth Exceptions

You must ensure you check for these. The best way to do this is wrap your API call in a try/catch.

```
try { Deezer.Some.Call(); }
catch (Exception e)
{
  /* Process Exception... */
}
```

####Request Exceptions
These exceptions will be related to the user's internet connection. **These exception generally mean that there is a problem with the internet connection.**    
Examples:
* The user doesn't have an active internet conneciton.
* The request never recieved a response

####Deezer Exceptions
These exceptions are may occur if the request to the API was successful but Deezer didn't like something about it. These exceptions match exactly to those found in the [Deezer API Docs](http://developers.deezer.com/api/errors).

####OAuthExceptions
As of V2.1.0, an OAuth expcetion may occur when calling a [[ user | user]] method. These are caused if your provided **access token** is no longer valid or it doesn't give E.Deezer the permissions it needs to perform the operation. [[Read More | OAuth]]
