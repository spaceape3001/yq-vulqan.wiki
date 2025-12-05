**This is a multithreaded library, please code accordingly!**


## Standard Threads

An application can enable the standard threads, which are intended to be dedicated to particular tasking.

* **App** -- Application/main thread, will always be present.  (Input will occur here too.)
* **Audio** -- Audio processing
* **Auxillary** -- Auxillary Input
* **Edit** -- For things under edit
* **Game** -- Game processing logic
* **IO** -- I/O related tasks (ie saving, loading)
* **Network** -- Network related tasks
* **Sim** -- Simulation related things (ie, physics)
* **Task** -- Longer background tasking
* **Viewer** -- Viewer (ie, the vulkan, rendering)

_Note: More can be defined as the need arises._
