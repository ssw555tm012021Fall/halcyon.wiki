## Description
The application provides a list of guided meditation recording, it shows the creator of the recording

The application enables users to `play`, `pause` and `cancel` the meditation, it also display how long it is and the current progress.

## How does it work?
This are just `.mp3` files and they have an specific length in seconds, once they start playing we subscribe to an event that tracks what is the current second.

We calculate the percentage of the progress and apply that to the progress bar, and we do a difference between the current length with the total length of the recording, in seconds, and we transform that into a `minute:seconds`.