## Description
This application, `halcyon`, is to help with the mental health of the employees, it's provided as a `pwa` which enables the user to use it either as a website or a standalone application.

## Technical Description
This application is built in two parts:
- Front-End
- Back-End

### Front-end
For the front-end, the application is built on [react](https://reactjs.org/), we use [react-router](https://reactrouter.com/) as the routing layer and that library uses the [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) that exists in all the browser.

This application can be installed as a PWA, if you open the application in a [Chromium Based](https://www.chromium.org/) browser ([Brave](https://brave.com/), [Edge](https://www.microsoft.com/en-us/edge/business), [Chrome](https://www.google.com/chrome/)) you will be able to install it as a standalone app on a laptop or a desktop, it also works on mobiles, you can open Chrome in android and install it as an app, and we can even package it and deploy in the google store, and in iOS, you can install it as a bookmark app which will provide an icon in the home screen.

This application does not require a specific server to run, once build you can run any static assets server and the application would work.

### Backend 
In the backend, we are using [python](https://www.python.org/) and [Django](https://www.djangoproject.com/), and we are using PostgreSQL as the database.

### Integration
To avoid friction during development and integration we created a [OpenApi](https://swagger.io/specification/) specification, which you can find in the following [file](https://github.com/ssw555tm012021Fall/halcyon/blob/main/OpenApi.yml), which describes a contract that the backend must adhere, is a list of endpoints and data structures that the back-end is going to return in any particular condition with their possible responses and errors.

You can copy and paste the content of that file in [Editor Swagger](https://editor.swagger.io/) and you will be able to run the API, this also creates the groundwork for future development that enables developers to create new client applications, like native iOS and Android apps, to include into the company portfolio of offerings.

## Credentials
For testing the application you can go to [Halcyon](https://halcyon.vercel.app/) website.


| Credential | Value |
|:--|:--|
| Username | `test@gmail.com` |
| Password | `password` | 

## Feature List
- [Achievements](https://github.com/ssw555tm012021Fall/halcyon/wiki/Achievements)
- [Moods](https://github.com/ssw555tm012021Fall/halcyon/wiki/Moods)
- [Meditation Rooms](https://github.com/ssw555tm012021Fall/halcyon/wiki/Meditation-Rooms)
- [Nature Sounds](https://github.com/ssw555tm012021Fall/halcyon/wiki/Nature-Sounds)
- [Meditation](https://github.com/ssw555tm012021Fall/halcyon/wiki/Meditation)
- [Personality Detection](https://github.com/ssw555tm012021Fall/halcyon/wiki/Personality-Detection)
- [Reminders](https://github.com/ssw555tm012021Fall/halcyon/wiki/Reminders)
- [Goals](https://github.com/ssw555tm012021Fall/halcyon/wiki/Goals)
- **Bonus**: [MFA](https://github.com/ssw555tm012021Fall/halcyon/wiki/MFA)

## Pending 
- [ ] Marketing Page
- [ ] Activities suggestions based by personality type
- [ ] Navigation layout for tablets and desktop
- [ ] Passwordless Authentication 
- [ ] QR Code generator for Meditation rooms
- [ ] iCal Integration