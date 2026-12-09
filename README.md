# Steady

A personal health-plan PWA: daily checklist, French meal plan (lunch batch-cook rotation, dinners, breakfasts with cost and calorie breakdowns), daily weight log with 7-day average, and a 12-week run/walk plan with an interval timer, and a Garmin page (Forerunner 265 + Garmin Coach, pulled hourly by the home server, ~/garmin/fetch.py). Garmin Coach decides the run days.

Plain HTML/CSS/JS, no build step. All data stays in the browser's localStorage on the device. Bump `VERSION` in `sw.js` on every change so installed copies update.
