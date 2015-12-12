[Deezer API Reference](http://developers.deezer.com/api/playlist)

##Public Properties
- Id *(uint)* - Deezer ID of this Playlist
- Title *(string)* - Title of this Playlist
- Public *(bool)* - Set to true if this Playlist is public
- NumTracks *(uint)* - Number of tracks in this Playlist
- Link *(string)* - www.deezer.com link to this Playlist
- CreateName *(string)* - Username of user who made this Playlist
- IsLovedTrack *(bool)* - Set to true if this Playlist is the "Loved Tracks" playlist

##Public Methods

####GetTracks()  
API Reference = `album/[id]/tracks`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes      
Returns: *IEnumerable\<[[ITrack|track]]\>* -  The Playlist's tracks.

####GetPicture(PictureSize aSize)   
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *string* - The link to the image of the specified size or string.Empty if no image exists.        

####HasPicture(PictureSize aSize)
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: *bool* - True if image exists, otherwise false. 