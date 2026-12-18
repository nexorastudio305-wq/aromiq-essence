# Aromiq Essence — GitHub Pages + Firebase starter

This is a browser-only static-site starter. It uses no build step, no Terminal, and no GitHub Actions. GitHub Pages serves the files directly. Firebase Authentication + Firestore provide sign-in and shared real-time data. The PWA manifest/service worker enable Add to Home Screen.

## Important scope
This is a starter, not a production-ready accounting system. It currently includes email/password sign-in, shared live product list, product creation, stock quantity adjustment, and a simple internal quick-sale record that deducts stock in a Firestore transaction. It does **not** yet include GST invoices/PDFs, customer management, supplier/purchase receiving, staff permission editor, cancellation/stock restoration, backup tooling, or complete audit history. Do not use it as the only business record system until those are built and tested.

No products, prices, customers, staff accounts, invoices, GSTIN or business details are preloaded.

## 1. Create Firebase project
1. In Firebase Console, open your existing `aromiq-essence` project.
2. Authentication → Get started → Sign-in method → enable Email/Password.
3. Firestore Database → Create database. Choose production mode.
4. Project settings → Your apps → Web app. Copy the Firebase config values.
5. Open `firebase-config.js` in GitHub and replace the six `PASTE_...` placeholders. These are web client config values, not private admin credentials.

## 2. Upload these files to a NEW GitHub repository
Upload all files and folders preserving their paths. `index.html` must be at the repository root.

## 3. Publish with GitHub Pages (no Actions)
1. Repository → Settings → Pages.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select branch `main`, folder `/ (root)`, then Save.
4. Wait for the published URL shown on the Pages settings screen.

If Pages offers only a GitHub Actions workflow, stop and ask for help; do not choose a workflow or add Actions.

## 4. Add Firestore rules
Firebase Console → Firestore Database → Rules. Replace the editor with the contents of `firestore.rules`, then Publish.

## 5. Create the owner login and profile
1. Firebase Console → Authentication → Users → Add user. Create the owner's email/password.
2. Copy the user's UID.
3. Firestore → Data → Start collection `users`; document ID must be exactly that UID.
4. Add fields: `email` (string, owner email), `role` (string, `owner`).
5. Sign in at the GitHub Pages URL.

## 6. Add staff
Create each staff login in Authentication → Users → Add user. For each, create a `users` document whose ID is that user's UID, with `email` and `role` = `staff`. Keep this owner-only process private. Do not share the owner's password.

## PWA install
- Android: open the published URL in Chrome → menu → Install app / Add to Home screen.
- iPhone: open the URL in Safari → Share → Add to Home Screen.
- HTTPS is required; GitHub Pages provides HTTPS.

## Security and limitations
The rules are a basic starting point and must be reviewed before real business use. In this starter, any authenticated team member can create/edit product fields and create sales. The owner controls team profile documents and product deletion. For real production use, enforce granular role permissions, validate every field and stock transition in rules or trusted backend code, and test simultaneous sales and cancellation paths. Never put service-account JSON, private keys or passwords in this repository. Client Firebase config is not a service-account secret; Firestore Security Rules are essential.
