---
title: Privacy Notice
url: /privacy
comments: false
---

_Last updated: 28 November 2026_

This notice covers the Google OAuth app run by Aaron Carson ("I", "me") so that my own Home Assistant instance can use the [YouTube integration](https://www.home-assistant.io/integrations/youtube/). It's a personal project, not a commercial service.

## Who's responsible

Aaron Carson, United Kingdom. Contact: [hello@aaroncarson.co.uk](mailto:hello@aaroncarson.co.uk).

## What data the app accesses

When you sign in with Google and grant access, the app receives:

- An OAuth access token and refresh token
- Read-only YouTube data (`youtube.readonly`): your channel details, the channels you subscribe to (so you can pick which to track), and those channels' latest uploads and subscriber counts

The app does not ask for your Google password and never sees it.

## How it's used

The data is used only to show YouTube information inside Home Assistant (sensors for the latest upload and subscriber count of the channels you choose). It is not used for advertising, profiling, or anything else.

## Where it's stored

Tokens and YouTube data are stored only on the Home Assistant instance that completed the sign-in. I don't run a separate server or database for this app, and the data isn't copied anywhere else.

## Sharing

I don't sell, rent or share your data with anyone. It's not transferred to third parties except Google itself, which processes requests under [Google's Privacy Policy](https://policies.google.com/privacy).

## Google API Services User Data Policy

The app's use and transfer of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. The app also uses the [YouTube API Services](https://developers.google.com/youtube/terms/api-services-terms-of-service); see YouTube's [Terms of Service](https://www.youtube.com/t/terms).

## Retention and deletion

Data is kept until the integration is removed from Home Assistant, which deletes the stored tokens. You can also revoke access at any time from your [Google Account permissions page](https://myaccount.google.com/permissions). To ask me to confirm deletion, email the address above.

## Your rights

Under UK GDPR you can ask for access to, correction of, or deletion of your personal data, and you can complain to the [Information Commissioner's Office](https://ico.org.uk/). The lawful basis for processing is your consent, given when you authorise the app.

## Changes

If this notice changes, the updated version will be posted here with a new date.
