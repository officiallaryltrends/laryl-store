LARYL JEWELLERY STORE — QUICK SETUP

Your website is a static custom storefront. It does not ask customers for Aadhaar/PAN.
It uses a cart and sends prepaid order requests to your WhatsApp. It does NOT collect
or verify payments automatically yet.

BEFORE PUBLISHING:
1. Open index.html in a text editor (Notepad or VS Code).
2. Find: const WHATSAPP_NUMBER = "91XXXXXXXXXX";
   Replace with your WhatsApp number including 91, e.g. 919876543210.
3. Edit the PRODUCTS array: names, descriptions and prices. The current products/prices
   are sample placeholders; replace them with your real items.
4. Replace the Instagram handle in the footer.
5. Add your real product photos if desired (the current product cards use emoji placeholders).
6. Add your actual UPI ID/payment instructions only after deciding how you want customers
   to pay. Do not put bank login details, OTPs, Aadhaar or PAN in the website.
7. Test an order yourself before sharing the website.

HOW THE FIRST VERSION WORKS:
- Customers add products to cart.
- They enter their delivery details and choose a Tamil Nadu district.
- WhatsApp opens with the order summary.
- You confirm availability and shipping cost, then share your UPI ID/QR privately.
- You verify payment in your bank app before dispatch.
- No COD is offered.

IMPORTANT:
- This version does not technically enforce Tamil Nadu PIN codes; it asks for a Tamil Nadu
  district and you must manually reject/confirm addresses outside Tamil Nadu.
- It does not automatically collect orders into a database. WhatsApp is the order channel.
- It does not automatically verify UPI payments.
- Do not describe an order as confirmed until payment is actually verified.
- Check GST applicability and any legal obligations for your products before selling.

FREE HOSTING:
GitHub Pages can host this static site at a free github.io address.
1. Create/sign in to GitHub.
2. Create a new PUBLIC repository named mila-store (or any available name).
3. Upload index.html to the repository root.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Choose branch main and folder /(root), then Save.
7. Wait for GitHub Pages to publish. Your address will look like:
   https://YOUR-USERNAME.github.io/mila-store/
GitHub may require account verification/security checks, but it does not require you to
give Aadhaar/PAN to a website builder. Keep the repository public only if you are happy
for the website source to be visible; never upload private documents or credentials.
