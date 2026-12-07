# Best Zone Management

The app for the stock that Best Mobile and Mobile Zone give each other, and the money owed between them.
It is a single web app (PWA). It uses Firebase for login and the database, and it can be installed on a phone.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (English + हिंदी) |
| `firestore.rules` | Database security rules (paste into Firebase) |
| `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` | Install on phone and offline support |
| `firebase.json` | Only needed if you use the Firebase CLI |

## Setup (one time, about 15 minutes)

### 1. Create the Firebase project
1. Open https://console.firebase.google.com and click **Add project**. Name it, for example `best-zone-management`. Google Analytics is not needed.
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable → Save.**
3. **Build → Firestore Database → Create database.** Choose the location **asia-south1 (Mumbai)** and **Production mode**.
4. In Firestore, open the **Rules** tab. Delete everything there, paste the full contents of `firestore.rules`, and click **Publish**.
5. **Project settings (gear icon) → General → Your apps → Web (`</>`).** Register the app with any nickname. Hosting is not needed.
6. Firebase shows a `firebaseConfig` block. Copy its values.

### 2. Put the config into the app
Open `index.html`. Near the top you'll find `const FIREBASE_CONFIG = { ... }`. Replace each `PASTE...` value with the matching value from step 6.

(The Firebase web config is not a secret. The security rules protect the data.)

### 3. Publish on GitHub Pages
1. Create a new GitHub repository, for example `best-zone-management`.
2. Upload all the files from this folder into it (Add file → Upload files → Commit).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. After 1–2 minutes the app opens at `https://<your-github-username>.github.io/best-zone-management/`.
5. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain** → `<your-github-username>.github.io`.

### 4. First login
1. Open the app and press **New account**. Enter your name, email and password.
2. Firebase sends you a verification email. Click the link, come back to the app and press **I have verified**.
3. The **first verified account automatically becomes Admin.**
4. In **More → Team**, add your partner as **Admin**, then add Managers and Promoters. Each person first creates an account on the login screen.
5. In **More → Brands and models**, add your brands (Vivo, Samsung, Oppo…) and models.

## How the money works

- The shop that owns the stock gets only the **NLC**. The profit above NLC, the card charge and the DBD belong to the shop that sold the phone.
- For every sale: **balance = NLC − money that actually reached the stock owner.** That money is the finance disbursement in the owner's name (after DBD), plus the owner's QR or machine payments, plus cash handed to the owner.
- A positive balance means the seller pays the owner. A negative balance means the owner pays the seller back.
- Home shows the net line, for example "Mobile Zone has to pay Best Mobile ₹1,000". Settlements reduce it.

## Roles

| Role | Can do |
| --- | --- |
| Admin | Everything, including Team, settlements, brands, finance companies and backup |
| Manager | Shared stock and sales, plus the rights an Admin ticks: stock in, NLC, profit, return phones, edit/cancel sales, accounts, reports |
| Promoter | Sell, quick entry, and see all shared stock. Cannot see NLC or profit |

## Known limits

- NLC lives in a separate collection (`costs`), so Promoters cannot read it. Sale rates and payments are visible to every team member.
- Any team member can add a brand, model or finance company.
- IMEI scanning with the camera works in Chrome on Android. On iPhone, type the IMEI.
- The Firebase SDK is loaded from Google's CDN at version 13.4.0. If it ever fails to load, change `const V = "13.4.0"` near the bottom of `index.html` to another released version.
