# Atlas Privacy Policy

**Effective date:** April 11, 2026
**Last updated:** December 16, 2026

## Summary

This is a plain-language summary. The full policy below takes precedence.

- **What Atlas collects:**
  - Your phone number, email, or Apple/Google sign-in details.
  - A username you pick and anything you post.
  - Your location. We use it to unlock countries, states, and counties on your globe and, if City Exploration is on, to draw the streets you've walked in your home city.
  - The location data stored inside photos you choose to import.
  - Crash reports.
  - The device token needed for push notifications.
- **What we never collect:** your contacts, browsing history, health data, payment details, or advertising identifier. We never sell your data or use it for advertising.
- **Who we share data with:**
  - Our infrastructure providers: Supabase (database), Mapbox (maps and place search), Apple (maps search, place names, push, Sign in with Apple, Apple Music), and Sentry (crash reports).
  - OpenStreetMap (city outlines) and Google (only if you sign in with Google).
- **What you control:**
  - Make your profile private, block or mute people, and pause or turn off City Exploration.
  - Delete your street history, turn off notifications, and delete your account at any time.
  - Deleting your account removes your data from our servers.
- **Contact:** itsatlasapp@gmail.com

---

## 1. Who we are

Atlas is an iOS travel social app built by a solo developer based in the United States. This policy explains what data Atlas collects, why, who it is shared with, and the choices you have. "We," "us," and "Atlas" mean the app and its operator. "You" means the person using Atlas.

Questions about this policy or your data: **itsatlasapp@gmail.com**. We read every email and reply personally.

## 2. What Atlas does, and why data is involved

Atlas is a travel journal and social network. The core loop is:

1. You go somewhere: a new country, state, county, or a new street in your own city.
2. Atlas uses your phone's location to work out where you are.
3. Once you've spent enough time there, Atlas "unlocks" that place on your personal globe.
4. You can post photos and notes, send postcards, plan trips, and follow other travelers.

Every piece of data we collect exists to make that loop work, to keep your account secure, to fix crashes, or to protect the community. We don't collect data for advertising or to resell, and we don't build profiles of people who don't use Atlas.

## 3. The data we collect

### 3.1 Account and profile data

When you sign up, we receive one of the following, depending on how you sign in:

- **Phone number** (SMS code sign-in). We text you a 6-digit code and store your number so we recognise you next time.
- **Apple ID email (real or private-relay) and name** (Sign in with Apple). Apple shares your email and, if you allow it, your name.
- **Google account email and name** (Google Sign-In). Google shares your email and display name.

You then choose a **username**, and you can optionally add a **bio**, **profile photo**, **home country**, and **travel interests**. You can change or remove these at any time in Edit Profile.

### 3.2 Location data

Location is how Atlas works. The app reads your location in two ways:

- **While you're using Atlas:** standard GPS and Wi-Fi positioning.
- **In the background (only if you allow "Always"):** iOS "significant location change" monitoring. It wakes Atlas only when your phone has moved a meaningful distance. It is not continuous tracking. Every feature also works with "While Using."

We use your location in three ways.

**a) Unlocking places.** Each location reading is turned into a place:
- a country code (e.g. `USA`);
- a state or province;
- a county or district (e.g. US county code `06037`).

To do this, your coordinates are sent to Apple's geocoding service. We store the **places you've unlocked and when you unlocked them**, not the coordinates used to work them out. The time-in-place timer that decides when a place unlocks runs on your device.

**b) City Exploration (street-level history).** If City Exploration is on, Atlas records a **simplified trail of the GPS points you've walked or driven**, as precise coordinates with start and end times. It uses this trail to reveal the streets you've explored on your globe.

Atlas also works out your **home city** from where you spend most of your time. It stores:
- the city's name and outline;
- which small areas (each a couple of hundred meters across) of the city you've visited.

