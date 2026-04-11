# Atlas Privacy Policy

**Effective date:** April 11, 2026
**Last updated:** April 11, 2026

## Summary

This is a plain-language summary. The full policy is below and takes precedence.

- **What Atlas collects:** your phone number or email (for sign-in), a username you pick, anything you post, your approximate location so we can unlock countries/states/counties on your globe, and basic device info needed to send you push notifications.
- **What we never collect:** your contacts, your browsing history, your health data, your exact address, your payment info.
- **Who we share data with:** Supabase (our database host), Mapbox (for map tiles), Apple (for push notifications and Sign in with Apple), and Google (only if you use Google Sign-In). None of them sell your data.
- **What you control:** you can make your profile private, block or mute other users, turn off push notifications, and delete your account at any time. Deleting your account removes all your data from our servers.
- **How to reach us:** email itsatlasapp@gmail.com.

---

## 1. Who we are

Atlas is an iOS travel social app built by a solo developer based in the United States. This Privacy Policy explains what data we collect when you use Atlas, why we collect it, who we share it with, and the choices you have. Throughout this policy, "we," "us," and "Atlas" refer to the app and its operator. "You" refers to the person using Atlas.

If you have any questions about this policy or how your data is handled, contact us at **itsatlasapp@gmail.com**. We read every email and respond personally.

## 2. What Atlas does, and why data is involved

Atlas is a travel journal and social network. The core loop is:

1. You walk, drive, or fly into a new country, state, or county.
2. Atlas uses your phone's location to detect where you are.
3. After you've spent enough time in that region, Atlas "unlocks" it on your personal globe.
4. You can post photos and notes about the trip, share a postcard, and browse other travelers' journeys.

Every piece of data we collect exists to make that loop work, to keep your account secure, or to protect the community. We don't collect data for advertising. We don't collect data to resell. We don't build shadow profiles.

## 3. The data we collect

### 3.1 Account and profile data

When you sign up, you give us one of the following, depending on how you choose to sign in:

- **Phone number** (one-time SMS code sign-in): we send you a 6-digit code via SMS and store your phone number so we can recognize you next time you sign in.
- **Google account email and name** (Google Sign-In): Google tells us your email address and display name. We store a reference to your Google account so we can recognize you next time.
- **Apple ID email (or private relay address) and name** (Sign in with Apple, coming soon): Apple tells us your email (real or relay) and optional name. We store a reference to your Apple ID.

Once you're in, you choose a **username**, and you can optionally add a **bio**, **profile photo**, and **home country**. You can change or remove any of these at any time from Edit Profile.

### 3.2 Location data

Location is the heart of how Atlas works. We collect your approximate location in two modes:

- **When you're using the app (foreground):** standard GPS + WiFi positioning when the app is open.
- **When the app is in the background:** low-power "significant location change" monitoring. This is an iOS feature that only wakes the app when your phone has moved several hundred meters or more. It does not continuously track you. It does not drain your battery.

**How we use your location:**

We use your location only to determine which country, state, or county you are currently in. We convert each GPS reading into a country code (like `USA`), a state name (like `California`), and, for the United States, a county FIPS code (like `06037` for Los Angeles County). **These country/state/county codes are what we store.** We do **not** store your raw GPS coordinates in our database, and we do not build a history of your movements.

Atlas uses a time threshold before an unlock counts: you need to accumulate a certain amount of time in a region before it unlocks. That timer runs entirely on your device. We do not send per-minute location pings to our servers.

**You can revoke location access at any time** in iOS Settings → Privacy & Security → Location Services → Atlas. If you revoke access, you can still use Atlas to browse your feed, view other users, and see your existing globe — you just won't unlock new regions automatically.

### 3.3 Content you create

Anything you post inside Atlas is stored on our servers so other users can see it (subject to your privacy setting). This includes:

- **Unlock posts** — short notes you write when you unlock a new region
- **Postcards** — photos and captions you share after a trip
- **Comments** on other users' posts
- **Likes** on other users' posts
- **Trips** — titled collections of places, photos, songs, and posts
- **Wishlist** countries you want to visit
- **Direct messages** you send to other users

Photos you upload are stored in encrypted cloud storage managed by our database host (Supabase). Only the URL to the photo is in the database; the file sits in object storage.

### 3.4 Social graph

We record who you follow, who follows you, who you block, and who you mute. This information is used to build your feed, suggest new travelers, and hide content you don't want to see.

### 3.5 Device and push notification data

If you allow push notifications, Atlas asks iOS for a device token (APNs token) and stores it on our server so we can send you notifications when someone likes your post, comments, mentions you, follows you, or sends you a message. You can turn off push notifications entirely in iOS Settings or control which categories you receive in Atlas → Settings → Push Notifications.

We also store basic device info associated with the token: the platform (always `ios` today) and when the token was registered. We do **not** collect your device's advertising identifier, your IP address beyond what's automatically logged by our hosting provider for abuse protection, your browser history, or any information about other apps on your phone.

### 3.6 Reports

