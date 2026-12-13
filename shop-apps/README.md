# Hawthorne shop apps: home screen launchers (Dec 13, 2026)

Two small pages, one for Kyal's Brief and one for the Shop Page. Each carries the app icon and opens
the Google web app right away. Save these to the home screen instead of the Google links.

## One-time setup (laptop, about 10 minutes)
1. Sign up at github.com with innotechcabinetdivision@gmail.com.
2. Click **+** (top right) > **New repository**. Name it `shop-apps`. Set it to **Public**. Click **Create repository**.
3. Click **uploading an existing file**. Unzip shop-apps.zip, then drag everything *inside* the shop-apps
   folder (apps.js, index.html, README.md and the brief and shop folders) onto the page. Click **Commit changes**.
4. Open **apps.js** > pencil icon. Paste the two web app links (Apps Script > Deploy > Manage deployments >
   copy the Web app URL that ends in /exec). Click **Commit changes**.
5. **Settings** > **Pages** > Branch: **main**, folder **/ (root)** > **Save**. Wait 1-2 minutes.
   Your launchers are now at:
   - https://YOUR-GITHUB-NAME.github.io/shop-apps/brief/
   - https://YOUR-GITHUB-NAME.github.io/shop-apps/shop/
   - https://YOUR-GITHUB-NAME.github.io/shop-apps/shop/?tv=1  (floor TV)

## Save to the home screen
- Android (Samsung Internet or Chrome): open the link > menu > **Add page to** / **Add to Home screen**.
- iPhone / iPad (Safari): open the link > Share > **Add to Home Screen**.
- Laptop (Chrome / Edge): open the link > install icon in the address bar, or menu > **Cast, save and share** > **Install page as app**.

## Good to know
- The page is public but holds no shop data. It only points to the Google web apps, which keep their own
  sign-in (Kyal's Brief: shop Google account only; Shop Page: name + PIN).
- If a web app link ever changes (new deployment), only apps.js needs the new link. Home screen icons keep working.
- On iPhone / iPad the app opens in Safari, so the Google sign-in stays the same as normal.
