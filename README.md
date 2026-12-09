THE CREATIVE WORLD OF HARSHIV — AMAZON-INSPIRED UPDATE

FILES
- index.html
- styles.css
- app.js

INSTALLATION
1. Download and extract this ZIP.
2. Replace the matching files in your GitHub repository with these three files.
3. Commit and push the changes to GitHub Pages.
4. Open the app and test customer sign-in, product search, cart, checkout, My Orders, Policies and admin access.

HIDDEN ADMIN ENTRY
- Sign in to the app first.
- Enter 1213 in the product search bar and press Enter or the search button.
- The Admin Login button appears.
- Sign in with the existing admin email and password.
- Firebase Authentication and the configured admin UID must authorize the account. The PIN only reveals the login button; it is not admin authentication.

PAYMENT LIMITATION — PLEASE READ
Checkout continues to create a UPI payment request with the exact order amount pre-filled. This UPI deep link cannot tell the website whether money was actually paid, cannot automatically compare the received amount with the order amount, and cannot prevent a different amount from being transferred. It also cannot trigger an SMS OTP based on the amount received.

Automatic exact-amount verification requires a payment provider or bank/UPI integration that sends a trusted server-side payment confirmation (webhook/API). SMS OTP delivery also requires a configured phone-verification/SMS service and a secure backend. The current app uses direct UPI and manual shop verification, so this ZIP does not pretend to provide automatic payment verification or payment-triggered OTP. Do not ask customers to share their UPI PIN or banking OTP.

SECURITY
The front-end PIN is a hidden-entry convenience only. Keep Firebase Authentication, Firestore rules and Storage rules configured to authorize only the intended admin UID. Never rely on the PIN or hidden button as backend security.

TESTING NOTE
JavaScript syntax was checked. This package has not been end-to-end tested against your live Firebase project or on every browser/device. Test with a small controlled order before using it for real orders.
