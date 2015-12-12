#Getting Started

*Note:* This page is for 2.X.X.X versions of E.Deezer and later. [[Previous Version|V1]]

E.Deezer uses the following namespaces:   
```
E.Deezer        //Main Deezer client + API access classes
E.Deezer.Api    //The Deezer API Objects (Artist, Album, ... etc)
```
###Creating a Session

E.Deezer requires you to create a **Session** before being able to use the API. Create by calling **CreateNew()**:   
```
 var Deezer = DeezerSession.CreateNew();
```

This will return a **Deezer** object which you will use to [[browse|browse]] and [[search|searching]] the Deezer API with .NET!  

Example:     
```
 var search = await Deezer.Search.Albums("Abba");            //Search Deezer for Albums by Abba
 var browse = await Deezer.Browse.Charts.GetTracksChart();    //Browse the Track chart
```



