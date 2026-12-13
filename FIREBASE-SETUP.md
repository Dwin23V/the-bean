# The Bean Firebase Orders + Staff Dashboard

## Included files
- `index.html` — customer ordering page. Clicking GENERATE ORDER saves an order to Firestore. It does not send a Messenger message automatically.
- `admin.html` — staff login and live order dashboard. Staff can set RECEIVED, PREPARING, READY TO PICK UP, RIDER IS OTW, or DONE.
- `firestore.rules` — public create-only order access; staff-only order reads and status updates.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create/select The Bean project.
2. Add a Web App in Project settings and copy its Firebase configuration.
3. Enable **Cloud Firestore** and create the database (choose a region appropriate for your business).
4. Enable **Authentication → Sign-in method → Email/Password**.

## 2. Configure both HTML files
In `index.html` and `admin.html`, replace all six placeholder values in `firebaseConfig` with the same Web App config from Firebase: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`. These are client configuration values, not service-account secrets. Never put a service account private key in either HTML file.

## 3. Publish Firestore rules
In Firebase Console → Firestore Database → Rules, paste the contents of `firestore.rules` and Publish. Do not use open rules such as `allow read, write: if true`.

## 4. Create staff account and authorize it
1. Firebase Console → Authentication → Users → Add user. Create a staff email/password account.
2. Copy that user's UID.
3. Firestore → Data → Start collection `admins`; create a document whose document ID is exactly that UID. A field such as `role` (string) = `staff` is optional.
4. Only UIDs with a document in `admins` can access the dashboard. Do not make the `admins` collection publicly writable.

## 5. Deploy
- Replace the website repository's `index.html` with this `index.html` and retain the existing `images/` folder. Commit to the branch used by GitHub Pages.
- Upload `admin.html` to the same GitHub Pages repository. Once published, staff can open `https://YOUR-GITHUB-PAGES-HOST/admin.html`. The exact URL depends on the repository's Pages settings.
- `firestore.rules` is pasted into Firebase Console; it is not automatically deployed by GitHub Pages.

## 6. Test
1. Place a small test order on the public site.
2. Confirm a document appears in Firestore → `orders`.
3. Sign in at `admin.html` with the authorized staff account.
4. Change the order status and confirm it updates live.
5. Confirm a signed-out visitor cannot read the orders collection.

## Important security and operations notes
- The customer website can create orders but cannot read or modify existing orders.
- Only staff UIDs explicitly listed in `admins` can read orders or update statuses.
- Use Firebase App Check (reCAPTCHA Enterprise or an appropriate web provider) before public production launch to reduce automated abuse. For a high-volume public ordering system, consider moving order creation behind a Cloud Function with rate limiting and server-side price validation.
- The browser currently sends item prices from the website. Staff should verify prices and totals against the current menu before fulfilling an order. A server-side trusted menu is recommended before taking payments.
- This Firebase setup stores orders; it does not automatically send Messenger messages or customer status notifications. Customers still copy the receipt and send it in Messenger as requested. Messenger automation can be integrated separately.
- Do not publish Firebase service-account keys or private credentials.
