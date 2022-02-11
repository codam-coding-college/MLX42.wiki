Welcome to the MLX42 wiki!

# Why was MLX42 developed?

MLX42 is what I deem the successor to the stale and outdated MiniLibX. 

MiniLibX was written (based on header dates) by Charlie Root and later updated by Olivier Crouzet, who is the Head of Pedagogy @ 42, more than a decade ago. The problem with that library is that the styling is completely out of place, it isn't norme, the documentation is not even existent, no malloc protection or any form of error handling just glorious segfaults and non-sense design decisions plague the library including the inability to run it on any platform, making the using of that library a chore.

Most of my 42 peers simply stated that "it is what it is" once I discovered this library. However, personally, I refused to let this cycle continue. So I made it my goal that during one of many Lockdowns to start exploring OpenGL in order to finally fix and replace this grave issue.

In my eyes, the 42 Network deserves high quality tools to teach people properly.

# What does it improve?

MLX42 aims to broaden documentation with this wiki section serving as the focal point for many new comers, students or even people wanting to learn OpenGL.

A list of improvements include:
* It is norme
* It is easy and straight-forward to install & compile.
* It is cross-platform (Linux, Windows & MacOS)
* Error handling, no more straight up segfaults.
* Clear and understandable English written documentation.
* No Leaks, compiles with `-fsanitize=address` effortlessly.
* No abstracted data types, only things relevant to OpenGL are abstracted.
* Open-source, find a bug? Send a PR to this repo!
* Useful extra features such as: 
    * Apply a custom application icon for your program.
    * Apply a custom cursor, finally you can have a cool fire sword cursor!
    * Universal enums for keycodes, mouse buttons, no more searching what keycode is for what OS.
    * Easy input handling, no more 3 different types of inputs (Events, masks, hooks). Just a single hook or if statement.
    * Custom XPM image format (XPM42).
    * An actual efficient `mlx_putpixel` function.
    * Ability to retrieve the delta time, now you can make fancy interpolations. 
    * Ability to retrieve monitor width and height as well getting and setting window position.
    * Ability to focus the window.
    * Ability to resize the window.

# Will it replace MiniLibX ?

That is the goal! In regards to the 42 Network, I will try to see if this is possible, in a perfect world it would just happen. However the main concern I have witnessed is "Can I just compile my existing project with this?" to which the answer is a _No_. There are too many function prototype differences to make a proper "drag & drop" replacement, it is however not too much work to convert an existing project, depending on how it was made.
