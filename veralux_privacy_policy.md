# Privacy Policy for Veralux

**Effective Date:** October 3, 2026
**Last Updated:** December 25, 2026

This Privacy Policy explains how the developer of Veralux ("we," "us," or "our") handles information when you download, install, or use our mobile application, **Veralux** (the "Application" or "App"), or buy from our website, theveraluxgroup.com (Section 1(N)).

Please read this Privacy Policy carefully. By installing or using Veralux, you agree to the terms of this policy. If you do not agree with these terms, please do not install or use the Application.

**The short version:** You do not need an account to use Veralux; one is optional. There are no ads in the App and no tracking, except that if you ask for our emails and confirm your address, we count which links in them you click. The App sends anonymous crash reports, and, only if you say yes, anonymous usage counts and notifications; each can be turned off in Settings. Your body measurements and style preferences stay on your device, **unless you create an account** (then they sync to it so they follow you to another phone) **or you allow Julia, our AI stylist**, who needs them to answer you. Your contact and delivery details are shared when you place an order, with the companies that need them to take payment and deliver it.

---

## 1. Information We Collect

Veralux builds your capsule wardrobe on your device. An account is optional. There is no advertising in the App, and no third-party tracking or attribution software development kits (SDKs). Emails you ask us to send are the one exception to "no tracking": we count whether you click their links (Section 1(M)). The one SDK it includes is a crash-reporting service, described below. Optional usage analytics, if you allow them, use no SDK. The App does not read your contacts, photos, microphone or location, and sends you push notifications only if you turn them on. The camera is used only if you choose to scan a payment card.

### A. Information We Do NOT Collect

* **Advertising or Tracking Identifiers:** We do not collect your device's advertising identifier (IDFA or Android advertising ID), and we do not track you across other apps or websites. The App does not show Apple's App Tracking Transparency prompt because it does not track.
* **Location Data:** We do not access or collect location data of any kind.
* **Usage Analytics (only if you allow it):** The first time you use the App you may be asked whether to share anonymous usage. If you say no, or never answer, nothing is sent. If you say yes, the App sends counts of steps such as finishing an onboarding step, building a capsule, viewing a piece, adding to the cart, starting or completing checkout, opening Julia, searching (the fact of a search, never your words), filtering, sharing, opening the App, liking, saving, writing a comment (never its words), applying a referral code, and errors and crashes (only that one happened), to **PostHog** (US region), with a random identifier created when you say yes. It carries no name, email, address, measurements, order or payment details, and no location (IP-based location is switched off). Turn it off any time in **Settings**; the identifier is then deleted from your device. Timing information the App records for development is written only to a local log on your device and is not transmitted.
* **Sales Statistics (for every order):** When an order is placed or a return is refunded, our server sends **PostHog** (US region) the value of the goods, the number of pieces, their fashion houses and, if a referral code earned on the order, that code. So that repeat purchases can be counted, it includes a code computed from your email address with a secret key only we hold; your email address itself is not sent, nor is your name, address, order number, products or payment details. This does not depend on the usage analytics choice above and is not linked to it.
* **Crash Reports:** If the App crashes or hits an unexpected error, it sends a report to **Sentry**, our crash-reporting provider: the error message and stack trace, the screen name, the App version, your device model and operating system version. No user identifier is attached. Before sending, the App removes anything that looks like an email address, phone number, card number, token or address, and it attaches no name, account, measurements, order details, screenshots or location. Reports are kept for no more than 90 days. You can turn this off at any time in **Settings → Privacy**; nothing is then sent.
* **Optional Account (only if you create one):** You can create one with your email address and a password, sign in with an emailed code, or use Sign in with Apple. We then hold your email address (Apple may give us a private relay address), an Apple identifier if you used Apple, your password only as a salted hash that cannot be read back, the version and time of the Terms you accepted, a count of failed sign-ins to block guessing, and, **automatically while you are signed in**, a copy of your profile (measurements, style choices, colours and budget), settings, delivery address, saved-piece folders, your likes, saves, follows and notes, your Julia chats and notes, and the orders you place, so they appear on any phone you sign in to. Your profile, address and Julia chats are encrypted before they are stored. We never receive your payment details: Apple and Stripe handle those. Signing out removes this data from that phone; it stays in your account until you delete it. Sign-in codes are stored only as a hash and expire after 10 minutes; session tokens are stored only as a hash. You can **export** everything held for your account, and **delete** the account in **Profile → Account**, which deletes the account, the synced data, saved-piece watches and notification devices. Orders already placed are kept as described in Section 6.
* **Notifications (only if you turn them on):** In **Settings** you can allow notifications about your orders (shipped, delivered), saved pieces that are back in stock in your size or cheaper, and a reminder about a capsule you built. If you allow them, your phone's push token (and the saved pieces and orders you chose to be told about) is sent to our server and delivered through **Expo's** push service, with Apple's or Google's notification services. Notification text contains no name, address or order number. Turn them off any time in Settings; the token is then deleted from our server.
* **Microphone, Photos or Contacts:** The App does not request access to any of these.
* **Camera:** The App may ask for the camera only when you choose to scan a payment card. We do not take or keep photos.

