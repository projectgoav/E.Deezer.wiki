[Deezer API Reference](http://developers.deezer.com/api/album)

##Public Properties

- Id *(uint)* - Deezer ID of this Album
- Title *(string)* - Title of this Album
- Link *(string)* - www.deezer.com link to this Album
- ArtistName *(string)* - Name of Album's artist
- Artist *([[IArtist|artist]])* - Album's artist object

##Public Methods

-`GetTracks()`      
API Reference = `album/[id]/tracks`    
Returns: The Album's tracks. **This doesn't support custom sizes. See - [[ Getting Data|getting-data#custom-sizes]]**    

-`GetCover(PictureSize aSize)`    
Params:
    * aSize - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.           
Returns: *(string)* The link to the image of the specified size or string.Empty if no image exists.        

-`HasCover(PictureSize aSize)`     
Params:
    * aSize - The size of image. Use PictureSize enum values SMALL, MEDIUM or LARGE.         
Returns: True if image exists, otherwise false. 