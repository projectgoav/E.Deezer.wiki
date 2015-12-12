[Deezer API Reference](http://developers.deezer.com/api/artist)

##Public Properties

- Id *(uint)* - Deezer ID of this Artist
- Name *(string)* - Title of this Artist
- Link *(string)* - www.deezer.com link to this Album
- ArtistName *(string)* - Name of Album's artist
- Artist *([[IArtist|artist]])* - Album's artist object

##Public Methods

####GetTrackList()     
API Reference = `artist/[id]/radio`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes    
Returns: *IEnumerable\<[[ITrack|track]]\>* - A collection of tracks by this artist.  

####GetTopTracks()      
API Reference = `artist/[id]/top`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes    
Returns:*IEnumerable\<[[ITrack|track]]\>* - A collection of the top tracks by this artist.  

####GetAlbums()    
API Reference = `artist/[id]/albums`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes    
Returns: *IEnumerable\<[[IAlbum|album]]\>* - A collection of albums by this artist.  

####GetRelated()     
API Reference = `artist/[id]/related`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes    
Returns: *IEnumerable\<[[IArtist|artist]]\>* - A collection of artists related to this artist.

####GetPlaylistsContaining()  
API Reference = `artist/[id]/playlists`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes    
Returns: *IEnumerable\<[[IPlaylist|playlist]]\>* - A collection of playlists featuring this artsit.

####GetCover(PictureSize aSize)  
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *string* - The link to the image of the specified size or string.Empty if no image exists.        

####HasCover(PictureSize aSize)    
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: *bool* - True if image exists, otherwise false. 