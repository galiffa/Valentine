# Valentine Card Site

A playful, romantic one-page web card. It opens with a cheeky landing screen (the "No" button is shy), then reveals a love note. The whole card is a single `index.html` file with no build step.

Live site: https://galiffa.github.io/Valentine/

## Features

- Opening screen with a "No" button that runs away
- A special note on Valentine's Day and a different note on every other day
- Rotating list of reasons and floating hearts
- Countdown to the next Valentine's Day
- Custom link preview when the card is shared

## Requirements

- Git
- A web browser
- Python 3 (optional, to run a local web server)

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/galiffa/Valentine.git
   cd Valentine
   ```

2. Start a local web server:

   ```bash
   python3 -m http.server 8000
   ```

   On Windows, use `py -m http.server 8000` if `python3` is not available.

3. Open http://localhost:8000.
4. Press `Ctrl+C` in the terminal to stop the server.

You can also double-click `index.html` to open the card directly. The fonts load from Google Fonts when you are online; otherwise the page uses fallback fonts.

## Personalize

1. Open `index.html` and find `const CARD = {` inside `<head>`.
2. Edit the text between the quotes. Keep the quotes and commas as they are.

   | Field | Description |
   | --- | --- |
   | `documentTitle` | Browser tab title |
   | `shareTitle`, `shareDescription` | Title and description for link previews |
   | `intro` | Opening question (`title`), warning (`subtitle`), note at the bottom (`footnote`), and the two button labels (`yesLabel`, `noLabel`) |
   | `valentine` | Note shown on February 14: `headline`, `subtitle`, and `message` |
   | `everyday` | Note shown on all other days, with the same fields |
   | `reasons` | List of reasons that rotate on the card |
   | `signature` | Signature at the end of the note |
   | `footer` | Closing line |
   | `countdownToday` | Countdown text on February 14 |
   | `countdownUpcoming` | Countdown text on other days. `{year}` is replaced with the target year |

3. Change every occurrence of the recipient's name and the sender's name inside `CARD`, including in `shareTitle`, `shareDescription`, and `signature`.
4. Update the link preview. If you changed `shareTitle` or `shareDescription`, update the matching tags above `CARD`: `description`, `og:title`, `og:description`, `og:image:alt`, `twitter:title`, `twitter:description`, and `twitter:image:alt`. The `<title>` tag is the default browser title.
5. Replace `og.png` if the preview picture should show different words. Use a 1200×630 PNG with the same filename.
6. Save the file and refresh the browser.

The countdown uses the visitor's local time. February 14 is celebrated for the whole day; on February 15 it rolls forward to February 14 of the next year, including across New Year.

## Publish

The card is already published from the `master` branch.

1. Check your changes locally.
2. Commit and push from the repository folder:

   ```bash
   git add index.html
   git commit -m "Update Valentine card"
   git push origin master
   ```

   Add `og.png` or any other changed file to `git add` if you replaced it.

3. Wait a minute or two for GitHub Pages, then refresh the live site.

To publish your own copy:

1. Fork this repository, or push the files to the root of a new public GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your default branch and **/(root)**, then click **Save**.
5. Open the URL shown on the Pages settings page once deployment finishes.
6. In the copy's `index.html`, replace the existing site URL in `canonical`, `og:url`, `og:image`, `og:image:secure_url`, and `twitter:image` with the new URL, then commit and push.

## Project structure

```text
Valentine/
├── index.html            The entire card: content, styles, and scripts
├── og.png                Link-preview image (1200×630)
├── favicon.svg           Browser icon
├── favicon.ico           Fallback browser icon
├── apple-touch-icon.png  Home screen icon (180×180)
└── README.md
```
