# Capture

A Mac menu bar app for collecting screenshots and recordings.

![The Capture bar, with a folder to save into, a cursor switch, and image and video](images/bar.png)

Sometimes the part I want to keep is how a page arrives. Capture can record at an exact device viewport and reload the page as recording starts, so the entrance animation is there from the beginning. You can preview the clip, trim it and save it alongside other references from the same site.

![The trim window, with a test recording above the start and end handles](images/trim.png)

ScreenCaptureKit handles native screen capture. For full-page desktop and mobile screenshots, Capture opens the browser’s current URL in Playwright and clears the cookie banners and pop-ups it recognises. Sharp compresses the images, FFmpeg handles video, and the app files captures by app or website.

Built in Swift for macOS. Still in development.

The code is private. See my other projects on [my profile](https://github.com/MrJarrad).
