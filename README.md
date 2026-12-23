# Current Song Playing Guitar Tab

This opens the guitar tab for whatever you're playing on Spotify. It checks your current track every five seconds, and when the song changes it searches Songsterr and opens the matching tab in Chrome.

## Run it

You need Chrome, Python 3, and a Spotify app from the [developer dashboard](https://developer.spotify.com/dashboard).

```bash
cd Spotify
pip install spotipy selenium beautifulsoup4
python main.py
```

Before the first run, put your own app's client ID, client secret, and redirect URI in `spotify_info.py`. Don't commit them.

If Songsterr has no tab with a matching artist and title, the browser stays on the search results. Songs with several artists are the most likely to miss, because all of the names go into the search.

[License](LICENSE)
