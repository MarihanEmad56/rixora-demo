# Rixora AI · working demo

A clickable walkthrough of Rixora AI, the hotel concierge platform: a guest chat that answers from the hotel's own records, the staff task list those requests create, the hotel admin screens, and the owner dashboard.

Live: https://marihanemad56.github.io/rixora-demo/

## What is inside

- `index.html` — the whole demo. One static page, no build step, no server, no network calls.
- State is kept in the browser's localStorage, so requests, rates and reviews survive navigation and reloads. "Reset demo" in the footer puts the sample data back.

## Four entrances

- **Guest** — pick a hotel, ask the concierge, open the room QR pass. Answers are built from the sample hotel record: room types and rates, restaurant hours, facilities, policies. If the record does not hold the answer, the concierge says so instead of inventing one.
- **Staff** — the task list the guest chat creates. Take a request, close it, and the guest side shows it move.
- **Admin** — rooms and rates (a rate edited here is what the guest is quoted), staff accounts, QR passes per room, guest reviews.
- **Owner** — messages, automation rate, tasks, rating, subscription and revenue across the five sample hotels.

## Sample data

The hotels, rooms, rates, guests and requests are sample data written for this demo. Nothing here is connected to a live hotel, database or payment account, and no real guest data is used.

Built by Marihan Emad — https://marihanemad56.github.io
