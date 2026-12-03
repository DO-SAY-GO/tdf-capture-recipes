# TDF capture recipes

TDF (Tree Document Format) keeps web pages in portable `.tdf` archives for local replay. Tree Grower captures them for $60 every two years, with a free 30-day trial for one computer and no card required; Tree Player opens them for free. [Try or buy Tree Grower](https://trees.dosaygo.com/go/gh-tdf-capture-recipes-readme?to=buy).

## Get ready

Install Tree Grower and Tree Player from the [TDF downloads](https://trees.dosaygo.com/downloads.html). Activate Grower, then run these commands in a terminal with `tree-grower` on your PATH. Replace example URLs and filenames with your own. Use pages you are authorized to access.

Each command writes an archive on your machine. If the output file already exists, Grower adds to it; capturing a URL already in the current ring starts a new ring so both versions are kept. Use a new filename for a separate archive.

## 1. Keep pricing or terms from the day you agreed

```sh
tree-grower capture --headless 'https://example.com/pricing' 'https://example.com/terms' -o vendor-agreement.tdf
```

Replace both URLs with the vendor's actual pages. Record the agreement date and relevant plan alongside the archive. Open the archive in Player and check that the prices, terms and any relevant conditions are visible.

For a real comparison, DOSAYGO captured Bitwarden Premium and Stardew Valley pages on November 28 and 30, 2026. The replayed Bitwarden price was $1.65 per month, billed annually at $19.80; Stardew Valley was $14.99. Both were unchanged between captures. Prices depend on time and location.

## 2. Keep comments and content loaded by scrolling

```sh
tree-grower capture 'https://example.com/article' -o article-with-comments.tdf --keep-open
```

In the capture browser, scroll through the article and comments and open the sections you need. When they have loaded, return to the terminal and press Ctrl-C to save. Grower records what the browser receives: content you never load is not captured. Open the result in Player and check the sections you need.

## 3. Take documentation offline

```sh
tree-grower capture --headless 'https://example.com/docs/getting-started' 'https://example.com/docs/reference' -o team-docs.tdf
```

Replace the URLs with the specific documentation pages your team needs. List each page you want; this command does not promise to crawl the whole site. Open the archive in Player and check the needed pages and resources before relying on it offline.

## 4. Keep a page for a chargeback or supplier dispute

```sh
tree-grower capture --headless 'https://example.com/order' -o dispute-record.tdf
```

Replace the URL with the relevant page. If it requires sign-in or interaction, open Grower and capture the page in its browser instead. Record the date, order details and what the page shows in your own notes. Review the replay for the relevant details; a capture is a record, not a guarantee of a dispute outcome.

## 5. Hand a capture to someone else

Create an archive with one of the recipes above. Open it in Tree Player and check it first, including for account data or session information you did not intend to share. Send the `.tdf` file through a channel appropriate for its contents. The recipient can install the [free Tree Player](https://trees.dosaygo.com/downloads.html), open the file and browse its captured pages locally; they do not need Grower to read it.

Captured pages can include private information. Check an archive before sharing it, and keep third-party content out of public repositories unless you have the right to publish it.

See the [TDF repository](https://github.com/DO-SAY-GO/tdf) for installation, licensing and the format's background.