Details:
- **Visibility:** this history is visible **only to you**. Other users can never see your trail, your home city's explored areas, or your live location.
- **Default:** City Exploration is **on by default**.
- **Turning it off:** go to **Settings → City Exploration**. You can also pause it for the day.
- **Deleting it:** you can delete your whole street history at any time in **Settings → Delete all tracks**.

**c) Location on posts.** When you tag a place on a postcard or trip, we store the place name and its coordinates. You pick that place, and it's shown to whoever can see the post. Atlas never adds your live location to a post.

**Your choices.** You can turn location access off at any time in iOS Settings → Privacy & Security → Location Services → Atlas. You can still browse your feed and your existing globe; new places just won't unlock automatically.

### 3.3 Photo library (Import from Photos)

Atlas offers a one-time **Import from Photos** feature that unlocks places you've already been. If you use it:
- Atlas reads the **location and date stored in your photos**, across the photos you give it access to.
- The photos themselves **never leave your device** and are never uploaded by this feature.
- The photo locations are turned into places on your device, with help from Apple's geocoding service. Only the resulting unlocked places are saved to your account.

Separately, when you add photos to a postcard, trip, or your profile, **only the photos you pick** are uploaded, so they can be shown in Atlas.

### 3.4 Content you create

Anything you post is stored on our servers so it can be shown to others, according to your privacy setting. This includes:
- postcards and their photos, captions, tagged places, restaurants, activities, and soundtrack;
- comments, likes, and stamps;
- trips, along with their places, links, chat messages, and songs;
- wishlists and saved collections;
- drafts you save;
- **direct messages**, which are stored so they can be delivered and shown to you and the recipient.

Photos are stored in cloud storage run by Supabase, our database host.

### 3.5 Social graph

We record who you follow, who follows you, and who you block or mute. We use this to build your feed, suggest travelers, and hide content you don't want to see.

### 3.6 Device, notifications, and app usage

- **Push notifications.** If you allow notifications, we store your device's push token and your notification preferences, so we can tell you when someone interacts with you. Turn categories on or off in Atlas → Settings → Push Notifications, or turn them all off in iOS Settings.
- **Onboarding progress.** We record which sign-up step your account has reached. This helps us find where new users get stuck. It is linked to your account and used only to improve Atlas.

### 3.7 Crash and performance reports

When Atlas crashes or hits an error, it sends a diagnostic report to **Sentry**, our crash-reporting provider. A report contains:
- the technical details of the error;
- your device model and iOS version;
- the app version;
- a random account ID, so we can tell whether one person keeps hitting the same bug.

For a small sample of sessions, Sentry also receives timing data about how fast screens and network requests are.

Reports **do not** include your name, username, email, phone number, messages, photos, or location. We strip identifying details before a report is sent, and we have turned off screenshots in reports.

### 3.8 Reports and moderation

If you report a post, comment, message, or user, we store the report so it can be reviewed. The person you reported is never told who reported them.

### 3.9 What we do NOT collect

Atlas does **not** collect or access any of the following:
- your contacts or address book;
- your call or SMS history;
- your browsing history;
- your health or fitness data;
- payment information (Atlas is free);
- your microphone or camera;
- your device's advertising identifier (IDFA).

Atlas does not track you across other companies' apps or websites.

## 4. How we use your data

We use the data above only to:

1. **Run Atlas.** Sign you in, unlock places on your globe, show your feed, and deliver messages and notifications.
2. **Protect the community.** Review reports, enforce blocks, and investigate abuse.
3. **Fix and improve the app.** Diagnose crashes and slow screens, and see where sign-up is confusing.

We do **not** use your data for advertising, behavioral targeting, or profiling, and we never sell or rent it.

## 5. Who we share data with

Atlas runs on a small number of service providers. Each one only processes data as needed to provide its service to us.

