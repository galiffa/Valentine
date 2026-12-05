# Valentine Card Site

A playful, romantic one-page web card. It opens with a cheeky landing screen (the “No” button is shy), then reveals a love note, a few reasons, floating hearts, and a Valentine’s Day countdown.

Live site: https://galiffa.github.io/Valentine/

## Personalize

Everything meant for one person lives in the `CARD` block near the top of `index.html`:

- the landing line, the warning, and the button labels
- the Valentine’s Day note and the everyday note
- the reasons list
- the signature and the closing line

Edit that block and refresh. You do not need a build step.

Link previews (iMessage, Slack, and similar) do not run the page’s JavaScript, so the share title and description are also written in the `<title>` and meta tags in `<head>`. If you change `CARD.shareTitle` or `CARD.shareDescription`, update those tags to match. The preview picture is `og.png` (1200×630). Replace that file if the picture should show different words.

The countdown uses the visitor’s local time. February 14 is celebrated for the whole day; on February 15 it rolls forward to February 14 of the next year, including across New Year.

## Publish

Keep the files at the root of the default branch and turn on GitHub Pages. `index.html` is the whole site: HTML, CSS, and JavaScript, with no build.
