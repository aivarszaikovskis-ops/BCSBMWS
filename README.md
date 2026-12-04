# Baltic Cooler Service Management System

A web app for the Culligan Baltics refurbishment centre in Ādaži. It covers demand, refurbishment, stock, working hours, KPIs and bonuses.

- `index.html` – the whole app in one file. GitHub Pages serves it as the website.
- `firestore.rules` – the Firestore security rules. Paste them in Firebase console › Firestore › Rules.
- `INSTRUKCIJA.md` – the full setup and user guide, in Latvian.

**Firebase:** `index.html` is permanently connected to the Firebase project `bcs-adazi` (Firestore in eur3, free Spark plan). The config in the file is not a secret: Firebase sign-in and the security rules protect the data.

**Data is not stored on GitHub.** GitHub only serves the page. All data is in your Firebase project, and people sign in with their own accounts.

## Publishing with GitHub Pages

1. Open the repository, then go to **Settings › Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose **Branch: main**, folder **/ (root)**, and press **Save**.
4. Under **Custom domain** the address is `bcms.azdigital.lv` (from the `CNAME` file). Tick **Enforce HTTPS**.
5. After 1–2 minutes the app is available at `https://bcms.azdigital.lv/`. The old address `https://aivarszaikovskis-ops.github.io/BCSBMWS/` redirects there.

To change the app, upload a new `index.html`. The site updates within a few minutes.
