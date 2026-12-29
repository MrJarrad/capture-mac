# Capture

A Mac menu bar app for capturing websites and interactions.

![The Capture bar, with a folder to save into, a cursor switch, and image and video](images/bar.png)

Sometimes the part I want to keep is how a page arrives. Capture can reload the page as recording starts, so it catches the entrance animation at the viewport size I’m studying. It can also take full-page desktop and mobile screenshots from the open browser page, or capture a region, window or screen on the Mac. Recordings can be trimmed before saving, and captures are filed by app or website.

![The trim window, with a test recording above the start and end handles](images/trim.png)

The app is built with Swift and uses ScreenCaptureKit, which can only see what’s on the screen. Full-page screenshots go through a small helper on the Mac that opens the page in a separate browser with Playwright, and clears the cookie banners and sign-up pop-ups it recognises first. For recordings, the page is loaded once beforehand so its images and fonts are ready and the entrance plays at its real speed. Sharp compresses the images and FFmpeg the video. Still in development.

The code is private. See my other tools on [my profile](https://github.com/MrJarrad).
