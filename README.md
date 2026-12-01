# Library Volunteer Management

A mobile-friendly web app that moves library volunteer sign-ups online. Volunteers create a profile, pick open shifts and track their hours, while library staff approve volunteers, check them in and generate reports.

Built in 2017 for Austin public libraries.

> The code here has been stripped of the credentials used in production.

## Why

Volunteer sign-ups were tracked by hand, and volunteers who could not commit to a fixed weekly slot were left out. Moving the process online opens it to a larger pool of volunteers and removes the manual hour tracking for staff.

## Features

- **Accounts and approval:** Volunteers sign up through a secure login, and an administrator approves or rejects each one
- **Shared calendar:** Approved volunteers can sign up for any open slot across multiple days, and both staff and volunteers can see the schedule
- **Shift swaps:** Dropping a shift automatically emails the group to find a replacement
- **Check-in and hour tracking:** Staff check volunteers in on arrival, and completed hours are recorded automatically
- **Reports:** Volunteers and administrators can generate and email hour reports

## Tech stack

Node.js, Express, MongoDB (Mongoose), Passport, Bootstrap, jQuery, Mailgun, Heroku

## Running it

```
npm install
npm start
```

The app expects a MongoDB connection and mail credentials, which are not included.

## Presentation slides

<details>
<summary>Show slides</summary>

![Slide 1](/slides/Volunteer-Web-App.png)
![Slide 2](/slides/Volunteer-Web-App-2.png)
![Slide 3](/slides/Volunteer-Web-App-3.png)
![Slide 4](/slides/Volunteer-Web-App-4.png)
![Slide 5](/slides/Volunteer-Web-App-5.png)
![Slide 6](/slides/Volunteer-Web-App-6.png)
![Slide 7](/slides/Volunteer-Web-App-7.png)
![Slide 8](/slides/Volunteer-Web-App-8.png)
![Slide 9](/slides/Volunteer-Web-App-9.png)
![Slide 10](/slides/Volunteer-Web-App-10.png)
![Slide 11](/slides/Volunteer-Web-App-11.png)

</details>

<details>
<summary>Show code walkthrough slides</summary>

![Code slide 1](/slides/Lib-Volunteer-Code-Dump.png)
![Code slide 2](/slides/Lib-Volunteer-Code-Dump-2.png)
![Code slide 3](/slides/Lib-Volunteer-Code-Dump-3.png)
![Code slide 4](/slides/Lib-Volunteer-Code-Dump-4.png)
![Code slide 5](/slides/Lib-Volunteer-Code-Dump-5.png)
![Code slide 6](/slides/Lib-Volunteer-Code-Dump-6.png)
![Code slide 7](/slides/Lib-Volunteer-Code-Dump-7.png)
![Code slide 8](/slides/Lib-Volunteer-Code-Dump-8.png)
![Code slide 9](/slides/Lib-Volunteer-Code-Dump-9.png)
![Code slide 10](/slides/Lib-Volunteer-Code-Dump-10.png)

</details>
