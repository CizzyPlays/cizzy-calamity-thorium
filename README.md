# Terraria Progression Hub

A free static website for a three-player Terraria Calamity + Thorium run.

## Included
- `index.html` — class selection home page
- `mage.html`, `melee.html`, `ranger.html` — separate class trackers
- `assets/gear.json` — editable equipment checklist data
- `assets/style.css`, `assets/app.js` — styling and local progress tracking

## Deploy free with GitHub Pages
1. Create a GitHub account if you do not already have one.
2. Create a new **public** repository, for example `terraria-progression`.
3. Upload the contents of this folder to the repository's root (make sure `index.html` is at the top level).
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub to publish the site. The Pages panel will show its URL, usually `https://YOUR-USERNAME.github.io/terraria-progression/`.

## Updating equipment
Edit `assets/gear.json`. Each stage has an `id`, `name`, `gate`, `note`, and a `gear` object with `mage`, `melee`, and `ranger` arrays. Each gear entry is:
`["Item name", "Weapon|Armor|Accessory", "Vanilla|Calamity|Thorium", "How to obtain / notes"]`

After editing, commit the changed file to GitHub. Pages will redeploy automatically.

## Progress tracking
Checkmarks are saved in the current browser using `localStorage`, separately for each class. This is intentionally individual: your friends' browsers do not alter yours. Clearing browser site data or using a different browser/device can reset or separate progress. There is no login or cross-device sync.

## Accuracy note
The equipment lists are a starter framework, not an exhaustive or guaranteed best-in-slot guide. Calamity's official class setup pages surfaced during research are labeled as last updated for 2.1.2, while the official wiki currently lists Calamity 2.2.4. Thorium's class setup guide is maintained separately and focuses on Thorium-only gear. Verify exact current item recipes, drops, and progression in the in-game Recipe Browser and Boss Checklist for your installed versions. Some gear entries are vanilla targets included because vanilla equipment remains useful in a combined modded playthrough. One early-stage line intentionally calls out a later unlock; use its note as a future target, not current gear.
