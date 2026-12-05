# TIFR Hyderabad Canteen app: setup guide

This guide takes about 30 minutes. You need a Google account. Everything used here is free.

## What's in the package

| File | What it is |
|---|---|
| `index.html` | The customer app: menu, cart, checkout, token, feedback and AI help chat |
| `staff.html` | The staff and owner dashboard, behind a login |
| `Code.gs` | The back end (Google Apps Script). It reads and writes the Google Sheet. |
| `SETUP_GUIDE.md` | This guide |

If you open `index.html` or `staff.html` straight from your computer, they run in **demo mode** with sample data. Demo mode lets you look around before you set anything up. For the dashboard demo, log in as `owner` or `staff` with any password.

---

## Assumptions made

1. **Menu PDF:** The menu PDF was not attached. The Menu sheet is pre-filled with a **sample menu** of 55 rows (typical Hyderabad canteen items and prices), and the whole block is marked PLACEHOLDER in `Code.gs`. Replace these rows with the items and prices from your PDF, either straight in the sheet or from the dashboard's Menu manager. The nutrition values are rough estimates. Please check them.
2. **Meal timings:** Only Dinner was specified (Post-Dinner Menu, 9:00 PM to 1:30 AM). The other timings are guesses: Breakfast 7:30 to 10:30 AM, Lunch 12:30 to 2:30 PM, Snacks 4:30 to 6:30 PM, Beverages all day. The owner can change them in **News & Settings**. They are shown as information only. Ordering is not blocked outside these hours.
3. **Business day:** The business day starts at **4:00 AM**. A post-dinner order at 12:45 AM keeps the same day's token sequence and counts in that evening's totals. Tokens restart at TIFR-0001 at 4:00 AM.
4. **"Staff can change the banner" (Part A) vs. the owner-only News manager (Part B):** Staff can switch the canteen **Open/Closed** and edit the banner text. Posting news, scheduling shutdowns and changing settings are owner-only.
5. **Who confirms UPI:** Only the **owner** confirms UPI payments, as Part B says. Staff see "Owner will verify UPI". If a UPI payment can't be found, the owner marks it **UPI not found**. The order then changes to *Pay at counter* so staff can collect cash.
6. **Meal bucket for totals:** If every item in an order comes from one meal (Breakfast, Lunch, Snacks or Dinner), the order counts under that meal. Mixed orders, and orders with only beverages or a thali, count under the meal that matches the time the order was placed.
7. **Extra sheet columns:** A few columns were added to the end of the sheets you specified. Nothing you specified was removed or renamed.
   - Menu: `includes`. For thalis only: the item IDs that make up the thali, used for "Or pick items one by one".
   - Orders: `note` (the customer's kitchen note), `created_at` (order time) and `updated_by` (audit trail).
   - Settings: `upi_payee_name`, the five timing fields, and `chat_enabled`.
8. **Two sizes:** An item with two sizes is stored as two rows with the **same name and category** and a different `size_label` and `price_rs`, for example Idli 2 pcs at Rs 20 and Idli 4 pcs at Rs 35. The app groups them into one card with a size selector.
9. **Feedback rating:** There are two faces: 😊 *Loved it* and 😠 *Not happy*. They are saved as `happy` or `angry`.
10. **AI:** The help chat uses Google's **Gemini API free tier** through the Apps Script proxy. The key is stored in Script Properties and never in the HTML. If no key is set, the chat still answers simple questions (prices, timings, status, ingredients) from the Menu sheet.
11. **Customer's own orders:** "My orders" lists the orders placed **on that phone** (saved in the browser), so customers don't need to log in.

---

## Step 1: Create the Google Sheet

1. Go to <https://sheets.google.com> and create a **blank spreadsheet**.
2. Name it **TIFR Canteen Database**.

## Step 2: Add the Apps Script code

1. In the sheet, open **Extensions → Apps Script**.
2. Delete everything in `Code.gs`. Paste in the full contents of the `Code.gs` file and save (Ctrl/Cmd + S).
3. Click **＋ (Add a file) → HTML** and name it `index` (Apps Script adds `.html`). Paste in the contents of `index.html` and save.
4. Add another HTML file named `staff`. Paste in `staff.html` and save.
5. Click **⚙️ Project Settings**, set **Time zone** to *(GMT+05:30) India Standard Time*, and save.

## Step 3: Set up the sheets

1. Go back to the spreadsheet tab and **reload** it. A **🍽️ Canteen** menu appears after a few seconds.
2. Click **🍽️ Canteen → 1. Set up sheets**.
3. Google asks for permission. Choose your account. If you see *"Google hasn't verified this app"*, click **Advanced → Go to project (unsafe)**. This is normal for your own script. Then click **Allow**.
4. Run **1. Set up sheets** again if it stopped for permission. You will get "✅ Sheets are ready".

This creates the sheets **Menu** (with sample items), **Orders**, **News**, **Feedback**, **Users** and **Settings**. It also adds dropdowns that keep the data clean, and creates two Google Drive folders: *TIFR Canteen – Menu Images* and *TIFR Canteen – Feedback Photos*.

## Step 4: Create the first owner account

1. Click **🍽️ Canteen → 2. Create owner account**.
2. Enter a username (for example `owner`), your full name, and a password of at least 8 characters.
3. The password is stored only as a salted, peppered hash in the **Users** sheet. Nobody can read it back.

Use the dashboard to add staff later. If you ever forget the owner password, use **🍽️ Canteen → Reset a user password**.

## Step 5 (optional): Turn on the AI help chat (free)

1. Open <https://aistudio.google.com/apikey> and click **Create API key**. This is free and needs no billing.
2. In the sheet, click **🍽️ Canteen → Set AI key (Gemini, free)** and paste the key.

> Things to know about the free tier: there are daily request limits, and on the free tier Google may use prompts to improve its products. The chat never sends names, phone numbers or orders. It sends only the question and the public menu. If Google renames its models, change the Script Property `GEMINI_MODEL` (default: `gemini-flash-latest`). Without a key, the chat uses simple built-in answers.

## Step 6: Deploy the web app

1. In the Apps Script editor, click **Deploy → New deployment**.
2. Click the ⚙️ next to *Select type* and choose **Web app**.
3. Fill in:
   - Description: `TIFR Canteen v1`
   - **Execute as: Me**
   - **Who has access: Anyone**
4. Click **Deploy** and allow the permissions.
5. **Copy the Web app URL.** It looks like `https://script.google.com/macros/s/AKfy…/exec`.

The **customer app** is now at that URL, and the **staff dashboard** is at the same URL plus `?page=staff`.

> **TIFR Google Workspace accounts:** If you deploy from a `@tifrh.res.in`-style Workspace account, your admin may only allow "Anyone within TIFR". Visitors would then have to sign in with a TIFR Google account. To give access to everyone, deploy from a regular Gmail account, or ask the admin to allow public web apps.
>
> **Personal Gmail accounts:** Google shows a small grey line at the top of the page: *"This application was created by a Google Apps Script user"*. This is normal. To avoid it, use Option B in Step 8.

## Step 7: Paste the URL into the front end

1. In the Apps Script editor, open the **index** file and find this line near the top of the script:
   ```js
   var API_URL = 'PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE';
   ```
   Replace the placeholder with your Web app URL.
2. Do the same in the **staff** file.
3. Save, then **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**.

> ⚠️ Always use **"New version"** after changing any code. The live URL keeps serving the old version until you do. The URL itself doesn't change.

## Step 8: Put the app on Google Sites

**Option A (easiest): embed the web app by URL**
1. Open your Google Site and click **Insert → Embed → By URL**.
2. Paste the Web app URL, choose **Whole page**, and click **Insert**.
3. Drag the embed to be tall (at least about 1,200 px).
4. Also add a **Button** (Insert → Button) labelled *"Open the canteen app full screen"* that links to the same URL. On phones, the full-screen version works best.

**Option B: paste the HTML directly**
1. Check that `index.html` has your `API_URL` set (Step 7).
2. In Google Sites, click **Insert → Embed → Embed code** and paste the whole `index.html`.
3. The page talks to the Apps Script back end over HTTPS. No Google banner is shown.

**Staff dashboard:** Don't put the staff link on the public site. Bookmark `…/exec?page=staff` on the counter phone or tablet, or put it on a separate, restricted Google Sites page. The customer app's footer also has a small *Staff login* link. You can hide it by setting `HIDE_STAFF_LINK = true` in `index.html`.

## Step 9: Replace the placeholders

Every placeholder is marked `<<< PLACEHOLDER` or `PLACEHOLDER` in the code.

| Placeholder | Where to change it |
|---|---|
| **Logo** | In `index.html`, set `var LOGO_URL = 'https://…/logo.png';`. In `staff.html`, replace the TIFR badge in the login card (see the comment there). |
| **Food images** | Dashboard → **Menu → ✏️ → Photo** uploads to Drive and fills `image_url`. You can also paste any public `https://` image link into the Menu sheet's `image_url` column. Items without an image show a friendly coloured tile with "Photo coming soon". |
| **UPI ID** | Dashboard → **News & Settings → Canteen UPI ID** (or the Settings sheet `upi_id`). Also set **UPI payee name**. Until this is done, customers see a yellow "PLACEHOLDER UPI ID" warning. |
| **Menu** | Replace the sample rows in the **Menu** sheet with your PDF items, or edit them in Menu manager. |

> **Image sharing on Workspace:** Uploaded menu photos are set to "anyone with the link can view" so customers can see them. Some Workspace domains block this. The dashboard warns you if that happens. In that case, host images somewhere public and paste the links instead.

---

## Daily use

**Staff (counter phone):**
1. Open `…/exec?page=staff` and log in.
2. On **Orders**, tap the big button to move each order along: *Start preparing → Mark ready → Mark delivered*. The dropdown can set any status, including **Cancelled**.
3. When a cash customer pays, tap **💵 Cash received**, or go to **Cash**, type the token number, and record it. Your name and the time are saved.
4. **Totals** shows the paid amount for each meal, the grand total, and the **cash still to collect**.
5. **Open / Closed** switches the customer banner if you have to close early.

**Owner:** everything staff can do, plus:
- **Confirm UPI:** match the UTR and amount in your bank or UPI app statement, then tap **✓ UPI received**, or **✗ UPI not found**.
- **Menu:** availability switches, quick price edits, add, edit or delete items, and photos.
- **News & Settings:** announcements, offers, and **🔴 Schedule shutdown**. A *Closed* notice automatically closes ordering on its dates. You can also set the UPI ID, cash on/off, chat on/off and timings.
- **Staff accounts:** add accounts, disable or enable them, and reset passwords. Anyone can change their own password with 🔑.
- **Feedback:** ratings, comments and private photo links.
- **Export:** pick a date, then **Download CSV** or **Save as Google Sheet** (saved to the *TIFR Canteen – Daily Exports* folder).

---

## Sheet reference

| Sheet | Columns (extras at the end are marked ➕) |
|---|---|
| **Menu** | item_id, category (Breakfast/Lunch/Snack/Dinner/Beverage/Thali), name, description, veg_nonveg (Veg/Non-Veg), size_label, price_rs, grams, ingredients, preparation, kcal, protein_g, carbs_g, fat_g, fibre_g, image_url, available (Y/N), ➕includes |
| **Orders** | order_id, token, date, name, mobile, email, items_json, total_rs, meal_type, payment_method (UPI/CASH), upi_utr, payment_status (Paid/Pending verification/Pay at counter/Cash received), paid_at, confirmed_by, cash_received_by, booking_status (Booked/Preparing/Ready/Delivered/Cancelled), ➕note, ➕created_at, ➕updated_by |
| **News** | id, title, message, type (update/offer/closed/notice), start_date, end_date (YYYY-MM-DD), active (Y/N) |
| **Feedback** | id, date, rating (happy/angry), comment, item_id, photo_url |
| **Users** | username, name, role (owner/staff), password_hash, active (Y/N) |
| **Settings** (row 2 holds the values) | canteen_status (OPEN/CLOSED), banner_message, cash_enabled (Y/N), upi_id, ➕upi_payee_name, ➕breakfast_time, ➕lunch_time, ➕snacks_time, ➕dinner_time, ➕beverages_time, ➕chat_enabled |

Tips:
- You can edit the sheets directly. Customers see changes within about 1 minute (the menu is cached for 60 seconds). Use **🍽️ Canteen → Clear app cache** to show changes immediately.
- **Don't add or delete rows in the middle of Orders.** Rows are only ever added at the bottom.
- Once a year, copy old orders to an archive sheet to keep things fast. The app scans the most recent 3,000 order rows.

## Security and privacy

- Customer names, mobile numbers and emails are **only** returned to a logged-in staff or owner session. The public app can only look up an order by its random order ID, and it gets back no personal details.
- Passwords are hashed with a random salt, a secret pepper and 800 rounds. The pepper lives in Script Properties. **Don't delete Script Properties**, or every password stops working. If that happens, use *Reset a user password*.
- Logins expire after 6 hours. Five wrong passwords lock that username for 15 minutes.
- Prices and totals are **recalculated on the server**. Changing the page can't change the price.
- A UPI UTR can be used only once, and each mobile number is limited to 15 orders a day.
- Anything typed by customers is cleaned so it can't run as a spreadsheet formula.
- Every server helper function ends in `_`, so web pages can't call it directly.
- The Gemini key is in Script Properties and never in the HTML.

## Free tools used (no paid services)

- Google Sheets, Apps Script, Drive and Sites: free with any Google account. Apps Script has daily quotas that are well above what 300 diners a day need.
- Gemini API: optional, free tier.
- `qrcodejs` from cdnjs: a free QR code library. If it can't load on a slow network, the app shows the UPI ID and token as text instead.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Could not reach the canteen server" | Check that `API_URL` ends in `/exec`, that access is set to **Anyone**, and that you deployed a **New version**. |
| My changes don't show up | Deploy → Manage deployments → Edit → **New version**. For sheet edits, use Canteen → Clear app cache. |
| "Sheet … is missing" | Run **🍽️ Canteen → 1. Set up sheets** again. It is safe to re-run and won't erase data. |
| Menu photos don't show | The file isn't publicly shared (Workspace policy). Use a public image link. |
| AI gives only simple answers | No key has been set, the free quota has run out, or the model name changed. See Step 5. |
| Staff can't log in | Check that **Users → active** is `Y`, or have the owner reset the password. |

---

## Test checklist

Run these on a phone after deploying. Tick each one.

1. **Order flow:** Open the app. Check that the date, status banner, news strip and the tab for the current meal show. Switch tabs. Open an item: details, nutrition and the veg/non-veg icon appear. On a two-size item (Idli), the size selector changes the price. Add items, change quantities, add a note, and reload the page. The cart is still there (localStorage).
2. **Cash order:** Check out with a name and mobile number, choose **Cash**, and place the order. A token (TIFR-0001, …), its QR code and **"Pay at counter"** appear. A new row appears in **Orders** with `payment_status = Pay at counter`.
3. **UPI order with UTR:** Choose **UPI**. The exact amount, a QR code and the UPI ID appear. Enter a 12-digit UTR and place the order. The token shows **"Pending verification"**. Try the same UTR again: it is rejected.
4. **Owner confirms UPI:** Log in as owner and go to Orders → *UPI to verify* → **✓ UPI received**. The status becomes **Paid**, with `paid_at` and `confirmed_by` filled. Within about 20 seconds, the customer's token screen shows **Paid**.
5. **Staff records cash:** Log in as staff and go to **Cash**. Type the token number from test 2 and tap **Record cash**. The status becomes **Cash received**, and `cash_received_by` holds the staff member's name and the time. **Totals** goes up and *Cash still to collect* goes down.
6. **Staff changes booking status:** Tap *Start preparing → Mark ready → Mark delivered*. The customer's token screen steps update. Cancel an order: it shows *Cancelled* and drops out of the totals.
7. **Owner shutdown notice:** Go to News & Settings → **🔴 Schedule shutdown** and set today's date. The customer banner turns red ("Canteen closed"), the notice appears in the news strip, and checkout is disabled. Deactivate the notice: the canteen is open again. Also try **Open / Closed → Closed** as staff.
8. **Feedback photo upload:** Send feedback with 😠, a comment, an item and a photo. A thank-you message appears. A row appears in **Feedback** with a `photo_url`. The photo is in the *TIFR Canteen – Feedback Photos* Drive folder, and the owner's Feedback tab has a **View photo** link to it.
9. **AI chat:** Tap **🤖 Ask** and ask *"How much is a masala dosa?"*, *"Post-dinner timings?"* and *"Is the canteen open?"*. You get correct answers. *"Is the biryani safe for diabetes?"* gets the ingredients plus "please check with a doctor". *"Write me a poem about cricket"* gets a polite refusal to go off-topic.
10. **Staff account can't open Menu or Staff management:** Log in as staff. Only Orders, Cash, Totals and Open/Closed are shown. Also try the owner-only server actions while logged in as staff (for example, by changing the page's code in the browser). The server replies *"Only the owner can do this."*

Extra checks:
- **Privacy:** Open the customer app's network panel. No other customers' names or phone numbers ever appear.
- **Slow network:** In Chrome DevTools, choose Slow 3G and reload. The saved menu shows first, then refreshes.
- **Accessibility:** Navigate with the keyboard (Tab, arrow keys on the tabs, Esc closes dialogs). Labels are read out by a screen reader (TalkBack).