### B. Information Stored Locally, On Your Device Only

To provide its core function, Veralux stores the following information **on your device**:

* **Your measurements:** bust or chest, waist, hips, and, if you enter them, height, inseam and US shoe size, plus your chosen unit (centimetres or inches).
* **Your style profile:** your wardrobe (women's or men's), your style approach (Paris or Italy), and the colours, fabrics, patterns, silhouettes and fashion houses you select.
* **Your budget.**
* **Fit adjustments:** a small note, by garment type, of whether a returned item was too small or too large, so the App can refine future sizing.
* **Your capsule, cart and approvals:** the pieces in your current capsule, the ones you have approved, and the items in your cart.
* **Your order history ("Transaction History"):** the orders you have placed and their status.
* **Likes, saves and comments:** the pieces you like or save and the comments you write. Comments are not shared with other people.
* **Saved payment method (if you save one):** a payment token from Stripe, the card's last four digits, expiry date and the name on it, in secure storage. We do not store the full card number or security code.
* **Referral code (if you apply one):** the code and when you applied it.
* **Julia (if you use her):** your choice to allow her, your recent chat messages, the style notes she keeps for you, and a random identifier for your installation.
* **Your saved delivery details:** your name, delivery address, phone number and email address. These are kept in your device's secure storage (iOS Keychain or Android Keystore, through `expo-secure-store`).

Your measurements and style profile are used on your device to select sizes and build your capsule. They are **not** sent to any supplier, and are sent to us only if you allow Julia (Section 1(D)). When you order, only the **size label** of each piece you chose (for example "IT 40" or "M") is sent with the order, not your measurements.

### C. Information Shared When You Place an Order

If you buy pieces through the App, we and the companies that complete your order need the following information:

* **Order details:** the pieces, sizes and quantities you buy, the prices and the order total, including tax.
* **Delivery and contact details:** your name, delivery address, phone number and email address. A carrier needs your phone number and email address to deliver an international parcel and to send tracking updates.
* **Payment details:** your card details are entered into Stripe's secure card field, or supplied by Apple Pay or Google Pay, and go directly to our payment processor, **Stripe**. The full card number and security code are never saved on your device or on our servers. We receive a payment confirmation and reference and limited card details such as the last four digits.

Your order details and delivery details are processed on our servers so that we can place your order with the supplier, collect and show you tracking information, and handle returns and support. We also use it to prevent fraud, to meet legal obligations and, if you applied a referral code, to work out commission (Section 1(E)).

### D. Julia, Our AI Stylist (Only If You Allow Her)

The App sends nothing to Julia until you tap **Allow**. When you then send a message, the following goes to our server and on to **Anthropic**, our AI provider, to write the reply:

