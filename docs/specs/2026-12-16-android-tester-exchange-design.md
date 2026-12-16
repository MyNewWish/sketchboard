# Android tester exchange: design

Date: 2026-12-16
Status: approved 2026-12-16; shelved, likely not worth building (see Existing alternatives)
Target repo: a new open-source repo (not yet created)

## Intent and why

Google Play requires new personal developer accounts to run a closed test with
at least 12 testers opted in for 14 days in a row before an app can go to
production. Indie developers get stuck here: they don't have 12 people, and
existing services that find testers (ontest.app, testmybuild.app) charge or have
paid tiers.

This is a free, open-source website where Android developers swap testing with
each other. Every developer who wants testers also tests other developers' apps.
It runs on good faith and a public record: who installed what, and who was
confirmed by the app's owner.

Success: a developer with no testers can list an app, get 12+ real testers
through the exchange, and pass Google's requirement without paying anything.

## Existing alternatives

Checked on 2026-12-16, after the design was approved. Several services already
do this, and some are free peer-to-peer exchanges. Because of that, the idea is
**shelved: likely no need to build it.**

| Service | Format | Free? | How testing is checked |
|---|---|---|---|
| [TheClosedTest](https://www.producthunt.com/products/theclosedtest-get-12-testers-free/launches) ([repo](https://github.com/neerajlovecyber/TheClosedTest-apk)) | Android app | Says 100% free | Daily screenshot proof |
| [TestTrack](https://github.com/almasumdev/testtrack) | Android app, code on GitHub | Free | "Crews" of developers test each other's apps; daily proof from real usage |
| [PeerPlay](https://peerplayapp.com/) | Website | Free one-for-one swap | Not clear |
| [TestDuo](https://play.google.com/store/apps/details?id=com.testduo.app) | Android app | Free, no coins | Pairs developers to test each other |
| [Testers Community](https://groups.google.com/g/testers-community/about) | Google Group plus an app | Free | Test 3 apps to earn credits |
| [TesterExchange](https://testerexchange.com/) | Website | Paid, or free if you test | Not clear |

Many paid tester sellers also exist on Fiverr and Upwork.

**What this design would add:** it's web-only, so testers don't need a helper
app. Listing requires the Play page's developer email to match the login Gmail.
"Tested" means the owner confirms they received feedback, instead of the site
collecting screenshots or usage data. All data is public, and the browse order
alternates almost-done apps with new ones.

**If this is ever picked up again:** start by reading TestTrack (free, open
source, the same idea). Contributing to it may beat starting over.

These notes come from the services' own descriptions in search results.
Licenses and how well each service works were not checked.

## Goals

- Free for everyone, with no paid tier, ever.
- Sign in with Gmail only.
- All data is public, except feedback, which never touches the site.
- Listing an app takes a pasted Play link. The site fills in the rest.
- Proof of ownership: the developer email on the Play listing must match the
  signed-in Gmail.
- A simple points system that rewards people who test others' apps.
- Hosting and storage on free tiers, with no credit card on file.
- Open-source code.

## Non-goals

- Verifying installs, or verifying that a tester stayed for 14 days. Nothing
  outside the phone can see this, so the site doesn't try.
- Collecting or showing feedback. Feedback goes through Google Play's private
  tester feedback, visible only to the owner and the tester.
- Adding testers to the Play Console for the developer. The developer copies the
  Gmail addresses and adds them to the closed test.
- iOS or any store other than Google Play.
- Removing apps from the list.

## Anti-goals

These would make it a failure even if it technically works:

- Any cost to users, or any requirement for a card on the hosting account.
- Making developers type in app details the Play page already has.
- New apps buried so deep in the list that they never get testers.

## Constraints

- Low traffic, low data. It must fit comfortably in a free tier.
- Gmail-only sign-in (`@gmail.com`). Developers whose Play support email is on
  their own domain can't list. The user accepted this.
- **Only apps with a public Play page can be listed.** Apps that are only in
  closed testing, with no public store page, are not supported (the user's
  decision). This may exclude some developers who are still in their first
  closed test.
- Play Store pages have no official API. The site reads the public HTML of
  `https://play.google.com/store/apps/details?id=<package>`, so the reader must
  tolerate layout changes and fail clearly when it can't parse a page.

## How it works

### People and identity

- A **user** is one Gmail account. The Gmail address is the user's public
  identity and appears on their profile and on every app they've installed.
  It's public by design, because developers need it to add testers to their
  closed test.

### Points

- Every new user starts with **10 points**.
- Listing an app costs **10 points**, so everyone can list their first app
  right away.
- Each **confirm** a user receives adds **1 point**. Ten confirms pay for the
  next listing.
- The site recommends installing **14** apps per app you list. This is a
  recommendation only, shown in the UI and never enforced.

### Listing an app

1. The user pastes a Play link, for example
   `https://play.google.com/store/apps/details?id=com.mynewwish.bearbright`.
2. The site fetches that page on the server and reads the app name, icon, short
   description and developer contact email.
3. If the page can't be fetched or isn't public ("not found", a consent page,
   blocked, or unparseable), the listing is refused with a clear message saying
   that only apps with a public Play page are supported. There's no manual
   fallback.
4. If the developer email doesn't match the signed-in Gmail (case-insensitive),
   the listing is refused with a clear message.
5. If they match and the user has at least 10 points, the app is listed and
   10 points are deducted.
6. The app page shows the closed-test join link,
   `https://play.google.com/apps/testing/<package>`, next to the Install button.

### Installing (becoming a tester)

- On any app's page, a signed-in user clicks **Install**. This records the
  relationship "this user is testing this app." The owner can see the tester's
  Gmail and add it to the closed test in the Play Console.
- The tester then joins through the join link, installs the app from Play, uses
  it, and sends feedback through Play.
- The site states the expectation clearly: keep the app installed for 14 days
  and send feedback. It doesn't check either.
- A user can't install their own app.
- *Claude's call:* a tester can undo an Install until the owner confirms them.
  Confirms, and the points they gave, are permanent.


### Confirming

- A **confirm** means: "I, the owner, received feedback from this tester."
- The owner's app page lists everyone who clicked Install. The owner picks
  testers from that list and confirms them. This can happen any time, with no
  waiting period.
- Each confirm gives the tester 1 point. A tester can be confirmed only once per
  app.

### Browse order

Apps are never removed. The order decides what testers see first. The count is
the number of people who clicked Install.

- **Top tier:** almost-done apps (10–13 installs) and new apps (0–3 installs),
  alternating one from each group. Neither group always wins.
- **Middle tier:** apps partway there (4–9 installs).
- **Bottom tier:** apps with 14 or more installs. Still visible, but last.
- Within a group, the oldest listing comes first, so nobody waits forever.

Example:

```
13 ▸ Bear Bright        ← one away from 14
 0 ▸ Pocket Budget      ← new
12 ▸ Trail Log
 1 ▸ Habit Dots
 7 ▸ Recipe Box
16 ▸ Flash Quiz         ← already has enough
```

### Public profile

Each user's profile is public and shows their Gmail, their listed apps, the apps
they've installed, the number of confirms they've received, and their points
balance.

## Approaches

Considered for where the site runs:

| | Approach | Trade-off |
|---|---|---|
| **A** | **Cloudflare Pages + Workers + D1** | One free account with no card. It never sleeps, and the free tier (~100k requests/day) far exceeds the need. The Worker fetches Play pages. Google sign-in is hand-wired: a "Sign in with Google" button, and the Worker verifies the ID token. That's slightly more code than built-in auth. |
| B | Supabase + GitHub Pages | Google auth and Postgres come built in, and an Edge Function reads Play pages. But free projects pause after a week of no activity, which is a real risk at low traffic. |
| C | Firebase | Google sign-in is the most natural fit. But server functions (needed to read Play pages) require the paid Blaze plan with a card, so another host would be needed just for that step. |

**Picked: A.** It's the only option that's free, card-free, never paused, and
all in one place.

## Decided by the user

- Gmail-only sign-in. All data public.
- The developer email on the Play listing must match the login Gmail.
- App details are pulled automatically from the Play link.
- Confirm = the owner received the tester's feedback. Confirms can happen any
  time.
- Points: start with 10, a listing costs 10, and confirms earn points.
- 14 installs is a recommendation, not enforced.
- Feedback stays in Google Play and is never stored on the site.
- Only apps with a public Play page can be listed, with no manual-entry fallback.
- Apps are never removed. Ranking is as described above, with the two top-tier
  groups alternating.
- Hosting: Cloudflare Pages + Workers + D1. Open source.

## Proposed by Claude, accepted by the user

- 1 point per confirm.
- The closed-test join link is shown on each app page.
- Oldest first within a ranking group.
- Public profile contents, as listed above.

## Left to the builder

- Frontend framework and styling.
- Database schema and indexes.
- How the Play page is parsed, and how often app details refresh, if at all.
- Session handling after Google sign-in (cookie, JWT and so on).
- Rate limiting and basic abuse protection within free-tier limits.
- The repo license (any OSI-approved license).
