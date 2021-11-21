
## Description

This is a feature that reminds the user to either drink more water or to take a break.

Depending on the browser it could display a `System Notifications` toggle, this uses the notification api from the browser to display real notifications in the operating system, this is usually supported by desktop browsers but it's not supported on any browser in iOS (_They all are WebKit_).

If `System Notifications` are disabled or are not supported by the browser, we also display a custom notification in the app itself.

There are two types of reminder:
- `water`: Which reminds the employee to drink water
- `break`: Which reminds the employee to take a break

For each of this reminders you are able to configure:
- `enabled`: Which enables or disables the reminder
- `Start`: Time during the day when the reminders are going to start working
- `End`: Time during the day when the reminders stop working 
- `interval`: _In Minutes_. How frequent you want to be reminded.

## How does it work
When the application loads, we get the beginning and the end of the reminders and we get the interval. With these three values we calculate a set of points in time in the future when we need to run each notification, if we start the application before the start time, our reference is the start time, if we start the application after the start time but before the end time our reference is going to be the current time.

In `Javascript` there is a function call `setTimeout` which enables you to run code after a set period of time, since we already calculate the offset of each reminder using the current time as the reference, after that you run a `setTimeout` by each offset and the browser takes care of reminding the employee.