| Provider | What they do | What they receive |
|---|---|---|
| **Supabase** | Database, file storage, and sign-in | All account and app data in sections 3.1–3.8. Encrypted in transit and at rest. |
| **Mapbox** | Map display and city / place search | Map tile requests as you browse the globe. Text you type into city search, and approximate coordinates when looking up your home city. |
| **Apple** | Place names (geocoding), place search on postcards, push notifications, Sign in with Apple, Apple Music | Coordinates to turn into place names; text you search for; your push token; your Apple sign-in details; song searches if you add a soundtrack. |
| **Sentry** | Crash and performance reporting | The diagnostic reports described in 3.7. |
| **OpenStreetMap (Nominatim)** | City outlines for your home city | The name of your home city (not your account or exact location). |
| **Google** | Google Sign-In (only if you use it) | Your sign-in with Google. |
| **Twilio** (via Supabase) | Delivers SMS sign-in codes | Your phone number, only to deliver the code. |
| **Resend** | Emails new abuse reports to our moderator | The contents of a report you file. |

We have **no** advertising or data-broker partners.

## 6. What other users can see

- **Profile:** your username, profile photo, bio, and follower and following counts. Anyone signed in to Atlas can see these.
- **Your travels and posts:** the countries, states, and counties you've unlocked, your globe, trips, wishlist, posts, comments, the places you tag, and your follower lists.
  - If your account is **public**, any signed-in user can see them.
  - If your account is **private** (Settings → Private Account), only followers you approve can see them.
- **Messages:** direct messages, including postcards sent in a message, are visible only to you and the person you're talking to.
- **Blocking:** someone you block can't see your travels or posts, follow you, or message you.
- **Never shown to other users:**
  - your live location;
  - your City Exploration trail;
  - your home city's explored areas;
  - your phone number;
  - your email.

## 7. Where your data lives

Our database and file storage are hosted in the United States. If you use Atlas from outside the US, your data is transferred to and stored in the US.

## 8. How long we keep data

- **While your account is active:** we keep your data until you delete it or delete your account.
- **Deleting your account** immediately and permanently removes:
  - your profile, posts, photos, comments, likes, and stamps;
  - your trips, messages, and wishlist;
  - your unlocked places, City Exploration history, and home city;
  - reports you filed or that were filed about you, and your blocks;
  - your notification settings and push tokens;
  - your sign-in record.

  Copies in our database provider's backups expire within **30 days**.
- **Crash reports** are kept by Sentry for no more than **90 days**.
- **Hosting logs** are typically rolled over within **30 days**.

## 9. Your rights and choices

Inside Atlas you can:
- see everything you've posted on your profile;
- edit your username, bio, photo, home country, and interests;
- make your profile private;
- block or mute anyone, and report content;
- turn off City Exploration, pause it for a day, or delete your street history;
- turn notification categories on or off;
- **delete your account** (Settings → Account → Delete Account).

You can also email **itsatlasapp@gmail.com** to ask for:
- a copy of your data in a machine-readable format;
- correction or deletion of specific data;
- restriction of, or objection to, how we process your data;
- anything else about your privacy.

We aim to reply within 14 days. Depending on where you live, you may have rights under laws such as the EU or UK GDPR or the California Consumer Privacy Act. We honor these rights for every Atlas user, wherever you live.

## 10. Children

Atlas is not intended for anyone under **13**. We do not knowingly collect data from children under 13. If we learn that we have, we will delete it. If you believe your child has given data to Atlas, please email us.

## 11. Security

- All traffic between the app and our servers is encrypted (TLS).
- Data is encrypted at rest by our database provider.
- Database rules (row-level security) limit each account to its own private data. City Exploration history and home-city data can be read only by their owner.
- Atlas doesn't use passwords. Sign-in is by SMS code, Apple, or Google.
- Deleting your account requires two confirmations.

No system is perfect. If a breach affects your data, we will tell you as soon as we reasonably can, along with what we know and what we're doing about it.

## 12. Changes to this policy

When we change this policy, we update the **Last updated** date above. For significant changes, such as new kinds of data, new providers, or changes to your rights, we will notify you in the app at least 14 days before they take effect.

## 13. Contact

**itsatlasapp@gmail.com**

Atlas is a solo-developer project. Emails are read by the person who built the app, and replies come from a real human.
