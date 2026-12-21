# FootShot: Football Club Management System

A web application for running a football club, built as a university team project (CSE 3100, August 2022). Each kind of user logs in through their own page and sees only their own tools.

**Demo video:** https://youtu.be/ms-NFKVpM1k

**Stack:** PHP, MySQL, HTML, CSS, Bootstrap

## What it does
- **Four roles with separate logins:** admin, manager, coach and staff.
- **Admin:** adds and edits players, coaches, managers, staff, matches, stadiums, tournaments, events, fans and gallery items, and records cashbook entries.
- **Manager:** views team and match schedules, tournaments, events, stadiums, training, fans and opinions, and checks the cashbook by month and year.
- **Coach:** views the teams, players and training sessions.
- **Staff:** views and submits opinions.

[Add 2-3 screenshots here: admin dashboard, manager schedule, cashbook]

## Team
- Kazi Atiqur Rahman ([@kaziatiqurrahman01](https://github.com/kaziatiqurrahman01)): created the original repository
- Faiyaz Ahmed Rabbi ([@AR327](https://github.com/AR327))

## My contribution (Faiyaz)
- Designed the 14-table MySQL database.
- Built the login and role-based access for the four user types.
- Built the admin area (adding players, coaches and matches) and the manager area (schedules, cashbook, events).
- Presented the project demo with Kazi.

## Run it locally
1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Open phpMyAdmin and import `Database/FootballClubManagement.sql`. The app expects a database named `club`.
3. Copy this folder into `htdocs` and open `http://localhost/FootShot-CSE3100/`.

The app connects as `root` with an empty password, which is the XAMPP default. Change this before using it anywhere other than your own machine.

## Notes
This is a student project. It has no password hashing or protection against SQL injection, so don't use it as-is for real data.