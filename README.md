# Our Picture Stage

A kid friendly, single page picture stage for a classroom. Students choose one of five colorful tabs, tap a picture to add it to the shared stage, and can move, resize, or remove only pictures placed from their own browser. Firestore syncs the stage live. The static app is suitable for GitHub Pages.

## One-hour guest-link experiment

This copied project uses the existing Firebase project but stores its stage at `stages/guest-experiment/items`; it does not read or write the original `stages/main/items` collection. The teacher opens the host page and signs in with the teacher account. **New 1-hour guest link** creates a random link record in Firestore, displays a QR code, and copies the guest URL. Guests sign in anonymously; Firestore rules check the link's expiration on every stage read or write, and the page clears the guest view when the hour is up. This flow uses Firebase Authentication and Firestore and does not require Cloud Functions.

Before a live test:

1. Keep the Firebase project ID and teacher identity in `firebase-config.js` aligned with the existing `picture-stage` project. Anonymous and Email/Password sign-in must be enabled.
2. Review the live Firestore rules against `firestore.rules`. Rules are project-wide: deploying this file replaces the entire live ruleset. Preserve any live permissions that are not represented in this copy before deploying.
3. After reconciling the rules, deploy only Firestore rules with `firebase deploy --only firestore:rules`.
4. Publish this copied folder to a separate GitHub Pages repository/site. Do not replace the original GitHub Pages source. Open the new host page and use **New 1-hour guest link** to start the test.

This local copy has not been deployed. The original stage files and stage data have not been changed.

## Publish with GitHub Pages

1. Create a Firebase project and register a Web app.
2. In Firebase Authentication, enable **Anonymous** and **Email/Password** sign in.
3. Create a teacher account, verify its email address, and create a Cloud Firestore database.
4. Copy the Firebase web app's `apiKey`, `authDomain`, `projectId`, and `appId` into `firebase-config.js`. Put the verified teacher account email in `teacherEmail`.
5. In `firestore.rules`, replace `teacher@example.com` with the verified teacher email, then publish those rules from the Firebase console.
6. Publish this folder with GitHub Pages. Open its page URL on the big screen; the QR code in the corner encodes that URL for student tablets.

The Firebase web configuration is public by design. The Firestore rules restrict students to their own pictures and allow the verified teacher account to delete stage items. Do not put a teacher password in this project. The teacher enters it when using **Clear Stage**; the app does not save it.

## Pictures and categories

The catalog is in `catalog.js`; picture files are local PNG assets in numbered `images/<category>/` folders. Places has 20 pictures, Family has 13, Personality has 8, Food/Drinks/Taste has 20 food and drink pictures plus 5 taste cards, and Comments/Impression has 8 reaction badges. To add or replace a card, put its PNG in the matching `images/<category>/` folder and update its display name, group, and relative path in `catalog.js`. Cards with missing images are disabled automatically.

## Student controls

- Tap a picture to place it on the shared stage.
- Drag a picture you added to move it; use the corner handle to resize it.
- Use the × button on your own picture to remove it.
- Other students' pictures are view only.
- **Clear Stage** asks for the verified teacher account password and clears the shared stage for everyone.

Student ownership uses Firebase's anonymous sign in ID, which Firebase persists in the browser. The app also saves that ID in local storage so the device's ownership is stable across page reloads.
