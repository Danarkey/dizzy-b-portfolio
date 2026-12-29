# Dizzy B

Portfolio site at https://www.dizzyb.com. Plain HTML, no build step.

Pushing to `main` deploys to the live site through Vercel. Any other branch gets a preview link.

## Add a thumbnail

1. Put two images in `img/`, named after the YouTube video ID:
   - `ID.webp` at 1280 x 720
   - `ID-s.webp` at 720 x 405
2. In `index.html`, find `const work=[` and add a line: `["ID", "Video title", 0]`
   - The last number is the channel: 0 is MevLad VGC, 1 is The 0-2 Drop, 2 is Work in progress.
   - Add a view count after it if you want one shown when the thumbnail is opened, e.g. `["ID", "Video title", 0, "42K"]`
3. Commit and push.

The big thumbnail at the top is the first line in the list, and is also written into the HTML just under the intro line. Change both.