If you report a post, comment, or another user, we store your report so our moderation team (currently, one human — the developer) can review it. We never tell the person you reported that you were the reporter.

### 3.7 What we do NOT collect

To be explicit: Atlas does **not** collect or access any of the following:

- Your contacts / address book
- Your call or SMS history
- Your photo library metadata (we only read files you explicitly pick from the photo picker)
- Your browsing history or URLs visited outside Atlas
- Your health or fitness data
- Your payment or credit card information (Atlas is currently free)
- Your email contents
- Your exact home address
- Background microphone, camera, or screen recording
- Device advertising identifiers (IDFA)

## 4. How we use your data

We use the data listed above only to:

1. **Run the app.** Authenticate you, show you a feed, unlock regions on your globe, and deliver the features of Atlas.
2. **Protect the community.** Review reports, enforce blocks, and investigate abuse.
3. **Send you notifications you asked for.** If you enabled push, we'll ping you when someone interacts with your content.
4. **Fix bugs.** If the app crashes, we may log the stack trace (never your personal data) to figure out what went wrong.

We do **not** use your data for any form of advertising, profiling, behavioral targeting, or sale to third parties. We do not build audience segments. We do not share your data with data brokers.

## 5. Who we share data with

Atlas is built on a small number of trusted infrastructure providers. They are contractually required to handle your data in accordance with their own privacy standards and to only process data as needed to provide their services to us.

| Provider | What they do | What data they see |
|---|---|---|
| **Supabase** | Our database and file storage host | All app data: your profile, posts, photos, messages, trips, visits, etc. Encrypted at rest and in transit. |
| **Mapbox** | Map tiles and geocoding | Your device's anonymous requests for map tiles as you pan/zoom. Your user identity is **not** sent with these requests. |
| **Apple** | Push notifications (APNs), Sign in with Apple (coming soon), App Store distribution | Your APNs device token (a random string, not your Apple ID). For Sign in with Apple, your email or private-relay address. |
| **Google** | Google Sign-In (only if you use it) | Your Google email and basic profile. Only if you choose to sign in with Google. |
| **Twilio** (via Supabase) | SMS delivery for phone sign-in codes | Your phone number, only long enough to deliver the 6-digit code. |

We have **no** advertising partners, no analytics providers, no crash-reporting SaaS. We are not selling your data to anyone.

## 6. Where your data lives

Our database and file storage are hosted in the United States. If you are outside the US, using Atlas means your data is transferred to and stored in the US. By using Atlas, you consent to this transfer.

## 7. How long we keep data

- **Account data:** for as long as your account is active, plus up to 30 days of backup retention after you delete your account. After that it is permanently gone.
- **Posts, trips, messages, visits:** deleted immediately when you delete your account or remove them individually.
- **Abuse-related records** (reports, blocks): retained for as long as needed to enforce our community standards, even if your account is deleted.
- **Server logs** (hosting provider): typically rolled over within 30 days.

## 8. Your rights and choices

You are in control of your data. Inside Atlas you can:

- **See everything you've posted** on your profile page
- **Edit** your username, bio, avatar, and home country at any time
- **Make your profile private** so only followers see your posts
- **Block or mute** any user
- **Turn off any push notification category**
- **Delete your account**, which permanently removes your profile, posts, photos, comments, likes, trips, messages, visits, wishlist, blocks, and push tokens from our database in a single transaction

If you prefer, you can email **itsatlasapp@gmail.com** with any of these requests:

- A copy of your data in a machine-readable format ("data export")
- Correction of data we hold about you
- Deletion of specific data
- Restriction or objection to processing
- Any other privacy question

We will respond within a reasonable time frame (typically within 14 days).

Depending on where you live, you may have additional rights under laws like the EU GDPR, the UK GDPR, the California Consumer Privacy Act (CCPA), or similar. We honor all of those rights for every Atlas user regardless of jurisdiction, because it's simpler and more honest than drawing lines on a map.

## 9. Children

Atlas is not intended for anyone under **13 years of age**. We do not knowingly collect data from children under 13. If we learn that we have collected data from a child under 13, we will delete it immediately. If you are a parent or guardian and you believe your child has provided data to Atlas, please email us.

## 10. Security

We use industry-standard security practices:

- All network traffic between the app and our servers is encrypted with TLS.
- Data at rest is encrypted by Supabase.
- Database access is protected by row-level security (RLS), meaning you can only read and write your own data.
- Passwords are never stored; we rely on phone/OAuth/Apple sign-in.
- Sensitive account actions (like deleting your account) require two confirmations.

No security system is perfect. If we become aware of a data breach affecting you, we will notify you as soon as we reasonably can and tell you what we know and what we're doing about it.

## 11. Changes to this policy

If we make material changes to this policy, we will update the **Last updated** date at the top and notify you inside the app. For significant changes (new data types collected, new third parties, changes to your rights), we'll give you at least 14 days' notice before the change takes effect.

## 12. Contact

Questions, complaints, or requests about this policy:

**itsatlasapp@gmail.com**

Atlas is a solo-developer project. Emails are read by the person who built the app, and replies come from a real human, usually within a few days.
