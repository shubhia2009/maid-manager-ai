# Maid Manager AI 🌿

A free, mobile-friendly household staff management application built as an offline-first Progressive Web App (PWA).

## Features

- Manage multiple household staff members.
- Set each person's role, monthly salary, salary calculation basis, paid-leave allowance and salary due day.
- Record daily attendance: present, paid leave, unpaid leave, absent and half-day.
- View attendance in a monthly calendar.
- Estimate monthly salary and deductions.
- Record salary advances and partial/full payments.
- View monthly attendance and salary summaries.
- Export monthly reports as CSV.
- Export and restore a full JSON backup.
- Use a simple on-device command assistant for attendance, advances and payments.
- Cache the app for offline use after it has been opened online.

## Files

- `index.html` — the application.
- `manifest.json` — PWA name, display settings and icons.
- `sw.js` — service worker for offline caching.
- `icon-192.png` and `icon-512.png` — application icons.

## Publish with GitHub Pages

1. Create a **public** GitHub repository (GitHub Free requires a public repository for GitHub Pages).
2. Upload the contents of the project folder to the repository's root. Do not upload only the ZIP file or put the files inside an extra nested folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages settings.

## Install on Android

1. Open the published HTTPS GitHub Pages URL in Chrome on Android.
2. Open Chrome's menu (⋮).
3. Choose **Install app** or **Add to Home screen**, if offered.
4. Follow the prompts. The app should then appear on the phone's home screen.

PWA installation and service-worker offline caching require a secure HTTPS origin (or localhost during development). Opening `index.html` directly as a local file does not enable those PWA features.

## Data storage and privacy

- Staff profiles, attendance, advances and payments are stored in the browser's local storage on the device where the app is used.
- The app does not include a cloud database or automatic cross-device synchronization.
- The chat helper uses simple local command matching; it does not send household records to a generative AI service.
- Anyone with access to the same browser profile/device may be able to access the stored records.
- Export a JSON backup regularly and keep it somewhere safe. Clearing browser data or resetting the browser may erase locally stored records.
- The GitHub repository contains the app's source files, not the records entered while using the app. Do not put private household data in the repository.

## Salary calculation note

Salary figures are estimates based on the settings entered for each staff member. The app applies the configured 30-day or actual-calendar-day basis, paid-leave allowance, unpaid/absent leave, advances and payments recorded for the selected month. Half-days count as 0.5 unpaid days. Confirm the agreed household salary rules before using deductions or settling wages.

## Cost

The app does not require a paid AI API, cloud database or subscription. GitHub Pages is available for public repositories on GitHub Free, subject to GitHub's current usage limits and terms.
