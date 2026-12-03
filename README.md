# mihira-ig-media

Public image host for Mihira's scheduled Instagram posts. The Instagram Graph API only
publishes images it can fetch from a public URL, so each post's JPEG slides live here at
`<post-folder>/<NN>.jpg` and are served from raw.githubusercontent.com.

The calendar and source PNGs live in the private Mihira repo
(`marketing/instagram/posts/`). `publish.py` is a copy of the publisher script.
