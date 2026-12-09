THE CREATIVE WORLD OF HARSHIV — AMAZON-INSPIRED REDESIGN

Included:
- index.html
- styles.css
- app.js

Changes:
- Modern navy/white/Amazon-orange inspired design.
- Search bar at the top filters products by name and description.
- Full-screen sign-in/create-account gate appears when the app opens.
- Shop navigation is blocked until Firebase authentication succeeds.
- My Orders no longer contains the customer sign-in/register form.
- Existing Firebase product, cart, UPI, order, admin and policy logic is retained.

How to install:
1. Make a backup of your current GitHub Pages files.
2. Replace index.html, styles.css and app.js with these three files.
3. Commit/push the changes to GitHub Pages.
4. Open the site and sign in with an existing Firebase customer account, or create one.
5. The admin must sign in using the Firebase account whose UID is configured as ADMIN_UID in app.js.

Important:
This front-end sign-in gate controls access to the app interface. For real data security, Firebase Firestore and Storage rules must also enforce authentication and customer/admin permissions. Do not make private collections publicly readable.