* your recent messages;
* your measurements and any size adjustments from returns;
* your wardrobe, colours, fabrics, patterns, fashion houses, silhouettes, budget and capsule size;
* the capsule pieces or catalogue results needed to answer;
* the style notes Julia keeps for you, if personalisation is on.

Julia never receives your name, address, phone number, email address, payment details or order history, unless you type them into the chat, so please do not. We do not keep your messages, measurements or her replies on our server after answering. Anthropic processes them under its own terms and may keep them for a limited period. We keep, for each installation and day, a message count and the cost of answering, and a scrambled (hashed) form of the network address used to register, to prevent abuse.

You can turn Julia off at any time in **Profile → Julia**.

### E. Referral Codes

If you apply a referral code, our server records the code, when it was used, a one-way hash of the email address on your order, and the order number and amounts, including any refund or dispute. This is used to pay the person who shared the code. They may see the order number and amounts, but not your name, email or address.

### F. Talking to a Client Advisor

If you message a Veralux client advisor or book a video appointment, our server keeps your name, email address, the topic and message you wrote, the basket value if you came from the cart, and the appointment time. We use it only to reply and to hold the appointment, and delete it after 12 months. If you use **Contact Us**, we keep your name, email address, topic, message, your confirmation number and, if you give them, your satisfaction and recommendation ratings. We use them to reply and to improve the service, and delete them after 12 months. If you choose WhatsApp instead, your message goes through WhatsApp under its own privacy policy and is not stored by the App.

If you ask for a monogram, a made-to-order piece or a repair, we keep your name, email, the piece (if any) and what you wrote for 12 months, and we pass the details of the request, but not your email address, to the partner atelier we ask for a quote. Nothing is made or charged until you agree in writing.

### G. Gift Notes, Promo Codes and Gift Cards

If you send an order as a gift, we keep your gift message and the "from" name with the order and email you a receipt without prices. If you use a promo code or a gift card, we record the code you used and the amount it took off the order. Gift card codes are stored only as one-way hashes. Your order record shows the discount, so a return refunds the amount you actually paid, and any part paid with a gift card goes back onto the card.

If you **buy a gift card**, our server keeps the amount, currency, your name and email address, and, for a gift, the recipient's name and email address and your message. We use them to take payment, email the card and the receipt, prevent fraud and help with problems. The recipient's name, email and your message are deleted after 12 months; the record of the sale is kept as long as the law requires. The cards you bought are also listed on your device, in secure storage. If you add a card to **Apple Wallet** or **Google Wallet**, its code, amount and balance go to Apple or Google to create the pass, under their own privacy policies.

### H. Fit Answers

If you tell us how a piece fit, or return it as too small or too large, we record the piece, the size and your answer, with nothing that identifies you, and show the totals to other customers once enough people have answered.

### I. Address Suggestions

If the App offers address suggestions, the part of the address you have typed (and the country) is sent through our server to our address-suggestion provider, **Geoapify**, to find matches. We do not keep or log what you type. The suggestions are only a convenience: check them before you continue.

### J. Membership

If you create an account, we work out your membership tier from the orders you attach to it, less what you return. This is calculated when you open Membership or check out, and is not stored as a separate record or shared. A limited release may be open to some tiers before others, so at checkout our server checks your tier.

### K. Order Status on Your Lock Screen and Widget

If you leave it on in Settings, the App shows an order that is on its way (the order number and a stage such as "On its way") as a Live Activity on your Lock Screen and in a Home Screen widget. Anyone who can see your Lock Screen can see it. It is held by iOS on your phone and is not sent to us. Turn it off in Settings.

### L. Server Logs

Like most online services, our server records technical details of requests, such as IP address, time and the page or function requested, to keep the service running and secure.

---

### M. Website Invite List and Marketing Emails

