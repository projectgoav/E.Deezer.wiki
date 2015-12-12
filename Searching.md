You can seach the Deezer Library through the *Deezer* object returned when [[creating a session|getting-started]]. 

The search endpoint provides access to the search methods of the Deezer API:
```
var search = await Deezer.Search.Tracks("Query") //Searching for tracks
```

####Albums(aQuery)  
Params: **aQuery** - A search term    
API Reference = `search/albums?q=[aQuery]`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IAlbum|album]]\>* -  The albums in the chart for the default ('All') genre.

####Artists(aQuery)  
Params: **aQuery** - A search term   
API Reference = `search/artists?q=[aQuery]`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IArtist|artist]]\>* -  The artists in the chart for the default ('All') genre.

####Playlists(aQuery)  
Params: **aQuery** - A search term   
API Reference = `search/playlists?q=[aQuery]`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IPlaylist|playlist]]\>* -  The playlists in the chart for the default ('All') genre.

####Tracks(aQuery)  
Params: **aQuery** - A search term   
API Reference = `search/tracks?q=[aQuery]`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[ITrack|track]]\>* -  The tracks in the chart for the default ('All') genre.