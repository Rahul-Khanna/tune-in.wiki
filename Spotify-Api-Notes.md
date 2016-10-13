How To pull from spotify  

Base Url:  

    https://api.spotify.com/v1/

Get Followed Artists  

    https://api.spotify.com/v1/me/following?type=artist  
    limit=50  
    after = last artist id retrieved  

Get A User's Top Artists and Tracks  

    https://api.spotify.com/v1/me/top/{type}  
    type = artists or tracks  
    limit=50  
    offest= 51 etc  
    time_range= short_term (last 4 weeks), medium_term (last 6 months), long_term (several years of data)  

Get A User's Saved Album  

    https://api.spotify.com/v1/me/albums  
    limit = 50  
    offset = 51 etc  

Get User's Saved Tracks  

    https://api.spotify.com/v1/me/tracks  
    limit = 50  
    offset = 51 etc  

Get a list of a user's playlists, both owned and followed  

    https://api.spotify.com/v1/users/{user_id}/playlists  
    or https://api.spotify.com/v1/me/playlists  
    user_id  
    limit  
    offset  


    get the tracks from a playlist  
    https://api.spotify.com/v1/users/{user_id}/playlists/{playlist_id}/tracks  
    you can request only certain fields (make the request faster)  


Might Have to rely on Last.fm and Spotify Search to get updated tracks of an artist, as Spotify doesn't offer that service   
Question I posted on Stack: http://stackoverflow.com/questions/40020946/how-to-get-all-songs-of-an-artist-on-spoitfy   