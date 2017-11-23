## Customising your Language Model with your Personal Spotify Playlists

This tutorial extends this [Medium post](https://medium.com/@alaa.saade/building-a-voice-controlled-home-sound-system-using-snips-and-sonos-2aaf16523ce9) and explains how to customise your Snips music voice assistant so that it knows your personal playlists, favorite artists and songs. This will allow you to play them on your Sonos speaker using voice.

1. Clone the `snips-skill-sonos` repo

We call the piece of code that does an action based on the output of the Snips voice platform a `skill`. The skill that handles the interaction between Snips and both Spotify and Sonos is available in this [repo](https://github.com/snipsco/snips-skill-sonos). In order to clone it locally, issue the following commands in a terminal on your computer (there is no need to do this on a raspberry pi)
```
git clone git@github.com:snipsco/snips-skill-sonos.git
cd snips-skill-sonos
pip install .
```
This will install the required packages for the skill to work.

2. Get your playlists, favorite artists and songs

We have included a convenience script to make this step very easy. All you have to do is issue the following command

```
python get_spotify_user_data.py XXXXX.... artists.txt tracks.txt playlists.txt
```
where `XXXX…` is your Spotify refresh token which you can get from this [app](https://snips-spotify-login.herokuapp.com/). The previous command will create three files (`artists.txt`, `tracks.txt` and `playlists.txt`) containing respectively your favorite artists and tracks as evaluated by Spotify, and the complete list of your playlists. Now let's teach your assistant about them!

3. Customising your assistant

Head to the [Snips console](https://console.snips.ai) and open your Sonos assistant. We will *fork* the Music Player bundle in order to customise it. This is done by clicking on the bottom right corner of the bundle and then selecting `Fork`.
