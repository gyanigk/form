# FORM — iPhone-friendly fitness planner

This is a static progressive web app (PWA), not a native App Store app. No account, backend or analytics is required.

## Install on iPhone
1. Unzip the package. Publish the **contents** of this folder on a static HTTPS host (e.g. GitHub Pages or Netlify). Keep all files together, with index.html at the published site's root.
2. Open the resulting HTTPS address in Safari on your iPhone. Open the page once online to cache its files.
3. Tap Share (or Page Menu > Share), Add to Home Screen, enable Open as Web App if offered, and tap Add.
4. Open FORM from your Home Screen. The main planner works offline once cached. External Nike links require internet.

You can preview index.html locally in a desktop browser. iPhone Files/ChatGPT previews may not run interactive JavaScript or persist data; use the hosted app for reliable operation.

## Data and reminders
All data is stored locally in the browser's storage. It does not sync to Nike or other devices and clearing website data may remove it. Export JSON backups from Progress, and restore them there. Export a Markdown log for easy editing. The Meals screen exports an .ics file containing 14 days of meal and workout events with 5-minute alarms. Import it into a compatible calendar app and verify reminders are enabled. The app itself does not send background alerts. Re-importing a calendar may duplicate events in some calendar apps.

Initial editable examples: 75 kg, 2200 maintenance kcal, +300 kcal, 120 g protein. They are not verified calorie requirements; maintenance and a smaller surplus may be more appropriate initially. The start date defaults to the date of first launch. Workouts are beginner adaptations, not a separately clinically tested program; use NTC OR the manual strength session. Seek individual advice for medical or dietary restrictions.