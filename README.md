# Sanskar's assistant

A personal work assistant with a daily briefing, tasks, reminders, notes, a focus timer, a timesheet and a review. It is a plain web page with no build step.

## Put it online

In this repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save. The site address is https://sanskarp661-sudo.github.io/Officetracker/

## Use your own data

`data.json` holds made-up sample data. To see your own day, press **Load my data file** at the bottom of the site and choose your file. It is saved only in that browser and is never uploaded.

This repository is public. Never commit real client names, tickets or timesheets. Name your own file `my-data.json`, which Git ignores here.

To make ticket IDs and shortcuts open your own tools, add this to your file:

```json
"links": { "jira": "https://your-company.atlassian.net", "keka": "https://your-company.keka.com" }
```

## What the assistant understands

This website version runs in the browser without AI. Type a ticket number or name to search, or start with `add task`, `remind me to` or `note`. Reminders appear only while the page is open.

## Run it on your computer

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
