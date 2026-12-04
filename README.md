# The Creative World of Harshiv — Updated Shop Files

Included:
- `index.html` — adds a Policies navigation tab and readable policy page.
- `app.js` — improves UPI payment fallback instructions while keeping manual payment verification.
- `styles.css` — styles the policy page and mobile layout.

## Before publishing
1. Replace the three existing files in your GitHub Pages repository with these versions.
2. Keep your existing Firebase configuration and current Firestore rules unchanged.
3. Test the shop, cart, customer login, admin login, order history and payment flow.
4. Test UPI from a phone that has a UPI app installed. A browser cannot guarantee that a UPI app will open or that a payment will succeed.
5. Review every policy and confirm that the 10-day request window, contact details, cancellation handling and refund process match how your shop actually operates.

## Payment safety
The app saves the order as `Pending Verification` before attempting to open a UPI app. It does not automatically mark a payment as Paid. Verify the transaction in the shop's bank/UPI records before marking it Paid. Never ask customers for their UPI PIN or OTP.

The current Firestore rules were not changed in this package.