**What you give us.** If you ask for an invite on our website, we store the email address you type, your country if you choose one, your first name if you give it, your time zone as your browser reports it, where on the site you signed up, the date, and the version of the wording you agreed to beside the tick box. The tick box is never ticked for you.

**Confirming.** We then send one email asking you to confirm your address. Until you press its button we send nothing else, and an address that is not confirmed within 30 days is deleted.

**What we send once you confirm.** Everyone who confirms gets the same emails, whatever phone they have: up to ten emails over about five weeks about building a capsule wardrobe (the last three are check-ins), then a newsletter about once a month, and a message when Veralux is available on Android. If you stop responding to the check-ins we stop the newsletter, but we still send the one Android message unless you unsubscribe. If you are already a customer, or become one, the series stops and you get the newsletter only. These emails promote Veralux; they are not order emails, and they are sent only to people who asked for them.

**Replies.** If you reply to one of these emails, a copy of the notice that you replied (your address and the subject) reaches our email provider so that the series stops.

**What we record.** We record which of these emails we sent you, whether you clicked a link in them (our email provider, Resend, counts the clicks; we do not count whether you opened an email), whether you then placed an order and its amount, and the choices you make on the email preferences page. Your first name, if you give it, is used only to greet you. We do not combine this with what is on your device or with Julia, and we do not use it to decide what we show you in the App.

**Your choices.** Every email has links to **Email preferences** and **Unsubscribe**. On the preferences page you can choose only an occasional note, pause the emails for 90 days, unsubscribe from all marketing emails, or unsubscribe and have your details deleted. Unsubscribing does not stop order, delivery, return or sign-in emails, which are not marketing. If you unsubscribe or ask for deletion, we keep a one-way scrambled form (hash) of your address, from which the address cannot be read back, so that we never email you again.

**Where it is kept and for how long.** It is kept on our server (Railway, in the United States) and sent through Resend, which also sends our order emails. It is not shared with anyone else. We delete a contact one year after their emails ended (because you ordered, replied, did not respond to our check-ins, or unsubscribed). While you remain on the newsletter list we keep your details until you unsubscribe or ask us to delete them, which you can do at any time on the preferences page or by writing to the address in Section 10. The website sets no cookies and uses no analytics.

### N. Buying on Our Website

You can buy pieces on our website as well as in the App.

* **Your cart.** "Add to cart" saves the pieces and sizes you chose in your browser's local storage, on your device. It is not a cookie, it is not sent to us, and it holds no personal details. It stays until you remove the pieces, buy them or clear your browser's data.
* **What we receive.** Nothing about your cart reaches us until you press "Continue to payment". Then we receive your email address, name, delivery address and phone number, and the pieces and sizes you chose. We do not save these in your browser. We handle them as we handle an App order (Sections 1(C), 3 and 6). A checkout that you start but do not pay for is deleted from our server within two days.
* **Referral, promo and gift card codes.** If you arrive by a link that carries a referral code, or type one, our server checks it and records the code and the time (Section 1(E)). Your browser's local storage then keeps a claim number for that code for 30 days, so it can be attached to your order; it holds no personal details, and the site tells you whether the code was recognised. A promo code or gift card code you type is sent to our server when you press "Continue to payment", so it can take the amount off and show you the total. A gift card's balance is set aside for your checkout until you pay or the checkout expires.
* **Payment.** You pay on a page hosted by Stripe, not on our website. Your card details, or Apple Pay or Google Pay, go directly to Stripe and we never see or store the card number. We pass Stripe your email address, delivery address and the order amounts so that it can show you what you are paying and send you a receipt. Stripe may use cookies and its own fraud checks on that page, under its own privacy policy.
* **No tracking.** Our website sets no cookies and has no analytics or advertising. The only script on it is our own, and it talks only to our server (Railway, in the United States).

## 2. How We Use Information

We use the information in Section 1 only to:

