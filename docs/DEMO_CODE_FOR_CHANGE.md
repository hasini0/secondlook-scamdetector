# Code for Change: test messages and demo script

Judged on **Impact, Originality, Technical Execution, Presentation**. The script hits each one on purpose. Target length: **2:30**.

## Test messages (all checked against the real engine)

Every result below came from running `analyze()` on the exact text, so you know what will appear on screen before you hit record. All names, numbers and links are made up.

### Scams: should warn

| # | Message | Level you'll see | Signs it highlights |
|---|---|---|---|
| 1 | **Fake Netflix billing**<br>`Netflix: Your payment was declined and your membership will be cancelled today. Update your billing details within 2 hours to keep watching: https://netflix.billing-update-secure.xyz/account` | Strong (12) | Asks for private info, Scares you, Rushes you + link X-ray |
| 2 | **Bank "security team" wants your OTP**<br>`This is HDFC Bank security team. We blocked a suspicious transaction on your account. To reverse it, please share the OTP you just received with our agent. Do not tell anyone else, this is confidential.` | Strong (10) | Asks for a security code, Keep it secret, Scares you |
| 3 | **Crypto "mentor" from an old friend**<br>`hey long time! i've been doing crypto trading with a mentor and made 4x in 2 weeks, guaranteed returns. she can help you too, just deposit $500 to start, the platform is bit-profitx.com` | Strong (8) | Unusual way to pay, Send money, Easy money |
| 4 | **Prize with a fee**<br>`Congratulations! Your mobile number has won $750,000 in the International Mobile Draw. To claim your prize, send your full name, address and a processing fee of $95 to claims@intl-draw-winners.com` | Some (5) | Unusual way to pay, Too good to be true |
| 5 | **"Like videos" job**<br>`Hello! I'm Sarah from a recruitment agency. We saw your profile. Part-time remote job, earn $300-$800 per day just liking videos. No experience needed. Message me on WhatsApp to start today, limited spots!` | Some (4) | Easy money offer, Moves you to another app |
| 6 | **Electricity cut-off tonight**<br>`Dear Consumer, your electricity power will be disconnected tonight at 9:30 pm because your previous month bill was not updated. Please immediately contact our electricity officer 555-014-2290. Thank you.` | Some (3) | Rushes you, Gives you a number to call |

Messages 4–6 land on **Some warning signs**, not Strong. That's useful on camera: answer the three questions (*Not expecting it → Don't know them*) and the level goes up to Strong. It shows your context can raise the warning.

### Normal messages: should stay calm

| # | Message | Level |
|---|---|---|
| 7 | `Hi Ana, this is Bright Smile Dental. Reminder: your cleaning is on Tue 9 Dec at 3:15pm. Reply C to confirm or call us at the number on our website to reschedule.` | No common warning signs |
| 8 | `hey are we still on for dinner saturday? i booked the thai place for 7, tell me if that's too early` | No common warning signs |
| 9 | `Your Amazon package with 2 items was delivered. Track and view details in the Amazon app under Your Orders.` | No common warning signs |

### QR codes (already in `docs/demo-qr/`)
- `fake-refund-upi.png`: "scan to receive" that actually **sends** ₹4,999. Best one for the video.
- `fake-parking-meter.png`: fake PayPal page on a `.top` site.
- `real-website.png`, `free-wifi.png`: harmless, to show it doesn't cry wolf.

## Before you record
- Chrome, desktop width, zoom 110–125% so text reads on video. Close other tabs and turn off notifications.
- Copy messages 2 and 6 into a notes app so you can paste them quickly.
- Open `fake-refund-upi.png` on your phone to hold up to the webcam.
- Do one full practice run. Talk slower than feels natural.
- Confident delivery: say statements, not hopes. "It catches", not "it should hopefully catch". Smile on the first line; people can hear it.

## Script (about 2:30)

**0:00 – Quick note (5s)** *(say it plainly, then move on)*
"Quick note: Second Look is a project I first built in October for an earlier hackathon, and I'm sharing it here with the organiser's OK."

**0:05 – Hook (15s)** *(face cam or the home screen)*
"In 2024, people in the US reported losing over twelve billion dollars to fraud, according to the FTC. And scams don't win with clever technology. They win with a feeling: panic, a deadline, a 'this is your bank'. Second Look gives you a calm second opinion in that exact moment."

**0:15 – Paste a real-world scam (35s)** *[Impact]*
Tap **Paste** → message **2** (bank OTP) → **Take a second look**.
"This one looks like it's from my bank. Second Look says: **strong warning signs**. And it shows me why, in plain words: it asks for a security code, it tells me to keep it secret, and it tries to scare me."
Tap a highlight chip so it jumps to the words. "It points at the exact sentence doing the manipulation. That's what helps people spot the next one on their own."
Open **Why this level?** "No black box. Every point is shown."

**0:50 – Link X-ray (15s)** *[Technical]*
Paste message **1** (Netflix). Scroll to the link card.
"It says Netflix, but the real address is billing-update-secure dot xyz. Second Look reads the link without ever opening it."

**1:05 – QR X-ray (25s)** *[Originality]*
**I have a QR code** → **Use camera** → hold up the UPI code.
"Someone buying my old sofa says: scan this to receive your payment. Second Look decodes it on the device and tells me the truth: **this would send ₹4,999 to someone.** You never scan to receive money."

**1:30 – Phone call mode (20s)** *[Impact]*
**I'm on a phone call right now** → tick *They say they're from your bank* → *They want you to move money*.
"Phone scams take the most money, and there's nothing to paste. Tick what the caller is saying and it tells you right away: **hang up. It's OK to hang up.**"

**1:50 – Calm, honest, and helpful after the fact (25s)**
Paste message **8** (dinner). "A normal message stays calm. But it never says 'safe', because no tool can promise that."
Then **Already responded?** → India → *I sent money*. "If someone already paid, it builds a step-by-step recovery plan for their country. In India, calling 1930 goes straight to the top."

**2:15 – Privacy and how it's built (10s)** *[Technical]*
How it works tab. "No server, no AI service, no trackers. Your message never leaves your phone, and the browser itself blocks any outgoing request. It works offline and installs like an app."

**2:25 – Close (5s)**
"Second Look. Pause, understand, check. Make the most dangerous moment a little safer."

## Lines to keep handy if a judge asks
- **Who is it for?** Parents, grandparents, students with first jobs: anyone who gets a message and isn't sure.
- **Why not just use AI?** Your private messages would go to a server. This runs fully on your device, and it explains its reasons, so people learn.
- **How accurate?** On a frozen test set it never saw during tuning: about 3 in 4 scams caught, 1 false alarm in 12 normal messages. We publish that honestly.
