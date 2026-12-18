# KV Hinoo Reads: setup guide

One-time setup takes about 30–40 minutes. Do it on a laptop or desktop, signed in to your school-purpose Gmail (the kvc… account) in the browser.

The folder contains three files:

- **index.html**: the whole website.
- **firestore.rules**: the security rules that decide who can read and write what.
- **SETUP.md**: this guide.

Until you complete step 4, the site runs in demo mode with sample posts that are saved only in your own browser.

---

## 1. Create the Firebase project

1. Go to **console.firebase.google.com** and sign in with the kvc… account.
2. Click **Create a project** and name it `kv-hinoo-reads`.
3. When it asks about Google Analytics, **turn it off**. The site must not track students.
4. Click **Create project**. It stays on the free Spark plan, and no card is asked for.

## 2. Create the database

1. In the left menu, open **Build → Firestore Database → Create database**.
2. Location: **asia-south1 (Mumbai)**. You cannot change this later.
3. Choose **Start in production mode** and click **Create**.
4. Open the **Rules** tab and delete everything in it.
5. Paste in the full contents of `firestore.rules` and click **Publish**.

## 3. Turn on Google sign-in for editors

1. Go to **Build → Authentication → Get started**.
2. Under **Sign-in method**, choose **Google**, switch it on, pick the kvc… address as the support email, and save.

Students never sign in. Only editors do.

## 4. Connect the website to Firebase

1. Click the gear icon, then **Project settings**.
2. Scroll to **Your apps** and click the **web icon (`</>`)**.
3. Name the app `KV Hinoo Reads`. Do **not** tick Firebase Hosting. Click **Register app**.
4. Firebase shows a code block with `firebaseConfig`. You need four values from it: `apiKey`, `authDomain`, `projectId` and `appId`.
5. Open `index.html` in a text editor (Notepad works) and find the **SETTINGS** block near the top of the script.
6. Paste the four values between the quotes:

```js
firebase: {
  apiKey: "AIza…",
  authDomain: "kv-hinoo-reads.firebaseapp.com",
  projectId: "kv-hinoo-reads",
  appId: "1:…:web:…"
},
```

7. Save the file.

The apiKey is meant to be in the web page. It only identifies the project. What protects the data is the rules from step 2.

## 5. Put the site online (Cloudflare Pages)

1. Go to **dash.cloudflare.com** and sign up with the same kvc… account.
2. Open **Workers & Pages → Create → Pages → Upload assets**.
3. Name the project `kvhinoo-reads`. This becomes the address **kvhinoo-reads.pages.dev**.
4. Upload a folder that contains `index.html`. The other two files can stay out.
5. Click **Deploy**.

If you prefer Netlify, which you have used before, drag the folder onto **app.netlify.com/drop**. It works the same way.

## 6. Allow sign-in on the new address

1. Back in Firebase, go to **Authentication → Settings → Authorized domains → Add domain**.
2. Add `kvhinoo-reads.pages.dev`, or your Netlify address if you used Netlify.

## 7. Make yourself the first editor

1. Open `https://kvhinoo-reads.pages.dev/#admin` and click **Sign in with Google**.
2. The page says **Not an editor yet** and shows a long ID. Click **Copy**.
3. In Firebase, open **Firestore Database → Data → Start collection**.
   - Collection ID: `admins`
   - Document ID: paste the copied ID
   - Add one field: `email` (string) with your address
4. Save, then reload the site. The Editors' desk opens.

To add a co-editor, ask them to sign in at `#admin` and send you their ID, then add another document to `admins` the same way. Do this for at least one colleague so the site does not depend on you alone.

## 8. Before launch

1. **Class codes tab:** check the sections list (6A … 12C), correct it to match your school, and click **Make codes**. Use **Copy all**, then send each class teacher only their own section's code.
2. **Weekly picks tab:** set the first challenge and the book of the week.
3. **Test it yourself:** go to **Share your reading**, post a review with one of the codes, approve it at the Editors' desk, and check that it appears on the home shelf and in the league.
4. Make a QR code for the site address (Canva has a QR generator) and print it for the classroom posters.

## Running it day to day

- **Approving posts:** open the **Waiting for approval** tab, read each post, then approve or reject it. Points go to the house when you approve. The **Approve all "started a book"** button clears those posts in one click.
- **Every week:** change the challenge in **Weekly picks**, and download the reading log from **Records and certificates** as a backup.
- **End of campaign (15 Dec):**
  - Download the **readers list** and sort it by "Books finished" to decide who gets certificates. Your certificate generator can take this name list.
  - Download the **reading log**, which is your campaign record for the Regional Office. Pick the best reviews from it for HQ's Foundation Day compilation.
- **If a class code leaks:** delete it in **Class codes**, make a new one for that section, and tell only the class teacher.

## Changing the site later

- House colours, points per post, moods and languages are all in the **SETTINGS** block in `index.html`.
- If a house is ever renamed, change it in **two places**: the SETTINGS block, and the `house in [...]` line in `firestore.rules`, which you then publish again.
- To update the live site, edit `index.html` and upload the folder again. In Cloudflare, open the project and choose **Create deployment**.

## Free-plan limits

| | Daily or total limit | What it means for KV Hinoo |
|---|---|---|
| Firestore reads | 50,000 a day | A home page visit uses about 30, so roughly 1,500 visits a day |
| Firestore writes | 20,000 a day | Each post and each approval is a few writes, far below the limit |
| Stored data | 1 GiB | Text reviews are tiny, so there is room for several hundred thousand |
| Cloudflare Pages bandwidth | Unlimited | |

If a daily limit is ever reached, the site stops loading posts until midnight (US Pacific time, about 1:30 pm IST). You are never charged, because the Spark plan has no card attached.
