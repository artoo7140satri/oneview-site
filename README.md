# OneView

A small private, one-time video sharing page.

- Static frontend hosted on GitHub Pages.
- Video objects stay in a private Supabase Storage bucket.
- Maximum upload size: 50 MB (checked in the browser and verified against stored object metadata on the server).
- Watch links expire after 7 days.
- The first successful claim locks the link; playback receives a short-lived signed URL.
- No video files, admin passwords, service-role keys, or secret keys belong in this repository.

## Publish with GitHub Pages

In repository Settings → Pages, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.

After Pages finishes deploying:
- Admin page: https://artoo7140satri.github.io/oneview-site/
- Watch page: generated automatically for each upload.

The Supabase Edge Function must allow this exact Pages origin for CORS.