* Build your capsule and choose pieces in your size, colours and budget, on your device.
* Show your cart, orders and tracking in one place.
* Take payment, place your order with the supplier that carries each piece, and deliver it.
* Tell you if an item has sold out and help you replace it.
* Process returns and refunds, and answer your support requests.
* Answer you through Julia, if you allow her.
* Pay referral commission, if you applied a code.
* Keep the service secure, meet our legal, tax and accounting obligations, and prevent fraud.

We do not sell your information, we do not use it for advertising, and we do not use it to profile you. The one exception is the emails you ask for in Section 1(M): they promote Veralux and use your country, your phone and whether you click their links to decide which email to send and when.

---

## 3. Who We Share Information With

We share information only with the companies that need it to run the features you use:

* **Our dropshipping platform, Shopwoo, and the fashion wholesale suppliers on it** (such as **Brands Gateway**) receive your order lines, delivery address, phone number and email address so they can pack and ship your items. Some suppliers ship from the European Union and the United States, so your information may be transferred across borders.
* **Shipping carriers** used by the suppliers (for example DHL, FedEx and UPS) receive your delivery details to deliver the parcel.
* **Stripe**, our payment processor, receives your payment details and billing information, and handles them under its own privacy policy. When you buy on our website, Stripe also hosts the payment page and receives your email address and delivery address with the order. We also use **Stripe Tax**, which receives your delivery address and the order amounts to calculate the sales tax or VAT. Stripe sends you a receipt for your payment.
* **Sentry**, our crash-reporting provider, receives the crash reports described in Section 1, unless you turn them off.
* **Klarna**, if you choose to pay with Klarna through Stripe, receives your name, address, email and the order amount to decide on and run the payment, under its own privacy policy.
* **Geoapify** receives address text as described in Section 1(I), only while you type an address.
* **Partner ateliers**, for a monogram, made-to-order piece or repair you ask for, receive the details of the request (not your email address) so they can quote.
* **Resend**, our email provider, receives your email address, name and order summary so it can send your order confirmation, shipping and delivery notices, and return instructions, and, if you create an account, your sign-in codes. If you ask for our emails and confirm your address, it also sends you those emails from a separate sending address and counts the clicks on their links. It also delivers gift cards to the people you send them to, and replies to Contact Us messages.
* **Expo, Apple and Google** deliver notifications if you turn them on (push token and the notification text); **Apple** verifies Sign in with Apple if you use it.
* **PostHog (US)** receives anonymous usage counts only if you allow them, and the sales statistics described in Section 1(A).
* **Anthropic**, our AI provider, receives what is listed in Section 1(D), only if you allow Julia.
* **Railway**, our hosting provider, runs our server and database.
* **Apple or Google** process Apple Pay or Google Pay payments if you choose them.
* **Tax and fraud-prevention providers**, if we use them, receive only what is needed to calculate tax or review a payment.
* **Authorities and advisers**, where the law requires it or where we need advice to protect our rights.

Each of these companies handles your information under its own policy and legal obligations, and may process it in countries other than yours, including the United States and the European Union. To deliver an order, your name, address, phone number and email address are also sent to the courier and customs authorities in the country of delivery, whose data protection laws may differ from those where you live.

---

## 4. Third-Party Websites, Images and the In-App Browser

* **Fashion house websites.** The Home tab lists fashion houses. When you tap one, its website opens in an in-app browser sheet (Safari View Controller on iOS or Chrome Custom Tabs on Android). That site is run by the fashion house, not by us. We cannot see what you do there, and the site may set cookies or collect information under its own policy.
* **Product images.** Product photographs are loaded over HTTPS from our suppliers' image servers and saved in a cache on your device so they load faster. When your device requests an image, the server that hosts it can see your device's IP address and user-agent string, as any website would. We do not receive this information.
* **Links.** We do not embed third-party tracking tools, advertising or social-media plug-ins in the App.

---

## 5. Children's Privacy

Veralux is not directed to children. Purchases require you to be at least 18 years old, or the age of majority where you live. We do not knowingly collect personal information from anyone under 13 (or under 16 in the European Economic Area and the United Kingdom). If you believe a child has placed an order or sent us personal information, contact us and we will delete it.

