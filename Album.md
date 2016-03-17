[Deezer API Reference](http://developers.deezer.com/api/album)

##Public Properties

- Id _(uint)_ - Deezer ID of this Album
- Title _(string)_ - Title of this Album
- Link _(string)_ - www.deezer.com link to this Album
- ArtistName _(string)_ - Name of Album's artist
- Artist _([[IArtist|artist]])_ - Album's artist object
- Rating _(int)_ - User's Rating of this Album _**(from V2.2.0 and later)**_

*Note* - The *Rating* will always be 0 unless an access token has been provided or the user associated with the access token has not yet rated the Album.

##Public Methods

####GetTracks()  
API Reference = `album/[id]/tracks`    
[[Custom Sizes|getting-data#custom-sizes]] = **No**   
Returns: _IEnumerable\<[[ITrack|track]]\>_ -  The Album's tracks.

####Rate(int aRating)
API Reference = `album/[id]?note=[aRating]`       
Permissions = `basic_access`       
Returns: _bool_ - True if successful, False if something went wrong.       
Exceptions:     
* **ArguementOutOfRangeException** - Thrown if the rating is not within the range 1-5 (inclusive); 
* **NotLoggedInException** - Thrown if there is no active access token (See [OAuth])
* **DeezerPermissionsException** - Thrown if the access token provided doesn't have the required rights for this operation. 


####GetCover(PictureSize aSize)   
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: _string_ - The link to the image of the specified size or string.Empty if no image exists.        

####HasCover(PictureSize aSize)
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: _bool_ - True if image exists, otherwise false. 