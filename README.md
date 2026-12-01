# Song request setup page

The one-time page streamers use to connect Spotify to the Pogly song request widget.
It runs entirely in the browser: it exchanges a Spotify login for a login code using PKCE and sends nothing anywhere except Spotify.

Live page: https://xinx-dev.github.io/song-request-setup/

## Queue manager

https://xinx-dev.github.io/song-request-setup/queue/

See and manage the song request queue live: drag to reorder, remove, add songs, skip, open/close requests and set the volume.
Enter the Twitch channel and the manager key (the widget's `sr_manager_key` setting). The page and the widget talk through
The page and the widget talk through two free public MQTT servers (HiveMQ and Mosquitto) at the same time. Everything is encrypted with a key derived from the manager key, so the servers only relay unreadable text.

## Queue for viewers (read-only)

https://xinx-dev.github.io/song-request-setup/queue/view/?channel=CHANNELNAME

Anyone can open this to see what's playing and the full queue, type their Twitch name to find their songs, and see roughly how long until each one plays.
It can't change anything. The widget's `sr_public_queue` setting (on by default) controls whether it gets updates.
