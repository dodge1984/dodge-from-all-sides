# Dodge From All Sides

A free browser bullet-hell survival game. 40 stages, 10 minutes, one goal: survive.

This folder is a complete website. It has no build step, no external libraries, no external fonts and no server code, so it can be published for free on GitHub Pages.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The start page: game name, one-line pitch, a language menu (top right) and the PLAY NOW button, which opens `game.html`. |
| `game.html` | The game itself. Everything (code, styles, fonts, sound) is inside this one file. |
| `README.md` | This guide. |

All links between the pages are relative (`./game.html`), so the site works both at `https://USERNAME.github.io/` and at a project address such as `https://USERNAME.github.io/REPOSITORY/`.

## Publish on GitHub Pages (step by step)

You need a free GitHub account. Sign up at https://github.com if you do not have one.

### 1. Create a repository

1. Log in to GitHub.
2. Click the **+** icon at the top right, then **New repository**.
3. Repository name: for example `dodge-from-all-sides`. This name becomes part of your web address.
4. Choose **Public** (GitHub Pages on a free account needs a public repository).
5. Leave the other options as they are. Do not add a README (you already have one).
6. Click **Create repository**.

### 2. Upload the files

1. On the new empty repository page, click **uploading an existing file**.
2. Drag `index.html`, `game.html` and `README.md` into the upload area. Upload the files themselves, not a folder that contains them, so that `index.html` sits at the top level of the repository.
3. Click **Commit changes**.

### 3. Turn on GitHub Pages

1. In the repository, open **Settings** (top menu).
2. In the left sidebar click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and the folder **/ (root)**, then click **Save**.

### 4. Find your website address

1. Stay on **Settings > Pages** and wait one to two minutes. Refresh the page.
2. A box at the top shows **Your site is live at ...**. The address looks like:

   `https://YOUR-USERNAME.github.io/dodge-from-all-sides/`

3. Click **Visit site**. You can also open the **Actions** tab to watch the deployment finish.

Share that address with anyone. To update the site later, upload the changed file again with **Add file > Upload files** and commit; the site refreshes after a minute or two.

## Troubleshooting

- **404 page:** make sure `index.html` is at the top level of the repository (not inside a folder) and wait a couple of minutes after enabling Pages.
- **Old version showing:** hard refresh (Ctrl+F5, or Cmd+Shift+R on Mac).
- **No sound on iPhone:** turn off the silent switch and raise the volume.

## Notes

- Both pages start in English. The start page has a language menu (English, Korean, Japanese, Simplified Chinese, Spanish). The game has its own language setting in its settings menu. The two share the same saved choice, so a language picked on the start page is also used in the game. The choice and the best time are stored only in the player's own browser (localStorage).
- To change the text of the start page, edit the `T` table in the `<script>` at the bottom of `index.html`.
- No ads, analytics, accounts or payments.
- The embedded font Space Grotesk is licensed under the SIL Open Font License 1.1.
