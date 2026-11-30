## A smart display for my own desk

Diplos began with a wish to put my old phones to use. I wanted a smart display on my desk, tailored to my needs, with several tools available beside my computer. A phone already had a screen, connectivity and enough processing power. It needed an app and an enclosure that would let it take on a new role.

That became Diplos: an iOS and Android app with a collection of tools that users can arrange in their own order and display individually or two side by side. The artwork below comes from the materials prepared for Google Play and shows an example calendar and clock layout.

[hero]

## Making the phone part of the desk

I designed the enclosure from scratch for a specific old phone, matching the style of my room and desk. 3D printing let me fit its shape to the device and provide continuous USB charging without a visible cable. The finished setup stays on my desk.

[media:1]

I mainly use the clock, calendar, music controls and controls for my [smart home system](/en/projects/smart-home). Diplos connects another personal project to the devices I already use. The app and enclosure were developed for the same setting and everyday use.

## Long-running use and OLED screen protection

The phone is meant to display a clock, calendar or other tools for hours at a time, so I added measures to reduce the risk of OLED burn-in. After a period of inactivity, coloured backgrounds fade to black, the content dims and screen brightness is lowered. The interface periodically shifts by a few pixels so that static elements do not stay in exactly the same position. Users can adjust these settings, and touching the screen restores the regular view.

I also reduced unnecessary work during extended use. Time-driven view updates run only for visible panels and pause when the app moves to the background. The camera preview stops when screen protection activates, and an embedded web page is released after fading out by default. This keeps features that are not currently in use from continuously using the old phone's resources.

## From a personal setup to an app for others

I already had React Native experience from commercial projects, but publishing those apps had been someone else's responsibility. With Diplos, I decided to learn the whole cycle, from the idea and first implementation to preparing a product for an independent app store release.

This is a solo project. I am responsible for the concept, interface, mobile app, backend, product website, enclosure and release preparation. I develop the app in React Native, Expo and TypeScript. The web application uses Next.js, while Supabase handles accounts and the database. Features that require direct platform integration are supported by custom native modules in Swift and Kotlin.

The product also includes integrations, settings sync and purchase handling. Developing Diplos lets me extend my mobile development experience and apply new technologies to a DIY project that I use myself.

## Working with AI and checking quality

I make extensive use of AI, supported by both existing and custom skills. The project includes skills for development, testing and release preparation. These are accompanied by regular checks for types, linting, formatting and unused code, along with verification before a release.

Testing covers three layers: logic and backend tests in Vitest, interface tests against the web preview in Playwright, and native end-to-end scenarios in Maestro on the iOS simulator and Android emulator. This lets me check both individual parts and the flows people follow through the app.

## Preparing for launch

The release process is a new area of learning for me: registering and configuring the app in the stores, completing business formalities, preparing privacy policies and going through Google and Apple review. Other people handled this part of my earlier commercial projects; here I am taking it on myself.

Diplos is currently in beta with several dozen testers. I am preparing it for release on the App Store and Google Play, while my own setup continues to serve me at my desk. The project is giving me experience in developing an app from scratch and taking it through the stages leading to release.
