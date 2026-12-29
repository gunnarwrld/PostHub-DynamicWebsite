# PostHub

A static single-page blog demo in HTML, CSS and vanilla JavaScript. It reads posts, comments and users from the public DummyJSON API. It is not a real community site: nothing is stored on a server of its own, and the contact form sends nothing.

Live demo: https://post-hub-dynamic-website.vercel.app

## Highlights

- **Hash views.** Home, Posts, Contact, post detail and a profile section are toggled in `script.js`. The URL hash selects the first view on load.
- **Paged posts.** The Posts view loads 10 posts at a time from `https://dummyjson.com/posts?limit=10&skip=...` and shows Load More until `skip` reaches `total`.
- **Post detail and comments.** A title click loads `https://dummyjson.com/posts/{id}` and `https://dummyjson.com/comments/post/{id}`.
- **User cache.** `fetchUser` stores DummyJSON users in `appData.users` and reuses them. Author clicks open a modal with profile fields from that user.
- **Contact form is UI-only.** Submit is prevented, the form resets, and a success line shows for 5 seconds. No request is sent.
- **Profile modal.** Escape and a click outside the modal close it. Interactive controls keep a minimum 44px touch target.

## Architecture

```text
index.html + style.css
        |
    script.js  (appData, hash views, DOM helpers)
        |
    DummyJSON  (posts, comments, users)
```

Files: `index.html`, `style.css`, `script.js`. There is no build step and no `package.json`.

## Quick start

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. The page needs network access to `dummyjson.com`.

## Limits

- Finished learning project (October 2025), not maintained.
- Demo data only. Posts, comments and user profiles come from DummyJSON.
- `viewUserProfile` and the `#profile` section exist, but nothing in the UI calls `viewUserProfile`. Author clicks open the modal instead. `#profile-back-btn` has no click handler.
- The contact success text says the message was sent. The script does not send it.
- No search, login, or posting of new content.

## License

No licence file yet.
