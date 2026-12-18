# Big Sandwich Night

A shared sign-up sheet for Big Sandwich Night. Guests open the link, type their name, and claim the meats, cheeses, condiments, toppings and bread they're bringing. They can also add things that aren't on the list. The sandwich board up top shows how close each classic is to being buildable.

- **Hosting:** GitHub Pages (static, free)
- **Data:** Cloud Firestore on the Firebase Spark (free) plan
- **Sign-in:** Firebase anonymous auth, so guests never create an account

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app. Item list and sandwich recipes live in the `CATS` and `SANDS` arrays near the top of the script. |
| `firebase-config.js` | Your Firebase web app config. Not secret, safe to commit. |
| `firestore.rules` | Who can read, add and delete claims. |
| `firebase.json`, `.firebaserc` | Lets the Firebase CLI deploy the rules. |

## One-time setup

1. **Register a web app.** Firebase console > Project settings > General > Your apps > Add app > Web. Skip Firebase Hosting. Copy the config object into `firebase-config.js`.
2. **Create the database.** Build > Firestore Database > Create database. Pick a US location (e.g. `us-central1`, which can't be changed later) and start in **production mode**.
3. **Turn on anonymous sign-in.** Build > Authentication > Get started > Sign-in method > Anonymous > Enable.
4. **Deploy the security rules.** Either paste `firestore.rules` into Firestore > Rules and click Publish, or use the CLI:
   ```
   npm install -g firebase-tools
   firebase login
   firebase deploy --only firestore:rules
   ```
5. **Turn on GitHub Pages.** Repo > Settings > Pages > Source: Deploy from a branch > `main` / root.
6. **Authorize the domain.** Authentication > Settings > Authorized domains > Add `ryan-christie.github.io`. Without this, anonymous sign-in fails on the live site.
7. **Make yourself a host.** Open the live page. Copy the Device ID shown in the footer. In Firestore, create collection `admins` with a document whose ID is that value (add any field, e.g. `name: "Ryan"`). Reload, and you'll see remove buttons on everyone's claims. Repeat for each browser or device you host from.

## Creating an event

Each Big Sandwich Night is its own event with its own sign-up list. The page won't show a list without a valid event link.

1. Firestore > Start collection (or open the existing one) > `events`.
2. Click **Auto-ID** for the document ID. The ID is the code in the share link, so a random one keeps strangers from guessing it.
3. Add a field `description` (string), e.g. `Saturday, January 17 · 6 pm`. It shows under the title.
4. Share `https://ryan-christie.github.io/big-sandwich-night/?event=<document ID>`.

Claims for that event live in `events/<id>/claims`.

## Testing locally

ES modules don't load from `file://`. Serve the folder instead:

```
npx serve .
```

`localhost` is an authorized domain by default.

## How permissions work

- Anyone with an event link can read that event's list and add claims. Without a valid `?event=` the page shows a "Which sandwich night?" message instead.
- Event IDs can't be listed or guessed from the page, and only you can create events (from the console).
- Guests can remove only claims made from the same browser. Clearing site data or switching devices gives them a new anonymous ID.
- Hosts in `admins` can remove or restore anyone's claim.
- Claims can't be edited, only added or removed. Fields are length-limited and categories are fixed.

## Next year

Create a new event and share its link. Old events and their claims can stay as a record, or delete them in the console. The `admins` collection carries over.

## Optional hardening

The link is effectively the password. If it leaks and someone spams the list, turn on **App Check** with reCAPTCHA Enterprise (also free at this scale) and enforce it for Firestore.
