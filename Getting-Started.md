*Note:* This page is for 2.X.X.X versions of E.Deezer and later. [[Previous Version|V1]]

E.Deezer uses the following namespaces:   

```C#
using E.Deezer;         //Main Deezer client + API access classes
using E.Deezer.Api;    //The Deezer API Objects (Artist, Album, ... etc)
```

### Get started

E.Deezer requires you to create a **Session** before being able to use the API. Create by calling **CreateNew()**:  
 
```C#
 var Deezer = DeezerSession.CreateNew();
```

This will return a **Deezer** object which you will use to [[browse|browsing]] and [[search|searching]] the Deezer API. It's as simple as that!
 
```C#
//Examples...
 var search = await Deezer.Search.Albums("Abba");             //Search Deezer for Albums by Abba
 var browse = await Deezer.Browse.Charts.GetTracksChart();    //Browse the Track chart
```

More detail is covered in the [[browse|browsing]], [[search|searching]] and [[user|user]] pages.



