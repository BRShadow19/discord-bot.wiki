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