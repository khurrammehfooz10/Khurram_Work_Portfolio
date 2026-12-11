# Khurram Mehfooz, portfolio

Static portfolio site for Khurram Mehfooz, an embedded software engineer in Islamabad.

The whole site is one file, `index.html`, with no build step and no dependencies. Fonts load from Google Fonts.

## Edit

Open `index.html` and change the text directly. Each project is one `<article class="case">` block inside a chapter. Its `data-tags` attribute lists the interface buttons that select it (`uart spi i2c adc pwm timer bluetooth wifi mqtt https ota gsm`).

## Preview locally

Open `index.html` in a browser.

## Deploy on Vercel

Import the GitHub repository in Vercel. Set the framework preset to "Other", leave the build command and output directory empty, and deploy. Vercel serves `index.html` from the repository root.

## Photos

Project photos live in `assets/` and are shown at the top of each project card. To add one, copy a compressed JPG (about 1400 px wide) into `assets/` and add a `<figure class="shot">` block inside the card's `<div class="shots">`, copying an existing one. Clicking a photo opens it full size.
