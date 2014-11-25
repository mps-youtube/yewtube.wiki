# Troubleshooting / FAQ

### Video / audio is not playing ("error: retrying") / "_ was not found on this system"

This is due to a bug in version 0.2.0, to resolve, set a player by entering `set player mplayer` or `set player mpv` (whichever is installed).

### Search results not relevant or differ from YouTube website

By default mps-youtube is set to search for videos in the music category. To change this to all categories, enter:

`set search_music false`

from within mps-youtube.

### Downloaded audio files won't play in iTunes / other player or can't be tagged

Install ffmpeg (or avconv), mps-youtube will use it to fix the container data.

### Not enough search results

Enter `n` and `p` to view the next/previous page of results

### I can stream audio but can't see the video

By default mps-youtube is set to play audio only. To view video output, enter:

`set show_video true`

from within mps-youtube.
