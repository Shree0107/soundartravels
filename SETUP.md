# Soundar Travels website: setup guide

This guide takes you from "I have a file on my computer" to "the website is online with its own address". It assumes you have never done this before. Follow the steps in order. Every command is written exactly as you should type it.

The commands are for **Windows** (you are on Windows 11). Type them in **PowerShell**:
press the `Windows` key, type `PowerShell`, and press `Enter`.

---

## What's in this folder

```
soundartravels/
├── index.html          ← the whole website (design, text, animations, form)
├── images/
│   ├── logo.png        ← the agency's logo (blue, used in the top bar)
│   └── logo-footer.png ← white version (intro, phone menu, footer)
└── SETUP.md            ← this guide
```

There is nothing to install or build. The fonts, photos and animation libraries load from the internet when someone opens the page.

> ⚠️ **Always keep `index.html` and the `images` folder together.** If you upload only `index.html`, the logo won't show.

---

## Step 1: Look at the site on your computer

**Quickest way:** open the folder `C:\Users\Shree\Desktop\soundartravels` in File Explorer and double-click `index.html`. It opens in your browser.

**Better way (behaves like a real website):** run a small local web server.

1. Open PowerShell and go to the project folder:

   ```powershell
   cd $HOME\Desktop\soundartravels
   ```

2. Check whether Python is installed:

   ```powershell
   python --version
   ```

   If you see something like `Python 3.12.x`, go to step 3.
   If you get an error, install Python, then close and reopen PowerShell:

   ```powershell
   winget install --id Python.Python.3.12 -e
   ```

3. Start the server:

   ```powershell
   python -m http.server 8000
   ```

4. Open your browser at **http://localhost:8000**

5. To stop the server, click in the PowerShell window and press `Ctrl + C`.

> **Tip: the intro animation only plays once per browser tab.** To see it again, open the page in a new tab or a private window (`Ctrl + Shift + N` in Chrome or Edge).

### Things to try

| What | How |
|---|---|
| Switch language | Click **FR / EN** in the top bar (or in the menu on a phone). |
| Open a specific language | `http://localhost:8000/?lang=en` or `?lang=fr` |
| Phone view | Press `F12`, then `Ctrl + Shift + M`, then pick a phone size at the top. |
| Test the form | Fill it in and click **Send**. Your email app opens with the message already written. |
| "Book" button on the ticket | Fills in the form with Chennai and the offer dates. |

---

## Step 2: Install a code editor (to change text easily)

You can edit `index.html` in Notepad, but **Visual Studio Code** is much easier because it colours the code and lets you search.

```powershell
winget install --id Microsoft.VisualStudioCode -e
```

Then open the project in it:

```powershell
cd $HOME\Desktop\soundartravels
code .
```

Use `Ctrl + F` to find text in the file, and `Ctrl + S` to save.

---

## Step 3: Check the settings before publishing (important)

Open `index.html` and press `Ctrl + F`. Search for `const CONFIG`. You will find this near the bottom of the file:

```js
const CONFIG = {
  WHATSAPP_NUMBER: '33142053187',
  PHONE: '+33142053187',
  EMAIL: 'soundar.travels@wanadoo.fr',
  OFFER: { dest: 'chennai', outMonth: 12, outDay: 19, backMonth: 1, backDay: 3 },
  SMOOTH_SCROLL: false
};
```

### 3a. WhatsApp number ⚠️

Right now this is the agency's **landline** (01 42 05 31 87). Ask the owner which number actually has WhatsApp. If it is a mobile, for example `06 12 34 56 78`:

