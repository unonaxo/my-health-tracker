# My Health — Medical Tracker

A free, responsive, installable web app (PWA) for iPhone and Android phones.

## Publish it once, use it on both platforms

The app is a single website. Publish the contents of this folder to a free HTTPS static host, such as GitHub Pages. The same web address works on iPhone and Android; no separate app builds are needed.

### iPhone (Safari)
1. Open the published HTTPS address in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Confirm **Add**. Launch it from the new Home Screen icon.

### Android / Google Pixel / Samsung (Chrome)
1. Open the published HTTPS address in Chrome.
2. Tap the browser menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Confirm installation. Launch it from the Home Screen or app drawer.

## Included
- Journal entries for symptoms, medications, supplements, food, sleep, weight, social, activity, mood, weather, lab results and conditions
- Search and date filtering
- Trend chart and exploratory correlation
- CSV export and complete JSON backup/restore (including attached photos)
- Photo attachments stored in browser IndexedDB
- PDF lab text extraction and review/import of detected line items (selectable-text PDFs; scanned PDFs may need OCR/manual entry)
- Reminder times; web notifications and background behavior vary by platform
- Local browser storage; no account or server required

## Important limitations
- Data is stored in the browser on each device. It does **not** automatically sync between your iPhone and Android phone.
- Clearing browser/site data can erase records. Download JSON backups regularly.
- iOS web apps cannot directly read Apple Health/HealthKit data. Android browsers cannot directly read Health Connect data. Wearable data import requires a supported companion/export integration.
- Kaiser data sync is not included; it requires an authorized API/FHIR integration and secure account authorization.
- Reminders are best-effort and cannot be treated as guaranteed medication alarms.
- Correlations are descriptive and do not prove cause and effect. This app is not a medical device.

## Privacy
The current version stores entries and photos locally in the browser. Publishing the static website does not upload journal contents to the hosting provider. However, the host will serve the app files, and any future cloud sync feature would require a separate secure backend and explicit design/consent.
