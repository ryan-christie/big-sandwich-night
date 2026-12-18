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
   # put your project ID in .firebaserc first
   firebase deploy --only firestore:rules
   ```
5. **Turn on GitHub Pages.** Repo > Settings > Pages > Source: Deploy from a branch > `main` / root.
6. **Authorize the domain.** Authentication > Settings > Authorized domains > Add `ryan-christie.github.io`. Without this, anonymous sign-in fails on the live site.
7. **Make yourself a host.** Open the live page. Copy the Device ID shown in the footer. In Firestore, create collection `admins` with a document whose ID is that value (add any field, e.g. `name: "Ryan"`). Reload, and you'll see remove buttons on everyone's claims. Repeat for each browser or device you host from.

## Testing locally

ES modules don't load from `file://`. Serve the folder instead:

```
npx serve .
```

`localhost` is an authorized domain by default.

## How permissions work

- Anyone with the link can read the list and add claims.
- Guests can remove only claims made from the same browser. Clearing site data or switching devices gives them a new anonymous ID.
- Hosts in `admins` can remove or restore anyone's claim.
- Claims can't be edited, only added or removed. Fields are length-limited and categories are fixed.

## Resetting for next year

Delete the `claims` collection in the Firestore console. The `admins` collection can stay.

## Optional hardening

The link is effectively the password. If it leaks and someone spams the list, turn on **App Check** with reCAPTCHA Enterprise (also free at this scale) and enforce it for Firestore.
