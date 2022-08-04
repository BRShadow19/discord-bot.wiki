## August 4th, 2022:
* Bot now has support for Spotify tracks and playlists!
  * Use the m!play command with a link to a Spotify track or playlist to hear your favorite music
  * Sending a Spotify playlist link will add all of the tracks in that playlist to the queue, just like a YouTube playlist
* Adding a playlist to the queue is now **much** faster
* New file: link_utils.py
  * This file contains some methods to help with differentiating between different types of links
    * YouTube video links, YouTube playlist links, Spotify track links, and Spotify playlist links



## August 1st, 2022:
* The code has been reorganized into multiple new files based on the type of command
  * All music commands are now located in **_music.py_** (formerly called **_bot.py_**)
  * All weather commands are now located in **_weather.py_**
  * The YTDLSource class has been moved to **_YTDLSource.py_**
* A new file called **_\_\_init.py___** has been added
  * This file contains the code which is responsible for initializing the bot itself
  * Loads the environment variables from token.env
  * Adds cogs to the bot which give the bot its command library
    * The current cogs are Music and Weather