<p align="center">
  <img src=".github/readme-banner.svg" alt="Alarm banner" width="100%">
</p>

Alarm is an alarm app prototype designed around waking up gently instead of being shouted awake.


![Alarm list](screenshot.png)

## What it does

- Alarms organised in pastel categories with a next alarm countdown, repeat rules, a gradual wake option, snooze limits, and vibration patterns.
- Six synthesized wake sounds with previews.
- Optional wake challenges: maths, or tap the blobs.
- A sleep timer, and a history view that only reports what actually happened, including missed alarms.

## Status

Working prototype, built November 2026. Stated honestly inside the app: if the app is fully closed it cannot ring like a built-in alarm.

## Permission and scheduling audit, 19 December 2026

- Exactly four Android permissions, each tied to a feature: notifications, exact alarms, vibration, and rescheduling after reboot.
- Exact-alarm permission is checked and requested in the app, with the Android 14 denied-by-default case shown honestly in the checklist.
- One local notification is scheduled per enabled alarm at its next ring; stale schedules are cancelled first, repeats reschedule after dismissal.
- Stated limit: if the app is fully closed, Android may delay or block the alert, and a missed time is recorded as Missed, never as rung.
- No analytics, tracking, ads, or network calls. On-device ringing test still pending, so no device claim is made here.

## Showcase only

This repository is a showcase. It contains no source code and no build files, and nothing here is open source. The screenshot(s) above are showcase images only. See NOTICE.md.

## Contact

Built by Yash Dashrath, Pune, India.

- Email: yashdashrath18@gmail.com
- LinkedIn: https://www.linkedin.com/in/yash-dashrath
- Yash MediaWorks: https://www.linkedin.com/company/yashmediaworks/
