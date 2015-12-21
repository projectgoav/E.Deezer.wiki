[Deezer API Reference](http://developers.deezer.com/api/track)

##Public Properties
- Id *(uint)* - Deezer ID of this Track
- Title *(string)* - Title of this Track
- Link *(string)* - www.deezer.com link to this Track
- Preview *(string)* - Url to a 30second preview of this Track **(V2.1.0 and later only)**
- Duration *(uint)* - Duration of this Track *(In Seconds)*
- ReleaseDate *(DateTime)* - The release date for this Track
- Explicit *(bool)* - Set to true if this Track contains explicit content
- ArtistName *(string)* - Name of this Track's artist
- AlbumName *(string)* - Name of the album to which this Track belongs
- Artist *([[IArtist|artist]])* - Tracks's artist object
- Album *([[IAlbum|album]])* - Album object to which this Track belongs

##Public Methods

####GetCover(PictureSize aSize)   
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *string* - The link to the image of the specified size or string.Empty if no image exists.        

####HasCover(PictureSize aSize)
Params: **aSize** - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: *bool* - True if image exists, otherwise false. 