---

## 6. Data Retention and Deletion

* **On your device:** Your measurements, preferences, capsule, cart, order history, likes, saves, comments, referral code, Julia chat and notes, saved payment method and saved delivery details stay on your device until you delete them. Go to **Profile → Settings → Delete my data** to erase them from the device and reset the App. Deleting the App also removes its stored data, per standard iOS and Android behavior. Cached product images are removed when the App is deleted or your device clears the cache.
* **Order records we hold:** We keep order, delivery, payment-reference and return records for **7 years** from the date of the order, so that we can deliver it, handle returns, refunds and complaints, and meet tax, accounting and legal requirements. After that we anonymise them: your name, street address, email and phone number are removed, and the country, items and amounts are kept.
* **Account and notifications:** If you created an account, it and what is synced to it stay until you delete the account in **Profile → Account** ("Delete my data" on the device does not delete it). A notification device is deleted when you turn notifications off, or when the push service reports it no longer exists.
* **Client advisor requests, appointments, partner enquiries and Contact Us messages:** deleted after 12 months.
* **Gift cards:** recipient details and messages are deleted after 12 months; sale and balance records are kept for as long as the card has a balance and the law requires.
* **Julia and referrals:** Julia's daily usage counts and referral records are kept for as long as needed to prevent abuse and to pay and account for commission.
* **Requesting deletion of order records:** Email us at the address in Section 10 and we will delete the order information we hold about you, except what we are required by law to keep. The in-app "Delete my data" button cannot remove these server-side records on its own.
* **Website cart and checkout:** the cart lives only in your browser. A website checkout that is started but not paid is deleted from our server within two days; a paid one becomes an order record, kept as described above.
* **Website invite list and marketing emails:** an unconfirmed address is deleted after 30 days. A confirmed contact is kept while you are on the newsletter list, and deleted one year after their emails ended. An unsubscribe leaves only a one-way hash of the address so we do not email you again. You can ask us to delete your details at any time. See Section 1(M).

---

## 7. Your Rights

Depending on where you live (for example the European Economic Area, the United Kingdom, or California), you may have rights regarding your personal data, including the right to know what we hold, to access, correct or delete it, to receive a copy, to object to or restrict processing, and to withdraw consent. You also have the right to complain to your data protection authority.

Because most of your information lives only on your device, you control it directly through the App and your device settings. For the order records we hold, email us and we will respond within the time the law allows (30 days in the EEA and UK, 45 days in California). We will not discriminate against you for exercising these rights.

**Legal bases (EEA and UK):** We process order and delivery information because it is necessary to perform our contract with you (to deliver what you bought) and to comply with legal obligations (tax and accounting). We process Julia data with your consent, which you can withdraw at any time. We send marketing emails only with your consent (the tick box and your confirmation), which you can withdraw at any time by unsubscribing; withdrawing does not affect what we did before. We rely on our legitimate interests to prevent fraud, keep our service secure, measure our sales and pay referral commission. **California:** We do not sell or share personal information as those terms are defined in California law.

---

## 8. Security

Your delivery details are kept in your device's secure storage. Your other App data is held in the App's private storage, which your device protects with its passcode, biometrics and disk encryption. Information sent between the App and our servers, and card details sent to Stripe, travel over encrypted HTTPS connections. We limit the order information on our servers to what is needed to fulfil orders. No system is completely secure, so we recommend that you keep your device and its operating system up to date and protected with a passcode.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time, for example when we add a supplier or change how orders are handled. Any changes will be posted here with an updated "Last Updated" date. Material changes will also be noted in the App's release notes.

---

## 10. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy, please contact us:

* **Email:** abraham_doe@vynues.com
* **Website:** [Privacy Policy](https://blackarsenic88.github.io/perpetua-docs/veralux_privacy_policy.html)
