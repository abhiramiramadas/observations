# observations

A tiny personal site for blogs, observations, side quests and things that probably did not need a custom television interface.

The site is deliberately simple: plain HTML, CSS and JavaScript, with a little Firebase behind the editor so new notes can be published without rebuilding the whole thing.

## latest tape

**[No.015 · Genius isn't goodness](https://abbyobservations.netlify.app/genius-isnt-goodness.html)** · 24 Dec 2026 · People

> It's strange how learning about the private lives of people we admire can change how we see them. Rabindranath Tagore was a literary genius, but brilliance with words is not the same as moral brilliance. In 1883, at 22, he married Mrinalini Devi, who was around ten years old. "Those were different times" explains it. It doesn't put it beyond question.
>
> You can love someone's work without admiring their character. Being exceptionally talented at something doesn't make someone an exceptionally good person.

[Read the whole tape →](https://abbyobservations.netlify.app/genius-isnt-goodness.html) · [Play all tapes on the TV →](https://abbyobservations.netlify.app/)

## what is here

- **Blogs** for longer notes
- **Observations** stored as cassette tapes and read on a retro TV
- **About, work, playground and experience** sections
- A browser-based editor for the site content
- Local drafts through `localStorage`
- Firebase publishing for the owner account
- Netlify-ready static hosting

## files

```text
.
├── index.html          # main site
├── Observations.html   # matching standalone copy
├── netlify.toml        # Netlify publish settings
└── README.md           # this note
```

## run it

There is no build step or package install.

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## edit the site

Open the site with the `edit` query parameter:

```text
http://localhost:8000/?edit
```

From the editor you can update the profile, blogs, tapes and projects.

- **Save locally** stores a draft in this browser.
- **Download HTML** creates a shareable static copy.
- **Publish online** signs in with Google and writes the content to Firebase.
- **Reset draft** removes the browser-saved draft and restores the original content.

Only the configured owner email is allowed to publish.

## publish with Firebase

The Firebase web configuration lives near the top of the script in both HTML files. Firebase Authentication and Firestore must be configured for the project, and the owner email must match `FIREBASE_ADMIN_EMAIL`.

If the browser blocks the sign-in popup, the editor falls back to redirect authentication and continues publishing when the page returns.

## deploy with Netlify

`netlify.toml` already points Netlify at the current directory:

```toml
[build]
  publish = "."
```

Deploy the folder as a static site. No build command is required.

## small note

`index.html` and `Observations.html` intentionally contain the same site so either file can be used as a standalone copy. Keep their editor logic in sync when making code changes.


## Security

The Firebase config in `Observations.html` is public by design. The page only checks the signed-in email in the browser, which anyone can bypass, so [`firestore.rules`](firestore.rules) enforces it on Firebase's side: everyone can read `sites/observations`, and only the owner's verified Google account can write it. Publish it in the Firebase console (Firestore Database → Rules → paste → Publish) or with `firebase deploy --only firestore:rules`.

## What I learned

**A website can have a hidden editor mode.** Adding `?edit` to the address opens an editor in the page itself. Drafts save to localStorage, and publishing writes to Firebase, allowed only for my account. No rebuild needed to post a note.

More on [View Source](https://abhiramiramadas.github.io/view-source/projects/observations.html), where I explain the tech behind my projects in plain words.
