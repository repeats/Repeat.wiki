
Getting Started
===============

This is a guide (not comprehensive) for most basic features of Repeat.

The UI
======

Once launch, the program will host a local web server at [port 65401](http://localhost:65401). Note that this server is only hosted locally and is not visible to other machines in the same network.

Note that the program will also launch a tray icon like below

![tray_icon](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/tray_icon.PNG)

On the program home page, there are three main sections:

Code section
------------

This section is for writing new tasks and viewing code of existing tasks.

![code_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/code_section.PNG)

Task section
------------

This section is for managing existing tasks and quickly view their assigned activation hotkeys.

![task_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/task_section.PNG)

Log section
------------

This section is for viewing log messages. This includes info and error messages. Most error messages are shown in this section.

![log_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/log_section.PNG)

Record & Replay
===============

Mouse and keyboard activities can be recorded via the UI.
![Recording & playback](https://raw.githubusercontent.com/repeats/Repeat/master/demo_record_replay.gif)

There are the following options when replaying the recorded task:
1. Replay n times.
2. Add delay between replays.
3. Speed up replays (entering a number smaller than 1 means slow down).
4. Only record mouse clicks (i.e. ignore mouse movement). This is useful when recording long actions in which mouse movements are not used most of the time.

Creating and managing tasks
===========================

Task can be created by first compiling ![compile_task](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/compile_task.PNG) the source code, then add ![add_task](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/add_task.PNG) the compiled task to the current task group (see Groups section below).

Task activation
===============

Key chain
---------

Global key actions
------------------

Key sequence
------------

Shared variable
---------------

Phrase
------

Mouse gesture
-------------


Task Groups
============

