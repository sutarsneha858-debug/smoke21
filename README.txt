The Smoke House 21 website

Files:
- index.html: page structure, Tailwind configuration, and updated Selection drawer with UPI payment verification
- style.css: original custom CSS
- script.js: application JavaScript including UPI checkout & Owner payment verification
- payment.jpeg: PhonePe / BHIM UPI QR scanner image (Terminal 1-Q210603150)

How payment verification works:
- In the "Your Selection" drawer, customers fill in their name, mobile number, delivery address, review selected items & total, scan payment.jpeg to pay, enter their UPI Transaction ID / UTR, and click "Submit Payment for Verification".
- Order confirmation unlocks ONLY after the payment is verified by the owner in the Owner Admin Dashboard -> "Orders & Payments" tab.
- In Local Mode, verification syncs instantly across tabs in the same browser. Connect Firebase in Owner Dashboard -> "Links & Firebase" to sync orders live across customer and owner devices.

Run: Open this folder in VS Code and open index.html with Live Server, or open index.html directly in a browser. Internet is required for the Tailwind, Lucide, and Google Fonts CDN resources.
