# Album

[Deezer API Reference](http://developers.deezer.com/api/album)

## Properties

A number of properties are yet to be supported.

- UPC
- ShareLink
- Genre
- Duration
- Fans
- Type
- Availability
- Explicit Lyrics
- Contributors

**Rating will always be 0 unless a [[user is logged in|user#login]] or that user has yet to rate the album.**

## Cover Image

You can check if the album has an image and get it's URL via the `[Has|Get]Picture` methods using the `PictureSize` enum to specify a size. 

## Tracklist

An album's tracklist can be fetched via `GetTracklist()` method. This doesn't support pagination.

## Rating and Favouriting

Once a [[user is logged in|user#login]] an album can be rated and favourited via the appropriated named methods.
