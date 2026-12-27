# மௌனத்துளி — GitHub Pages website

Responsive Tamil literary website starter. Your existing Blogger site remains separate and linked from this website.

## Publish free with GitHub Pages
1. Sign in at https://github.com/ and create a **public** repository named `maunathuli`.
2. Open the repository → **Add file → Upload files**.
3. Upload the files in this folder (not the enclosing folder), then commit to `main`.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. After publishing, the project site URL will look like `https://YOUR-USERNAME.github.io/maunathuli/`.

GitHub Free Pages requires a public repository; published pages are public. Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Add posts
Edit `posts.js` and add entries to `window.MAUNATHULI_POSTS`:

```js
window.MAUNATHULI_POSTS = [
 { title: "உங்கள் கவிதைத் தலைப்பு", category: "கவிதைகள்", date: "2026-12-27", excerpt: "சிறிய அறிமுகம்...", body: "முழு கவிதை...", url: "" }
];
```

Categories: `கவிதைகள்`, `காதல்`, `நினைவுகள்`, `வாழ்க்கை`. Set `url` to a public Blogger post URL to link to the original.

## Existing Blogger content
Your old blog is not deleted or changed. In Blogger, use **Settings → Manage blog → Back up content** to export an XML copy and keep it safe. Send that XML here and I can help prepare a post catalogue for this new site. Comments and Blogger-specific features do not automatically transfer to this static website.

GitHub Pages is static hosting; it does not include a built-in comments database or server-side posting system.
