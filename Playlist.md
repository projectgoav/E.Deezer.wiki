[Deezer API Reference](http://developers.deezer.com/api/playlist)

##Public Properties
- Id _(uint)_ - Deezer ID of this Playlist
- Title _(string)_ - Title of this Playlist
- Public _(bool)_ - Set to true if this Playlist is public
- NumTracks _(uint)_ - Number of tracks in this Playlist
- Link _(string)_ - www.deezer.com link to this Playlist
- CreateName _(string)_ - Username of user who made this Playlist
- IsLovedTrack _(bool)_ - Set to true if this Playlist is the "Loved Tracks" playlist
- Rating _(int)_ - User's Rating of this Album _**(from V2.2.0 and later)**_

*Note* - The *Rating* will always be 0 unless an access token has been provided or the user associated with the access token has not yet rated the Album.

##Public Methods

####GetTracks()  
API Reference = `album/[id]/tracks`    
[[Custom Sizes|getting-data#custom-sizes]] = Yes      
Returns: *IEnumerable\<[[ITrack|track]]\>* -  The Playlist's tracks.     

####Rate(int aRating)
API Reference = `playlist/[id]?note=[aRating]`       
Permissions = `basic_access`       
Returns: _bool_ - True if successful, False if something went wrong.       
Exceptions:     
* **ArguementOutOfRangeException** - Thrown if the rating is not within the range 1-5 (inclusive); 
* **NotLoggedInException** - Thrown if there is no active access token (See [OAuth])
* **DeezerPermissionsException** - Thrown if the access token provided doesn't have the required rights for this operation. 

####GetPicture(PictureSize aSize)   
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *string* - The link to the image of the specified size or string.Empty if no image exists.        

####HasPicture(PictureSize aSize)
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: *bool* - True if image exists, otherwise false. 