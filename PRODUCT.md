# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Photo enthusiasts who want great-looking photos with little effort: they know what shutter speed and RAW are and like having control, but they would rather get the look right in camera than spend time editing. The page also has to work for capable everyday iPhone shooters who care how their photos look.

## Product Purpose
Still is an iPhone camera app (not launched yet) that applies film looks live in the viewfinder, keeps an untouched original of every photo so it can be re-developed later, and adds manual control, RAW and a Photo Lab. This site is its pre-launch home: it must make people want the app before it exists in the App Store and give them a way to hear about the launch. It also hosts the privacy policy and support pages the App Store requires.

## Positioning
Dynamic: a look built live from the scene in front of the camera, several times a second, led by a colour the photographer picks (Warm, Sunset, Rose, Night, Cold, Teal, Green). The chosen colour is pushed forward where the scene has it and leaned towards where it doesn't, while skin stays natural. Around it: every look is visible before the shutter is pressed, and every shot keeps a clean original.

## Operating Context
Visitors arrive from a shared link or the App Store listing, mostly on an iPhone. Launch is not announced; there is no App Store link yet. The launch call to action is an email to support@stillcamera.app (forwarded to the developer), not a hosted sign-up list.

## Capabilities and Constraints
- Static HTML/CSS served by GitHub Pages from the public repo Sha-Dox/stillcamera.app at https://stillcamera.app (an .app domain, HTTPS only).
- No analytics, trackers, third-party scripts or web fonts fetched from other hosts; the privacy policy promises the app has no tracking and the site should match.
- Features that exist and may be shown: live film looks with intensity and quick switch; Auto and Dynamic looks; Photo Lab (re-develop, crop/straighten, portrait blur, retouch, presets, batch); manual exposure (shutter/ISO priority, full manual), focus peaking, zebras, histogram, horizon level, AE/AF lock; drive modes (burst, interval/time-lapse, HDR brackets, panorama, focus stack, night, long exposure and light trails); RAW, ProRAW, Smart RAW; 2000s digicam mode with date stamp; photo map with facing direction, light, sun and weather; video; Still Pro (yearly subscription with a one-week trial, or lifetime purchase). The app itself is free to download (AppStore/metadata.md: "Price: Free (Still Pro is an in-app purchase)"); free photos carry a thin Still film strip.
- Undecided: launch date and prices. Do not state either.

- Sourced copy facts: Dynamic colours and their numbers come from the engine's focus table (Sources/LUTCore/ColorMatch.swift, AutoLook.focuses): Warm hue 85° lift +1.5, Sunset 62° lift 0, Rose 355° lift +1, Night 305° lift −4, Cold 275° lift 0, Teal 205° lift 0, Green 140° lift +0.5. Still Pro covers every film look plus the Pro tools, with a one-week free trial ("Try everything free for a week, then subscribe yearly or buy it once", AppStore/metadata.md). Digicam is described in the listing as "a compact from 2004". Photo locations are off until turned on (privacy policy).

## Brand Commitments
- Name: Still. App icon: amber aperture blades on near-black (img/icon.png). The app's own UI is dark with cream text and an amber accent.
- Contact: support@stillcamera.app. No personal names, addresses or the developer's own email anywhere on the site.
- Rejected by the owner: generic startup layout (headline, subhead, button, row of feature cards) and retro costume (sprocket holes, light leaks and film props everywhere).

## Evidence on Hand
- Real app screenshots rendered from the app's built-in demo scene: AppStore/screenshots in the app repo (camera, looks, photo lab, frame, digicam, map). The map screenshot shows real streets and must not be used.
- No reviews, testimonials, user counts, press or awards exist. Do not invent any.
- No real photos shot with Still are available yet; any example imagery must be labelled as illustrative or come from the app's demo scene.

## Product Principles
1. Show the photo, not the interface: the result is the argument.
2. Get it right in camera; editing is optional, never required.
3. The original is sacred: nothing Still does is destructive.
4. Private by default: nothing leaves the phone unless the photographer sends it.

## Accessibility & Inclusion
No product-specific requirement established beyond WCAG AA contrast and respecting reduced motion.
