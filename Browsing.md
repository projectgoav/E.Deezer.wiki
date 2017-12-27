# Browsing

## Genre

A list of the common [[genre|genre]] can be fetched once you have [[created a session|getting-started]].

- **GetCommonGenre doesn't support pagination.**

```C#
var genre = await Deezer.Genre.GetCommonGenre();
```

## Charts

Deezer has charts for [[albums|album]], [[artists|artist]], [[playlists|playlist]] and [[tracks|track]] which can be fetched via `Deezer.Charts` once you have [[created a session|getting-started]].

Charts can be fetched individually or altogether. An optional `genreId` or E.Deezer `IGenre` object can be specifed to restrict the charts to that genre.

- **All chart methods have support for [[pagination|getting-started#pagination]].**
- **Deezer doesn't maintain charts for all genres and of all types.**


```C#
var currentChart = await Deezer.Charts.GetChart();  //Gets album, artist, playlist & track chart

var trackChart = await Deezer.Charts.GetTrackChart(); //Gets only the track chart

var genrePlaylistChart = await Deezer.Charts.GetPlaylistChart(10); //Gets the playlist chart for the genre with id 12. Genre can be fetched via Deezer.Genre.GetCommonGenre()

var top50 = await Deezer.Charts.GetAlbumChart(aCount: 50); //Gets top 50 albums
```


## Current User

Please see: [[user|user]]

