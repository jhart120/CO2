# CO₂ Alert: Student Lounge Sparkling Water

This page lets anyone report that the sparkling water dispenser in the Westminster Theological Seminary student lounge is out of CO₂. A person scans the QR code on the dispenser, and staff get an alert. No sign-in is needed.

## How it works

1. A person scans the QR code (or taps the NFC sticker) on the dispenser.
2. Their phone opens `index.html` from this repository, through GitHub Pages.
3. The page sends a POST request to a Google Apps Script web app. A plain visit to the web app link sends nothing.
4. The script sends an email from the owner's WTS Google account to the address in its `ALERT_EMAIL` setting. That address can be a Slack channel's email address.
5. The page shows "Thank you!"

The script sends no more than one alert per hour. If someone scans during that hour, the page tells them that staff already know.

To prevent false alerts, the page sends by itself only after a fresh scan that a person is looking at. If a browser tab reloads or reopens the page, or a search engine visits it, the page shows a "Send report" button instead. Each email lists the browser and how the page was loaded, so you can trace any false alert.

## Files

| File | What it is |
|---|---|
| `index.html` | The page people see. It holds the Apps Script link in `ENDPOINT`. |
| `README.md` | This file. |

The Apps Script code (`Code.gs`) is in the Apps Script project "CO2 Alert - Student Pantry," owned by jhart@wts.edu. It is not in this repository.

## Testing

Add `?test=1` to the page link. This sends a message marked "[TEST]", and it does not start the one-hour wait for real alerts.

## Making changes

- **Change who gets the alert:** in Apps Script, open Project Settings > Script Properties and edit `ALERT_EMAIL`. Separate more than one address with commas.
- **Change the wait time or the message:** edit the SETTINGS block at the top of `Code.gs`.
- **After you change `Code.gs`:** go to Deploy > Manage deployments > Edit (pencil icon) > Version: New version > Deploy. Do not make a new deployment. A new deployment gets a new link, and then `ENDPOINT` in `index.html` must be changed too.
- **Do not rename this repository.** Its name is part of the page link, and the printed QR code would stop working.
