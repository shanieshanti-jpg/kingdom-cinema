# Kingdom Cinema — setup guide

## Files
- `index.html`: responsive movie catalogue and player.
- `movies.json`: catalogue data. Replace the sample entry with your own ImageKit URLs.

## 1. ImageKit
1. Create an ImageKit account and create folders `KingdomCinema/posters` and `KingdomCinema/movies`.
2. Upload each poster and MP4.
3. Copy the HTTPS delivery URL for each file.
4. Replace the sample `poster` and `video` values in `movies.json`.

Use MP4 files encoded with H.264 video and AAC audio for broad browser compatibility. Test every delivery URL in a browser. It should return/play the video rather than show an ImageKit dashboard page.

## 2. Add a movie
Add another object inside the JSON array. Every movie needs a unique `id`, `title`, `category`, `year`, `addedAt`, `featured`, `description`, `poster`, and `video`.

Example:
{
  "id": "my-movie-001",
  "title": "My Movie",
  "category": "African Drama",
  "year": 2026,
  "addedAt": "2026-12-19T09:00:00Z",
  "featured": false,
  "description": "A short synopsis.",
  "poster": "https://ik.imagekit.io/YOUR_ID/KingdomCinema/posters/my-movie.jpg",
  "video": "https://ik.imagekit.io/YOUR_ID/KingdomCinema/movies/my-movie.mp4"
}

Set `featured` to true for the title you want in the hero banner. Prefer one featured title.

## 3. Host the site with GitHub Pages
1. Create a GitHub repository named `kingdom-cinema`.
2. Upload `index.html` and `movies.json` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose `main` and `/ (root)`, then Save.
6. Wait for the published URL, normally `https://YOUR-USERNAME.github.io/kingdom-cinema/`.
7. Open the URL on your phone and test search, categories and playback.

Whenever you update `movies.json`, commit the new version to GitHub. The site fetches the catalogue again when visitors load it.

## 4. AppCreator24
1. Open your app in the AppCreator24 control panel.
2. Add a section whose type opens an external webpage / URL (the exact label can vary by editor version).
3. Name it `Kingdom Cinema`.
4. Paste the GitHub Pages URL.
5. Save and preview the app. If the editor requires it, regenerate and republish the app.
6. Test on an Android phone, including video playback and the back button.

If your AppCreator24 editor does not offer an external webpage/URL section, use its HTML/web section if available and set the hosted page URL there. Do not paste the full source into a short HTML field.

## Important limitations and notes
- Continue Watching is saved in browser local storage on the current device/browser. It does not sync between phones or app reinstalls.
- The catalogue and video URLs are public. Anyone who obtains a URL may access the video. Do not upload private or restricted videos.
- ImageKit free usage is limited. Check the current plan limits in your ImageKit dashboard before publishing many long videos or expecting high traffic.
- This starter is not DRM, login, payment, or download protection.
- Upload only videos, posters, music and artwork you own or have permission to distribute.
- Use HTTPS URLs. For reliable playback, use MP4 with H.264/AAC encoding.
