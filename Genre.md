*Note:* At present E.Deezer genre objects incorporate **Genre**, **Editorial** and **Chart** objects from the Deezer API, since they use genre Id's for their methods. 

- [Genre Reference](http://developers.deezer.com/api/genre)
- [Editorial Reference](http://developers.deezer.com/api/editorial)
- [Chart Reference](http://developers.deezer.com/api/chart)


##Public Properties

- Id *(uint)* - Deezer ID of this Genre
- Name *(string)* - Name of this Genre

##Public Methods

####GetArtists()  
API Reference = `genre/[id]/artists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IArtist|artist]]\>* -  Artists who fit into this Genre.

-----

####GetAlbumChart()  
API Reference = `chart/[id]/albums`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IAlbum|album]]\>* -  The albums in the chart for this Genre.

####GetArtistChart()  
API Reference = `chart/[id]/artists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IArtist|artist]]\>* -  The artists in the chart for this Genre.

####GetPlaylistChart()  
API Reference = `chart/[id]/playlists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IPlaylist|playlist]]\>* -  The playlists in the chart for this Genre.

####GetTrackChart()  
API Reference = `chart/[id]/tracks`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[ITrack|track]]\>* -  The tracks in the chart for this Genre.

-----

####GetSelection()  
API Reference = `editorial/[id]/selection`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IAlbum|album]]\>* -  A selection of albums, picked by the Deezer Team for this Genre.

####GetReleases()  
API Reference = `editorial/[id]/releases`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes   
Returns: *IEnumerable\<[[IAlbum|album]]\>* -  The latest album releases for this Genre.

####GetPicture(PictureSize aSize)   
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *string* - The link to the image of the specified size or string.Empty if no image exists.        

####HasPicture(PictureSize aSize)
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: *bool* - True if image exists, otherwise false. 