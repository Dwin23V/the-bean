# The Bean — Firebase Order System

## Included files
- `index.html` — customer website with Firebase order submission
- `admin.html` — staff sign-in, live order list, and status updates
- `firestore.rules` — public order submission with staff-only order access

## Firebase setup
1. Open Firebase project `the-bean-sm`.
2. Authentication → Sign-in method → enable **Email/Password**.
3. Authentication → Users → add an account for each staff member.
4. Copy each staff member's **User UID**.
5. Firestore Database → Data → create collection `admins`.
6. Create a document with document ID exactly equal to the staff member's UID. Add field `role` (string) = `staff`.
7. Firestore Database → Rules → replace the rules with `firestore.rules`, then click **Publish**.
8. Upload `index.html`, `admin.html`, and your existing `images/` folder to the GitHub repository. Keep image filenames unchanged.
9. Wait for GitHub Pages deployment.
10. Open `https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/admin.html` and sign in with the staff account.

## How it works
- Generate Order writes a document to Firestore collection `orders`.
- Orders start as `RECEIVED`.
- Staff can update to `PREPARING`, `READY TO PICK UP`, `RIDER IS OTW`, or `DONE`.
- Only authenticated staff with a matching `admins/{uid}` document can read or update orders.
- Customers must still copy the receipt, open The Bean Messenger, paste it, and press Send. Saving to Firebase does not send a Messenger message automatically.

## Security
The public website can create validated order documents, but cannot read orders or change statuses. Staff access is protected by Firebase Authentication and the `admins` allowlist. The Firebase web API key is a public client identifier, not a server secret; do not put service-account private keys in HTML.
