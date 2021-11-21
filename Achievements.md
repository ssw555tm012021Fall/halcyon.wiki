## Description
In the Home Screen you are going to be able to see a timeline of achievements this achievements are divided in two types:
- Awards
- Goals

### Awards
This are activities that already pre-defined in the system, this are activities that are tracked in the background and once the employee complete one with at it to the timeline

### Goals
Goals are activities that are set by the user itself, this activities are tracked in the background and once they are achieved it get add it to the timeline

## How does it work
The application tracked every time a user do an event and sends it to `POST /events`. Internally this endpoints add the event to the database. 

Internally we get all the goals of the employee and the awards and we try to calculate if that event complete any of those. Right now we are handling this in the same `request-response` lifecycle but the correct way would be send the signal as a message and then a message broker will make sure that another service handle the request, so the replies are faster for the end user.

### Awards
For awards we first get a list of all the awards that are not complete by the employee, then for each awards we request the events that happens in the range of time of that award:
- `daily`: We get all the events from the beginning of the current day _00:00:00_ to the last second of the day _23:59:99_.
- `weekly`: All the events between the beginning of the week (Monday) to the last day of the week (Sunday)
- `monthly`: All the events from the first day of the month to the last day of the month
- `yearly`: All the events from the first day of the year to the last day of the year.

Once we get all the events we compare that to the target value, and if the amount of the completed events are same or larger than the target event for the award, we add that award to the employee.

### Goals
For the goals we get a list of all the goals of the employee, an employee can only have one type of frequency (`daily`, `weekly`, `monthly` and `yearly`) for each type of event (`water`, `break`, `meditation`, `guided_meditation`).

Once we have all the goals we ask if we already achieve that goal, if we ask for a completed goal and we find a record that is between the frequency of the goal, following the same logic from awards, then we ignore that goal for the time being.

If we didn't find a record that match the frequency and the event of the goal, we get all the events between the range of the frequency and we count them, if the amount is same or larger than the target value we add that record to the achievements.

Frequencies are not related one another, if for example the goal is drink 5 times `daily` and we have another goal that is drink 6 time `weekly`, if we send the sixth event the daily doesn't get modify but that event will affect the weekly goal.