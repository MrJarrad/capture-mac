# Capture

A Mac menu bar app for collecting screenshots and recordings.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/capture-1.png">
  <img src="images/capture-1.webp" alt="Capture’s toolbar framing part of a web page at a set ratio, then taking the picture">
</picture>

Sometimes the part I want to keep is how a page arrives. Capture can record at an exact device viewport and reload the page as recording starts, so the entrance animation is there from the beginning. You can preview the clip, trim it and save it alongside other references from the same site.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/capture-4.png">
  <img src="images/capture-4.webp" alt="A screen recording being made, then trimmed" width="480">
</picture>

ScreenCaptureKit handles native screen capture. For full-page desktop and mobile screenshots, Capture opens the browser’s current URL in Playwright and clears the cookie banners and pop-ups it recognises. Sharp compresses the images, FFmpeg handles video, and the app files captures by app or website.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/capture-5.png">
  <img src="images/capture-5.webp" alt="Captures landing in a Finder folder, named after the site they came from">
</picture>

Built in Swift for macOS. Still in development.

The code is private. See my other projects on [my profile](https://github.com/MrJarrad).
