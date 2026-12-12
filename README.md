# Design Resource Hub — Diploma in Graphic Design

A phone-friendly resource hub for students: **23 topics · 252 checked links** (videos, Tamil tutorials, official Adobe guides, books, tools, practice games), each topic with short "Quick knowledge" notes.
Prepared by S.Husnih Farij (SLTS).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (works offline too) |
| `data.json` | **All content** (topics, knowledge, links). Edits are saved here |
| `sw.js`, `manifest.webmanifest`, `icon*` | Lets students install the app on their phone and use it offline |

---

## 1. Publish on GitHub Pages (recommended · free)

1. Create a free account at <https://github.com> and click **New repository**. Name it `design-hub` and set it to **Public**.
2. On the repo page, choose **Add file → Upload files**. Drag **all the files in this folder** in (including `.nojekyll`), then click **Commit**.
3. Open **Settings → Pages**. Under **Branch**, choose `main` / `(root)` and click **Save**.
4. After 1–2 minutes your link is ready: `https://YOUR-USERNAME.github.io/design-hub/`. Share it in the WhatsApp group.

> Tip: students open the link in Chrome, then tap **⋮ → Add to Home screen** to use it like an app.

## 2. Edit for everyone (Teacher mode)

**One-time setup: create a token**

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Fill it in:
   - **Repository access:** *Only select repositories* → `design-hub`
   - **Permissions → Contents:** *Read and write*
   - **Expiration:** e.g. 1 year
3. Click **Generate** and copy the token (it starts with `github_pat_…`).

**Editing**

1. Open the site and tap **⋮ → 🔐 Teacher mode**. Owner and repository are filled in automatically on github.io; paste the token and tap **Start editing**.
2. In editing mode you can:
   - tap **✎** on any link to change, move, reorder or delete it;
   - use **＋ Add link** inside a topic;
   - use **✎ Edit topic** to change the title, Tamil line, knowledge points or tip;
   - use **＋ Add topic** or **＋ Add section** on the home page.
3. Changes are kept as a draft on your phone until you tap **⬆ Publish to everyone**. That saves `data.json` to GitHub, and every student sees the update within 1–2 minutes.
4. Every publish is a GitHub commit. If something goes wrong, the repo's **History** lets you restore any older version.

> Keep the token private. It is stored only on the device where you typed it, and **⋮ → Teacher mode → Forget token** removes it. Share it only with co-teachers.

## 3. Netlify (alternative)

- **Linked to GitHub (best):** In Netlify, choose **Add new site → Import from Git** and pick the `design-hub` repo. Teacher-mode publishing works exactly the same, and Netlify redeploys automatically.
- **Drag & drop (Netlify Drop):** Drag this folder onto <https://app.netlify.com/drop>. Here Teacher mode can't save directly: edit, tap **⬇ data.json**, then drag the folder (with the new `data.json`) to Netlify again.

## 4. What students can do

- Browse topics, read **Quick knowledge**, and filter resources: Videos / தமிழ் / Guides / Books / Tools.
- **★ Save** any resource, and add their own links in **My Links** (Drive files, new tutorials…).
- **Backup / Restore** their saved items as a small JSON file (e.g. when changing phones).
- Use **search** across topics, knowledge points and links.
- **Share** a topic link into the group.
- Turn on **dark mode** and a **data saver** (hides video thumbnails).

## 5. Storage

Only links and text are stored — `data.json` is about 65 KB, so there is no server cost. All videos and files stay on YouTube, Google Drive and so on.
