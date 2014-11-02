# Troubleshooting / FAQ

### Search results not relevant / differ from YouTube

By default mps-youtube is set to search for videos in the music category. To change this to all categories, enter:

`set search_music false`

and then try your search again.

### Downloaded audio files don't play in iTunes / other player

see [Issue 135](https://github.com/np1/mps-youtube/issues/135) for a workaround

### Not enough search results

Use `set max_results 50` to increase the result size list to 50. Also enter `n` and `p` to view the next/previous page of results

### I can stream audio but can't see the video

By default mps-youtube is set to play audio only. To view video output, enter:

`set show_video true`