1. Remove the first `0`, which gives `612345678`
2. Put `33` (France's country code) in front, which gives `33612345678`
3. Use digits only, with no spaces and no `+`:

```js
  WHATSAPP_NUMBER: '33612345678',
```

Every WhatsApp button on the site (contact section, footer, the floating bar on phones) uses this one value.

### 3b. When the offer changes

The current offer (Paris → Chennai, €1,100, 19/12 → 03/01) appears in a few places. Search the file (`Ctrl + F`) for each of these and update them:

- `1100`: price in the structured data at the top of the file
- `1\u00a0100\u00a0€` and `€1,100`: price in French and English (the `\u00a0` codes are non-breaking spaces; keep them)
- `19 déc.` / `19 Dec` and `03 janv.` / `03 Jan`: dates on the ticket
- `19/12` and `03/01`: dates in the Chennai card text (FR and EN)
- `OFFER:` in `CONFIG`: the dates the form fills in automatically
- `"ticket.type"`: the airline shown on the ticket (currently `Air India`), plus the airline in `"dest.chennaiKicker"` and `"dest.chennaiText"` (FR and EN)
- `"ticket.who"`: "Adulte ou enfant" / "Adult or child". Change it if children get a different price.

### 3c. Smooth scrolling (leave it off)

`SMOOTH_SCROLL: false` keeps the browser's normal scrolling, which is the fastest and smoothest option on phones and most laptops. Setting it to `true` adds a "floaty" scrolling effect on computers with a mouse. In tests it caused stutter, so only switch it on if the owner specifically wants that effect.

### 3d. Pondicherry phone number

The Pondicherry office's phone number is unreadable on the old website, so it isn't on the new page yet. Once the owner confirms it, search for `64 Subbiah Salai` and add it on a new line under the address.

---

## Step 4: How to change any text (French or English)

All the text is in one place: search for `const I18N`. It looks like this:

```js
const I18N = {
  fr: {
    "hero.cta1": "Obtenir mon devis gratuit",
    ...
  },
  en: {
    "hero.cta1": "Get my free quote",
    ...
  }
};
```

To change a sentence:

1. Search for the current wording (for example `Obtenir mon devis`).
2. Change the text **between the quotes**.
3. Change the same key in the other language too (search for the key, for example `"hero.cta1"`).
4. Save, then refresh the browser (`Ctrl + F5`).

Rules to avoid breaking anything:
- Keep the `"` quotes and the `,` at the end of each line.
- If your text needs a double quote, use « » or ' instead.
- Leave tags like `<em>` and `<strong>` in place. They create the italic and bold styling.

---

## Step 5: Change the photos (optional)

The photos come from Unsplash (free to use). Search for `images.unsplash.com` to find them. Each photo appears several times (`src` and `srcset`), so replace **all** occurrences of the same ID.

To use the agency's own photos:

1. Create a folder named `images` next to `index.html`.
2. Put the photo in it, for example `images/chennai.jpg`. Resize it to about 1200 px wide first so the site stays fast.
3. Replace the `src="https://images.unsplash.com/..."` value with `src="images/chennai.jpg"` and delete the `srcset="..."` attribute on that image.

If a photo ever fails to load, the site automatically shows an elegant patterned background with the city name, so nothing looks broken.

---

## Step 6: Replace the sample reviews with real Google reviews ⚠️

The three reviews on the page are **samples**, and the page clearly says so. Before going live:

1. Open the agency's Google Business profile and copy 3 real reviews (first name or initial only).
2. In `index.html`, search for `"rev.r1"` and replace the text in **both** `fr` and `en`. Do the same for `rev.r2`, `rev.r3` and the names `rev.n1`, `rev.n2`, `rev.n3`.
3. Remove the "Sample" labels and the notice:
   - Search for `class="notice"` and delete that whole `<p ...> ... </p>` block.
   - Search for `class="stamp"` and delete the three `<span class="stamp" ...>...</span>` lines.

---

## Step 7: Put the site online for free (Netlify, no commands needed)

This is the easiest option and is perfect for showing the demo to the owner.

1. Go to **https://app.netlify.com/drop**
2. Create a free account (you can sign up with email).
3. Drag the whole `soundartravels` folder onto the page.
4. After a few seconds you get a link like `https://random-name-123.netlify.app`. That is your live demo, so send it to the owner.
5. To rename it: **Site configuration → Change site name**, for example `soundar-travels-demo`.

**To update the site later:** open the site in Netlify, go to **Deploys**, and drag the folder onto the page again.

---

## Step 8 (alternative): Put the site online with GitHub Pages

Choose this if you want version history: every change is saved and you can go back.

### 8a. Install Git and create a GitHub account

```powershell
winget install --id Git.Git -e
```

Close PowerShell and reopen it, then check that Git works:

```powershell
git --version
```

Create a free account at **https://github.com/signup**.

Tell Git who you are. Use your own name and the email you used for GitHub:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 8b. Create the repository on GitHub

1. Go to **https://github.com/new**
2. Repository name: `soundartravels`
3. Leave everything else as it is, and do **not** tick "Add a README".
4. Click **Create repository**.

### 8c. Send your files to GitHub

Replace `YOUR-USERNAME` with your GitHub username:

```powershell
cd $HOME\Desktop\soundartravels
git init
git add index.html SETUP.md images
git commit -m "First version of the Soundar Travels website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/soundartravels.git
git push -u origin main
```

A browser window may open asking you to sign in to GitHub. Accept it.

### 8d. Turn on GitHub Pages

1. On GitHub, open your repository and go to **Settings → Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
3. Wait 1–2 minutes. Your site will be at:
   `https://YOUR-USERNAME.github.io/soundartravels/`

### 8e. Update the site later

After editing `index.html`:

```powershell
cd $HOME\Desktop\soundartravels
git add index.html
git commit -m "Update the offer"
git push
```

The live site updates within a minute or two.

---

## Step 9: Use a real domain name (e.g. soundartravels.fr)

1. Buy a domain from a registrar such as OVHcloud, Gandi or IONOS (about €10/year for a `.fr`).
2. Connect it:
   - **Netlify:** Site → **Domain management → Add a domain**, then follow the instructions. Netlify tells you exactly which DNS records to add at the registrar.
   - **GitHub Pages:** Settings → Pages → **Custom domain**, then follow GitHub's DNS instructions.
3. HTTPS (the padlock) is switched on automatically and for free on both services.

### Then update the address inside the page (SEO)

The file uses `https://example.com/` as a placeholder. Replace it everywhere with the real address:

1. In VS Code, press `Ctrl + H` (find and replace).
2. Find: `https://example.com/`
3. Replace with: `https://www.soundartravels.fr/` (your real domain, ending with `/`)
4. Click **Replace All**, then save.

Then re-upload the site (Step 7 or Step 8e).

---

## Step 10: Get found on Google

1. **Google Business Profile** (most important for a local agency): make sure the profile at https://business.google.com shows the same address, phone number and opening hours as the site, and add the website link.
2. **Google Search Console:** go to https://search.google.com/search-console, add your domain, and follow the verification steps. Google then starts indexing the site.
3. **Check the structured data:** paste your site address into https://search.google.com/test/rich-results. It should detect a **TravelAgency**.

---

## Step 11: Final checks before going live

- [ ] WhatsApp number confirmed with the owner (Step 3a)
- [ ] Offer, price and dates are current (Step 3b)
- [ ] Sample reviews replaced with real ones, and the "Sample" labels removed (Step 6)
- [ ] `https://example.com/` replaced with the real domain (Step 9)
- [ ] **Legal notice page ("Mentions légales")**: French law requires every business website to show the company name, legal form, SIRET/RCS number, registered address, publication director and the host's details. Agencies selling flights may also have to show their registration details. Ask the owner or their accountant for these, then add a short page or a footer section.
- [ ] **Privacy / cookies:** the site stores nothing itself (the form only opens the visitor's email app). The Google Map only loads when a visitor clicks **Afficher la carte**, so no Google cookies are set before that. Mention this in the privacy/legal page.
- [ ] Tested on a real phone: open the live link, tap **Call**, **WhatsApp** and **Free quote**.
- [ ] Performance check: in Chrome, press `F12` → **Lighthouse** tab → **Analyze page load**.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The page looks unstyled or the animations don't play | Check your internet connection. Fonts and animations load from the internet. The text is always readable, even offline. |
| The intro doesn't play | It plays once per tab. Open a new private window. It is also skipped for visitors who turned on "reduce motion" in their system settings. |
| The form does nothing when I click Send | The computer needs an email app (Outlook, Mail…) set as the default. On Windows: **Settings → Apps → Default apps → search "mailto"**. |
| `python` is not recognised | Close and reopen PowerShell after installing. If it still fails, run `py -m http.server 8000` instead. |
| `git push` asks for a password | Sign in through the browser window that opens. GitHub no longer accepts account passwords on the command line. |
| I broke something while editing | With GitHub: run `git checkout -- index.html` to undo all unsaved-to-Git changes. Without GitHub: keep a copy of `index.html` before each editing session. |
| The language doesn't change | Do a hard refresh with `Ctrl + F5`. The choice is remembered, so add `?lang=fr` to the address to force French. |
