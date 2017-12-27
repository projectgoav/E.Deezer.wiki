# Searching

A search can be conducted once a [[session has been created|getting-started]] for [[albums|album]], [[artists|artist]], [[playlists|playlist]], [[tracks|track]] and [[radio|radio]]. 

- **Search methods support [[pagination|getting-started#pagination]]**

```C#
var artistSearch = await Deezer.Search.Artists("Skillet"); //Search for artists named 'Skillet'

var trackSearch = await Deezer.Search.Tracks("love", aCount: 100); //Find the first 100 tracks which contain 'love'
```