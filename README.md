# Homepage for OAuth verification

These two files (`index.html`, `privacy.html`) fix the two Google verification
errors and give you a Privacy Policy URL that Meta also needs.

## Publish them
Push them to your GitHub Pages repo so they serve at:
- Home:    `https://karionnylius.github.io/Chess-Reels-Publisher/`
- Privacy: `https://karionnylius.github.io/Chess-Reels-Publisher/privacy.html`

```bash
# in your Chess-Reels-Publisher repo (Pages enabled on the main branch)
cp /path/to/docs/homepage/index.html   ./index.html
cp /path/to/docs/homepage/privacy.html ./privacy.html
git add index.html privacy.html && git commit -m "OAuth homepage + privacy" && git push
```

## Fix "app name does not match" (verification issue #2)
The page title/heading is **"Chess Reels Publisher"**. Set the **App name** in the
Google OAuth consent screen to the exact same text (rename it from "Chess"). Now
they match.

## Fix "home page is not registered to you" (verification issue #1)
Prove you own `karionnylius.github.io` in **Google Search Console**:

1. Go to <https://search.google.com/search-console> → **Add property** →
   **URL prefix** → enter `https://karionnylius.github.io/Chess-Reels-Publisher/`.
2. Choose the **HTML tag** method → copy the
   `<meta name="google-site-verification" content="...">` tag.
3. Paste it into `index.html` where the comment marks it, commit + push, wait a
   minute for Pages to redeploy, then click **Verify** in Search Console.
4. Back in Google Cloud → Branding, set the **Home page** to the URL above and the
   **Privacy Policy** to the `privacy.html` URL, then re-request verification.
