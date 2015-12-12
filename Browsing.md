You can browse the Deezer library through the *Deezer* object returned when [[creating a session|getting-started]]. 

The browse endpoint provides quick access to common parts of the Deezer API:

```
var commonGenre = await Deezer.Browse.Genre.GetCommonGenre() //Gets common genre used in Deezer library

//Gets the latest playlist chart for the default ('All') genre
var playlistChart = await Deezer.Browse.Charts.GetPlaylistChart() 
```

###Genre
####GetCommonGenre() 
API Reference = `genre/`    
[[Custom Sizes|getting-data#custom-sizes]] = **No**   
Returns: *IEnumerable\<[[IGenre|genre]]\>* -  A collection of the most common genre in the Deezer library

----

###Charts
####GetAlbumChart()  
API Reference = `chart/0/albums`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IAlbum|album]]\>* -  The albums in the chart for the default ('All') genre.

####GetArtistChart()  
API Reference = `chart/0/artists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IArtist|artist]]\>* -  The artists in the chart for the default ('All') genre.

####GetPlaylistChart()  
API Reference = `chart/0/playlists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IPlaylist|playlist]]\>* -  The playlists in the chart for the default ('All') genre.

####GetTrackChart()  
API Reference = `chart/0/tracks`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[ITrack|track]]\>* -  The tracks in the chart for the default ('All') genre.