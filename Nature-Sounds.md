## Description
The application provides a list of nature sounds that the employees can use for `unguided meditation`, once the employee select the sound they can choose the length they want to meditate or relax.

## How does it work?
Internally each of this sound is an `.mp3` file that has about `5-10 seconds` of length, the reason they are so short is because it makes them lighter, which translates in less bandwidth and faster downloads.

_How do you make them last that long?_

Since this sounds are basically samples, the sound itself is really repetitive, once the audio finish playing we just start it again, the change is so fast and so frequent that the user don't even notice where the sound begins and end. 

Once the timer finish we stop the audio and send the event to the `POST /event` endpoint.