# Magazine cover reel app: design

Date: 2026-12-23
Status: draft, awaiting approval
Working name: Cover Reel (placeholder; final name open)
Target repo: a new repo (not yet created)

Items marked **(call)** are Claude's proposals, not something the user asked for.

## Intent and why

A phone app that turns a few photos of yourself into a short vertical video in
which you are the star of a series of moving magazine covers. You take some
photos, the app removes the backgrounds and enhances them, you mix them with
magazine cover styles and your own text, and it makes a video for Instagram
Reels, YouTube or TikTok.

The idea started from a WeChat article about giving flat photos a 3D look by
moving the person and the background separately
([original](https://mp.weixin.qq.com/s/qZts1PhrDR387fI7zvtF6w),
[English notes](https://github.com/MyNewWish/ai-creation-wiki/blob/main/raw/ai-3d-and-motion/2026-12-07-photo-to-3d-parallax-live-photo.md)).
Its magazine effect, extra layers sliding in behind and in front of the person,
is the core of this app.

**Who it's for (assumed, not confirmed by the user):** ordinary people who want
to look like a cover star in a clip they can post, without editing skills.

**Success (call):** someone who has never edited a video goes from opening the
app to a saved reel in under 3 minutes, and wants to post it.

## Goals

- Free to use. Everything in the first version runs on the phone.
- The user's own photos, so the face is always really theirs.
- Many cover styles, with text the user chooses.
- One video that suits Reels, TikTok and YouTube Shorts.
- iPhone and Android.

## Non-goals for the first version

- No AI backend, server, accounts or payments.
- No AI-generated poses or AI retouching (see Later).
- No keeping the photo's real background behind the person. It would leave a
  hole to fill, which needs a paid or rougher step.
- No direct posting to Instagram, YouTube or TikTok **(call)**.
- No music **(call)**. The video is silent and people add a sound in the app
  they post from, which avoids music licensing.
- No wide (16:9) video **(call)**.
- No support for Android phones without Google Play services, which includes
  most sold in mainland China **(call)**.

## Anti-goals

- A face that no longer looks like the person.
- Copying real magazines. Time's name, logo and red-border cover are protected
  trademarks, and so are other magazines'. No real magazine names, logos or
  lookalike covers ship in the app or its store listing.
- Feeling like a video editor, with a timeline and many controls.
- Photos leaving the phone without the user sharing them.

## How it works

```
1 Photos     2 Clean up      3 Covers         4 Text           5 Reel
take or  →   background  →   pick a style →   title, name, →   order, preview,
pick 3-5     removed,        for each         headlines        save or share
             enhanced        photo
```

### 1. Photos

- Take photos in the app or pick them from the phone. 3 to 5 is suggested;
  1 to 8 is allowed **(call)**.
- Optional pose outlines on the camera screen, which can be turned off
  **(call)**.
- A short line asks people to use photos of themselves or of someone who has
  agreed **(call)**.

### 2. Clean up

- The background is removed automatically with the phone's own tools.
- If several people are found, all are kept as one cutout **(call)**.
- If no person is found, the app says so and offers another photo or the brush
  **(call)**.
- A simple brush adds or erases parts of the cutout **(call)**.
- Enhancement is applied automatically. An "original" switch turns it off
  **(call)**.

### 3. Covers

Each photo gets one cover, built as a stack of layers:

```
 front   headlines, date, barcode    <- slides in
         the person, cut out         <- moves a little
         magazine title              <- partly hidden by the head
 back    designed backdrop           <- moves the least
```

- Moving each layer by a different amount gives the 3D feel. No depth map or
  background filling is needed.
- 8 original styles at launch **(call)**: news, fashion, sports, business,
  retro, music, travel and tech.
- A style sets the backdrop, fonts, colors, text positions, starter text and
  motion. Styles are data files, not code, so more can be added cheaply
  **(call)**.
- The app picks a different style for each photo to start with; one tap changes
  it **(call)**.
- The person can be moved and resized with drag and pinch **(call)**.

### 4. Text

- The user chooses the magazine title, their name and the headlines.
- Every style comes with starter text that people tap to change, so nobody
  faces a blank page **(call)**.
- Long text shrinks to fit, to a readable minimum, and then stops accepting
  characters **(call)**.
- Fonts ship inside the app and must be licensed for that use. Open-source
  fonts are preferred **(call)**.

### 5. Reel

- Each cover is on screen for about 3 seconds, with the text sliding in and a
  quick transition to the next **(call)**. 3 to 5 photos give roughly 10 to 15
  seconds.
- The user can reorder covers and watch a preview.
- Output is a vertical 1080x1920 H.264 MP4 at 30 fps **(call)**.
- Important text stays away from the edges, where the posting apps put their
  own buttons and captions **(call)**.
- The video is saved to the phone, and the phone's share menu opens so the user
  can send it to Instagram, YouTube or TikTok **(call)**. Any single cover can
  also be saved as a picture **(call)**.
- No watermark **(call)**.
- The last project is kept on the phone, so closing the app doesn't lose it
  **(call)**.

## Phone requirements and reach

| Feature | iPhone | Android |
|---|---|---|
| Remove background | Apple Vision [person mask](https://developer.apple.com/documentation/vision/vngeneratepersoninstancemaskrequest.md), iOS 17+ | [ML Kit subject segmentation](https://developers.google.com/ml-kit/vision/subject-segmentation/android), Android 7+, Google Play services, beta |
| Enhance | Core Image [auto adjustment](https://developer.apple.com/documentation/coreimage/autoadjustment-keys.md) | The app's own light, color and sharpness fix; Google's [Media Enhancement](https://developer.android.com/media/ai-enhancement/get-started) as a bonus where supported, beta |

**Minimum versions (call):** iOS 17 (iPhone XR/XS or newer) and Android 10.

- **iPhone:** at least 93% qualify: 79% on iOS 26
  ([Apple, June 2026](https://developer.apple.com/support/app-store/)) plus 14%
  on iOS 18 ([secondary report](https://guide4mac.com/news/ios-26-adoption-trails-79-percent/)).
  That's about 1.4 billion phones, using an outside estimate of 1.5 billion
  active iPhones.
- **Android:** 96.6% run Android 10 or later
  ([October 2026](https://apilevels.com/)). That's about 2.9 billion phones,
  using Google's 2021 figure of 3 billion active devices, which was recalled
  and not rechecked.
- These are ceilings, not forecasts of users.

**Things to handle:**

- ML Kit downloads its model through Google Play services. The first use may
  have to wait, and needs a connection. Show progress and allow a retry.
  Everything works offline after that.
- ML Kit suggests images of at least 512x512, and works on still photos only.
- Media Enhancement supports a [list of phones](https://developers.google.com/android/guides/releases)
  such as Pixel 6 and 7 and Galaxy S22 to S26. The app must ask whether the
  phone is supported and quietly use its own fix if not.
- ML Kit may send Google performance metrics, though not the photos. The
  privacy text must say so.
- The Google pages read did not state a price for either library. Confirm before
  release.

## Existing alternatives

Checked on 2026-12-23, mostly from what each says about itself. None was tested.

| What | Format | Free? | How it handles the moving cover |
|---|---|---|---|
| [CapCut magazine cover maker](https://www.capcut.com/create/magazine-cover-maker) | Website | Called free | Makes a cover from a picture; its page mentions no motion |
| [Pippit 3D zoom templates](https://www.pippit.ai/templates/3d-zoom-effect-template) | Website | Free to start | Video templates with depth and motion; none are magazine covers |
| [Zinely](https://apps.apple.com/us/app/id6768931422) | iPhone app | Not confirmed | Turns portraits into magazine-style covers; full listing not read |
| [Parallax](https://apps.apple.com/us/app/id1477551336) | iPhone app | Free, paid upgrades | One-tap 3D photos; its listing mentions no covers |
| [Photogeniq](https://apps.apple.com/app/id6737214921) | iPhone app | Paid credits | AI-made photos |
| [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) | Open-source code | Free (MIT) | Closest match: one portrait becomes a magazine-style 3D video. Needs technical setup |
| [DepthFlow](https://github.com/BrokenSource/DepthFlow) | Open-source code | Free (AGPL) | Photo to 3D video; no covers |

**What this adds:** several of your own photos, matching covers and a finished
reel in one place, with no setup or editing. No product found does that whole
path.

**Main risk:** the effect is easy to copy, and CapCut could offer it as a
template; its users may already have made one. The edge has to be better-looking
covers and less effort. The user chose to continue knowing this.

## Approaches

**First, how the picture is made:**

- **Layers put together on the phone (chosen by the user).** Free to run,
  private, and the face stays real. Needs a designed backdrop.
- **The article's method,** with depth maps and AI background filling. Keeps the
  real background, but costs money or needs heavy processing, and results vary
  by photo.
- **AI poses from one photo.** Less effort for the user, but faces can change
  and every reel costs money.

**Second, how the app is built:**

1. **One shared app for both phones (chosen).** Covers, layers, motion and the
   reel are written once. Only cutout, enhancement and video saving use each
   phone's own tools. Covers look the same everywhere; the phone-specific parts
   need care.
2. **Two separate native apps.** Best speed and polish, but every cover and
   animation is built and maintained twice.
3. **iPhone only first.** The most mature tools, but leaves out Android, and
   adding it later means mostly starting over.

A website was ruled out because it can't use these built-in phone tools.

**Release order (agreed):** Android first, because the user is on Windows and
building for iPhone needs a Mac or a paid cloud Mac. A new personal Google Play
account needs a closed test with 12 testers for 14 days before launch; see
[Android tester exchange](2026-12-16-android-tester-exchange-design.md).

## Suggested build order (call)

1. **Prove the look:** one photo, one cover style, moving layers, a saved video
   on an Android phone. Stop here if it doesn't look good enough to post.
2. The full five-step flow with 3 styles.
3. All 8 styles, the brush and pose outlines.
4. Closed test and Android release.
5. iPhone version.

## Later, not in this version

- Paid AI poses and AI retouching. The user wants to charge for AI and keep the
  rest free. This needs an AI service, in-app purchases and a small server to
  protect the key and check payments. Until then the app earns nothing.
- Keeping the photo's real background, a wide video for YouTube, more styles.

## How to check it's done

- On an Android 10 or later phone, 4 photos become a saved reel, and the reel
  plays correctly after upload to Instagram, TikTok and YouTube Shorts.
- After the first model download, the whole flow works in airplane mode.
- The person's face is unchanged apart from light, color and sharpness.
- The title sits behind the head and headlines in front, in every style.
- A phone without Media Enhancement support completes the flow normally.
- No real magazine name or logo appears in the app.

## Left to the builder

- The shared framework. Flutter is suggested, not required.
- How frames are drawn and encoded, and how the preview matches the saved video.
- The exact enhancement recipe, transitions, motion amounts and style artwork.
- Screen design, app name and icon.
