
## Description
This features enables employees to book a meditation room, each session is limit to `30 minutes` with no space in between. 

## Interval
Each meditation room has a specific interval, this is configurable by the system so is possible to have longer intervals in different meditation rooms.

## Working hours
Each meditation room has a specific time range when day operate, with the values `startAvailableTime` and `endAvailableTime` where `endAvailableTime` should always be bigger than `startAvailableTime`.

Using the interval and the `startAvailableTime` as reference we get an amount of reservation slots that starts filling until you reach the `endAvailableTime`.

Only available slots that can fulfill the `interval` will be displayed for example if you have a time range from `22:00` to `23:15` and the interval is `45 minutes` you will only get one slot, from `22:00-22:45` because the next slot would be from `22:45-22:30` and the `endAvailableTime` is before the session end.

## Reservation
A user can only hold one reservation at a time, this is to avoid `resource hogging`, employees start stacking reservations, and you can only make reservations for the same day.

This doesn't mean that you can't use the meditation room more than once a day, if you get a reservation at `8:00` and you finish `8:30` you can make another reservation for `17:00`.