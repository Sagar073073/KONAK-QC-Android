# KONAK QC Android App (v2.0)

Native-style Android app for **M/S Ankura Homes — KONAK Phase 1 (64 Villas)** Site QC, Material Inward QC, Signed Checklists, and Live Concrete Pour Cards.

## What's New in v2.0
- **Official KONAK App Icon**: Full launcher icon pack (`mdpi` through `xxxhdpi`) plus Android 8+ adaptive icon (`ic_launcher` & `ic_launcher_round`) and branded obsidian-and-gold splash screen.
- **Consumer-App Mobile Interface**: Flipkart/Instagram-style top search bar, horizontal quick-access story strip, 5-tab bottom navigation (`Home`, `Villas`, `+ Add`, `Pours`, `More`), and slide-up bottom sheets.
- **Live Google Sheets Sync**:
  - Automatically pulls live data from **ANKURA - KONAK CONCRETE POUR CARD SUMMARY** (`DEC-2026` and all 2026 monthly tabs) via a CORS-free native Android HTTP bridge.
  - Pre-seeded with all **41 December 2026 pour cards (148.50 Cum)**, **2026 YTD concrete abstract (7,511.48 Cum)**, and **39 Signed Checklists** for instant offline use on-site.
  - Supports **2-way live write sync** back to **KONAK Phase 1 (64 Villas) — Site QC Master Sheet** via the included `google-apps-script/Code.gs`.

## Build Your APK on GitHub Actions
1. Extract `KONAK-QC-Android-Updated.zip`.
2. Replace the files in your `Sagar073073/KONAK-QC-Android` repository (make sure to delete the old `app/src/main/res/app_icon.png` file and include `.github/workflows/build-apk.yml`).
3. Open **Actions → Build KONAK QC APK** on GitHub and wait for the green check (or click **Run workflow**).
4. Download the **KONAK-QC-APK** artifact, extract it, and install `app-debug.apk` on your Android phone.

## Optional: Enable 2-Way Write Sync to Google Sheets
1. Open your **KONAK Phase 1 (64 Villas) — Site QC Master Sheet**.
2. Go to **Extensions → Apps Script**, paste the contents of `google-apps-script/Code.gs`, and save.
3. Click **Deploy → New deployment → Web app** (`Execute as: Me`, `Who has access: Anyone`) and copy the `/exec` URL.
4. In the KONAK QC app, open **More → Google Sheets**, paste the URL, and tap **Save Sync URL**.
