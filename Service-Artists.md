# Make Instance
```
$spotifyWebApi = new SpotifyWebApi([
        'clientId' => 'SPOTIFY_CLIENT_ID',
        'clientSecret' => 'SPOTIFY_CLIENT_SECRET',
        'accessToken' => 'ACCESS_TOKEN',
        'refreshToken' => 'SPOTIFY_API_REFRESH_TOKEN',
]);
```
## Do requests 

### Get an Artist
equal to - https://developer.spotify.com/documentation/web-api/reference/artists/get-artist/
```
$response = $spotifyWebApi->api()->provider(
        \SpotifyWebAPI\SpotifyServices::artists()::getArtist('0VjIjW4GlUZAMYd2vXMi3b')
)->getResult();
```

### Get an Artist's Albums
equal to - https://developer.spotify.com/documentation/web-api/reference/artists/get-artists-albums/
```
$response = $spotifyWebApi->api()->provider(
        \SpotifyWebAPI\SpotifyServices::artists()::getArtistAlbums('0VjIjW4GlUZAMYd2vXMi3b')
)->getResult();
```

### Get Artist's Top Tracks
equal to - https://developer.spotify.com/documentation/web-api/reference/artists/get-artists-top-tracks/
```
$response = $spotifyWebApi->api()->provider(
        \SpotifyWebAPI\SpotifyServices::artists()::getArtistTopTracks('0VjIjW4GlUZAMYd2vXMi3b')
)->getResult();
```


### Get Artist Realeated Artists
equal to - https://developer.spotify.com/documentation/web-api/reference/artists/get-related-artists/
```
$response = $spotifyWebApi->api()->provider(
        \SpotifyWebAPI\SpotifyServices::artists()::getArtistRelatedArtists('0VjIjW4GlUZAMYd2vXMi3b')
)->getResult();
```

### Get Several Artists
equal to - https://developer.spotify.com/documentation/web-api/reference/artists/get-several-artists/
```
$response = $spotifyWebApi->api()->provider(
        \SpotifyWebAPI\SpotifyServices::artists()::getArtists(['0VjIjW4GlUZAMYd2vXMi3b', '3PfIrDoz19wz7qK7tYeu62'])
)->getResult();
```