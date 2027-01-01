# TrackBody website

Home, support, privacy policy and Impressum for the TrackBody app by Dacksy Labs. Plain HTML and CSS: no build step, scripts, cookies, analytics or external fonts. The privacy policy says so, so keep it that way or change the policy first.

[Visit the website](https://trackbody.dacksylabs.com/)

- GitHub Pages serves the root of `main`, so a push publishes the site. `CNAME` holds the custom domain.
- When the app or the site handles data differently, update `privacy/index.html` and its effective date first.
- Company details must match the Impressum on dacksylabs.com.
- The screenshot shows made-up measurements.
- Support, Privacy and Impressum stay out of search and AI use through their `robots` tag and `robots.txt`. New pages of this kind need both.
- The link preview image (`assets/link-preview-<hash>.png`) is made in the app repo, in `Design/LinkPreview`. A new picture gets a new file name, so update `og:image` on all four pages.
