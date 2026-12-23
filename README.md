# Pedal Pelican

One bird. One bike. No licence. A funny side-scrolling runner for phone and browser.

![Pedal Pelican](store/feature-graphic.png)

| | | |
|---|---|---|
| ![Beach](store/phone-1.png) | ![Candy world](store/phone-3.png) | ![Boss fight](store/phone-4.png) |

- 50 levels in 10 worlds, 10 bosses, 4 difficulty settings and an endless mode
- 10 riders, most with their own power, plus bikes, hats, upgrades, daily missions and trophies
- Plain JavaScript and Canvas: no game engine, and all art and sound are generated in code
- Wrapped for Android and iOS with [Capacitor](https://capacitorjs.com)
- Built with the help of AI (Claude)

**[Play it in your browser](https://georgemicu2024.github.io/pedal-pelican/)**, on a phone or a computer.

**Controls:** Space or Up to jump (twice for a double jump, hold to glide), Down to duck, H to honk, P to pause.

## Building the apps


The whole game is `www/index.html`. App ID: `com.pedalpelican.game`. **Change the ID before your first store upload if you want another one; it can never change afterwards.** It is in `capacitor.config.json`, `android/app/build.gradle` (twice), `android/app/src/main/res/values/strings.xml`, the `MainActivity.java` package and folder, and the Xcode project.

## Try it on your Android phone
1. Install Node 22 and Android Studio.
2. In this folder run `npm install`, then `npx cap sync`, then `npx cap open android`.
3. Plug in the phone and press Run.

No Android Studio? Put this folder in a GitHub repo, open Actions, run "Build Android test app" and download the APK.

## Google Play
1. Create a Play Console account.
2. Android Studio: Build > Generate Signed App Bundle. Create a key and **back it up with its password**.
3. Create the app in Play Console, upload the `.aab` to Closed testing, and invite your testers.
4. Fill in Data safety. The game collects nothing, has no ads and no purchases; progress stays on the phone. You also need a privacy policy page that says so.
5. For each update, raise `versionCode` in `android/app/build.gradle`.

## App Store
Needs a Mac with Xcode and an Apple Developer membership. Run `npm install`, `npx cap sync`, `npx cap open ios`, choose your team under Signing, then Product > Archive.

## Store text
**Name:** Pedal Pelican
**Short description:** One bird. One bike. No licence. Jump, duck and honk through 50 silly levels.
**Full description:** He is a pelican. He has a bike. Nobody is asking questions. Ride through ten ridiculous worlds, from the beach to the Moon and back through the Sugar Dimension. Jump crabs, duck gulls, honk at everything and fight ten very annoyed bosses. 50 levels, four difficulties, ten riders with their own powers, eight bikes, Fish Frenzy, daily missions, trophies, an endless mode, and twelve hats of no practical value.
**Icon:** `store/icon-512.png`
**Feature graphic (Google Play):** `store/feature-graphic.png`
**Phone screenshots:** `store/phone-1.png` to `phone-6.png` (1080 x 1920; the App Store needs its own sizes)
