# Song request setup page

The one-time page streamers use to connect Spotify to the Pogly song request widget.
It runs entirely in the browser: it exchanges a Spotify login for a login code using PKCE and sends nothing anywhere except Spotify.

Live page: https://xinx-dev.github.io/song-request-setup/

## Queue manager

https://xinx-dev.github.io/song-request-setup/queue/

See and manage the song request queue live: drag to reorder, remove, add songs, skip, open/close requests and set the volume.
Enter the Twitch channel and the manager key (the widget's `sr_manager_key` setting). The page and the widget talk through
[ntfy.sh](https://ntfy.sh); everything is encrypted with a key derived from the manager key, so ntfy.sh only relays unreadable text.
