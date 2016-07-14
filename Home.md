Mission: To make Shade so easy to use it would be trivial to implement any classic NES game in a short period of time.

Engine Ideas
============

Engine
------
* main game loop
    * updates and draws entities
    * facilitates collision detection
* Dev mode
    * flag to enable it added at build time
    * when enabled will open second window or overlay on screen dev info
    * info can include things like timings 
    * can also enable drawing Sprite boundaries or hit box
    *  can also pause or slow game timers to inspect objects.

Sprites
-------

* needs to handle flipping horizontal
* needs to support palate swapping or color replacement (pre-lighting)

Animation Wrapper
-----------------

* JSON format
* reference animations by name rather than indexes.

Lighting Package
----------------

* TODO: Determine types of lights to initially support


Archive interface for reading assets from an archive
* Start with tar archives
* Later create a hash archive format

Audio Manager
-------------

This should make it easy to play:
* Wav/MP3 files.
* Music Tracker/MIDI files.

Organization
------------

Maybe move util out of core. With the distinction being:
* core - things that don't make sense outside of shade (entities, ...)
* util - things that might still be useful outside of shade (loading sprites, loading tiled maps, reading archives of content, ...)

Useful Tools
------------

1. Sprite animation tool allowing:
    * viewing sprites
    * switching between animations
    * speeding up/down animations
    * viewing sprites/animations with lighting
