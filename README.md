# Apex Ascender

**Where Authors, Stories & Readers Connect.**

Apex Ascender is a literary broadcasting platform bringing together live radio and video, author interviews, book discovery, podcasts/episodes, literary events, book clubs, a magazine and editorial desk — in one premium editorial experience.

## What's in this repository

- `index.html` — the complete public Apex Ascender website as a single self-contained file (HTML, CSS and JavaScript inlined). It can be opened directly in a browser or hosted on any static host, including GitHub Pages.
- `.nojekyll` — tells GitHub Pages to serve the site as-is.

## Sections

- Home, with a dropdown for Past Events, Our Team, Interviews, Magazine and Editorial
- Live Radio and Live Video
- Shows and Schedule
- Authors and Books
- Episodes / Podcasts
- Events and Book Clubs
- Literary News
- For Authors (book submission) and For Publishers
- Membership, About and Contact

## Notes

- The catalogue content (authors, books, shows, episodes, events, team profiles) is clearly labelled demo content, ready to be replaced with real content.
- This public version does not collect passwords or save submissions; forms let visitors copy, download or email their details.
- Live listening uses a demo player until a real HLS/Icecast stream URL is connected.

## Deploying with GitHub Pages

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then save.
4. GitHub will publish the site at `https://<username>.github.io/<repository>/`.
