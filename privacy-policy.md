# Privacy Policy for Data Saver

**Last updated:** November 28, 2026  
**App Name:** Data Saver (by Triple Lime Saver)  
**Package Name:** `com.triplelimesaver.datasaver`  
**Contact:** [support@triplelimesaver.co.uk](mailto:support@triplelimesaver.co.uk)

Triple Lime Saver ("we", "our", or "us") built **Data Saver** as an ad-supported mobile utility app with an optional one-time Premium upgrade. This Privacy Policy explains what information the app accesses on your device, what stays strictly local, and how third-party services (Google AdMob and Google Play Billing) operate when you use the app.

---

## 1. Summary

- **Your mobile data usage never leaves your phone.** We do not operate user accounts, cloud servers, or first-party analytics backends.
- **No usage tracking by us.** Your billing cycle usage, monthly plan price, top data-using apps, and 12-month history are processed and stored exclusively on your device.
- **Third-party SDKs:** The free version uses **Google AdMob** to display a bottom banner ad on the Home and Plan Check screens, and **Google Play Billing** to process the optional one-time Premium upgrade.

---

## 2. Information Processed Locally on Your Device

All usage analysis happens locally on your Android device:

1. **Network & App Data Usage (`PACKAGE_USAGE_STATS`)**
   - With your explicit permission ("Usage Access"), Data Saver queries Android's `NetworkStatsManager` to measure **mobile data** and **Wi-Fi data** totals for your billing cycle and identify the top 5 apps consuming mobile data.
   - This information is read directly from the Android operating system, displayed in the app, and cached locally in an on-device Room database for your monthly history chart.
   - **We never transmit, upload, sell, or share your data usage figures or app list with anyone—including advertisers.**

2. **Installed App Labels**
   - Data Saver queries installed launcher app labels locally via Android's `PackageManager` solely to display human-readable app names (instead of numeric UIDs) in your Top 5 Apps list.

3. **Plan Settings & Preferences**
   - Your entered monthly data allowance (GB or Unlimited), monthly plan price, billing cycle reset day, SIM slot choice (on multi-SIM devices), notification preferences, and theme mode are stored locally on your device using Android Jetpack DataStore.
   - Your device's default locale (`Locale.getDefault()`) is used locally on-device to format currency symbols automatically. Data Saver does **not** request GPS or location permissions.

4. **Optional CSV Export (Premium)**
   - If you use the Premium **Export CSV** feature, Data Saver generates a CSV file in your device's temporary cache and lets you choose where to save or share it via Android's standard share sheet.

---

## 3. Permissions We Request

Data Saver requests only the permissions required for its features:

- **Usage Access (`android.permission.PACKAGE_USAGE_STATS`)** *(Special App Access)*: Required to read mobile and Wi-Fi byte counters per billing cycle and per app. You can grant or revoke this permission at any time in **Android Settings → Apps → Special app access → Usage access**.
- **Network Access (`android.permission.INTERNET`, `android.permission.ACCESS_NETWORK_STATE`)**: Used by Google AdMob (in the free tier) to load banner ads and by Google Play Billing to verify or restore your one-time Premium purchase.
- **Notifications (`android.permission.POST_NOTIFICATIONS`)** *(Optional, Android 13+)*: Used only if you enable Premium allowance alerts (70%, 90%, and 100% thresholds).

Data Saver does **not** request access to your location, contacts, camera, microphone, call logs, SMS, or broad media/storage directories.

---

## 4. Third-Party Services

### A. Google AdMob (Free Tier Only)
The free version of Data Saver displays a single banner ad at the bottom of the **Home** and **Plan Check** screens using the Google Mobile Ads SDK (AdMob).

When banner ads are loaded in the free tier, Google AdMob may automatically collect and process certain device signals for ad delivery, frequency capping, fraud prevention, and measurement, including:
- **Advertising ID / Device Identifiers** (such as Google Advertising ID, which you can reset or limit in Android Settings → Privacy → Ads)
- **IP address** (used to estimate general region/country and prevent invalid ad traffic)
- **App interaction and diagnostics** (e.g., ad impressions, taps, and SDK performance logs)

Your mobile data usage, top apps, and phone plan price are **never** shared with Google AdMob.  
Purchasing the one-time **Premium** upgrade removes banner ads from the app.

For more information on how Google uses data from apps using AdMob, please review:
- Google Privacy Policy: [https://policies.google.com/privacy](https://policies.google.com/privacy)
- How Google uses information from sites or apps that use our services: [https://policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites)

### B. Google Play Billing
Optional one-time **Premium** purchases (`premium_unlock`) and purchase restorations are processed directly through **Google Play**. Triple Lime Saver does not collect or store your payment card details, billing address, or Google account credentials. Google's handling of payment transactions is governed by the Google Privacy Policy and Google Play Terms of Service.

---

## 5. Data Retention & Your Choices

- **Local Data Deletion:** Because Triple Lime Saver does not store your usage data on external servers, you have full control over your data. Clearing the app's storage in Android Settings or uninstalling **Data Saver** permanently deletes all stored plan settings and usage history from your device.
- **Revoking Permissions:** You can revoke **Usage Access** or **Notifications** permissions at any time through your phone's system Settings.
- **Ad Preferences:** You can reset or delete your Android Advertising ID or opt out of personalized ads in **Android Settings → Google → Ads** (exact path may vary by device), or upgrade to the one-time Premium unlock inside the app to remove ads.

---

## 6. Children's Privacy

Data Saver is a mobile plan utility intended for a general audience and is not directed at children under 13 (or the minimum age required in your jurisdiction). We do not knowingly collect personal information from children.

---

## 7. Google Play Data Safety Summary

For transparency regarding the Google Play Store **Data Safety** section:
- **Triple Lime Saver (Developer):** Collects and shares **no** user usage data, app lists, or personal information off-device. All usage tracking is performed strictly on-device.
- **Third-Party SDKs (AdMob in Free Tier & Google Play Billing):** May collect **Device or other IDs** (Advertising ID), **Approximate location** (via IP address for ad serving), **App interactions**, and **Diagnostics** (crash/performance logs) encrypted in transit, for **Advertising or marketing**, **Fraud prevention**, and **Analytics/diagnostics** as disclosed under Google's SDK policies.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time if app features or third-party SDK requirements change. Any updates will be reflected by updating the "Last updated" date at the top of this policy.

---

## 9. Contact Us

If you have any questions or privacy requests regarding Data Saver, please contact us at:  
**Email:** [support@triplelimesaver.co.uk](mailto:support@triplelimesaver.co.uk)
