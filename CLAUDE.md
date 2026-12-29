# martinbucht.com

## Purpose

A very simple personal web page. The only visible content is the name Martin Bucht and links to LinkedIn and X. Do not add other visible content unless the owner asks for it.

The owner does not write code. Before each change, say in one or two plain sentences what it does. Do not commit or push unless the owner asks.

## Structure

- `index.html`: the page and its content.
- `css/style.css`: the design. Colours, font and main sizes are named variables at the top.
- `.nojekyll`: empty. Tells GitHub Pages to serve the files exactly as they are.
- `CNAME`: tells GitHub Pages which domain the page uses. Do not delete it.
- `README.md`: short public description of the project.
- `CLAUDE.md`: this file.

## View

Open `index.html` in a browser. Nothing needs to be installed or built. After a change, save the file and reload the page.

## Check

Before each release:

1. Phone width (375 px, and 320 px for small phones): everything fits, with no sideways scrolling.
2. Wide screen (1920 px): the page still looks calm and balanced.
3. Press Tab: each link in turn gets a clearly visible outline.
4. Both links open the right profile.
5. If colours changed: contrast against the background is at least 4.5:1.
6. No file contains anything private.

## Release

GitHub Pages publishes the top folder of the `main` branch. It has been switched on since 29 December 2026, and every change that reaches `main` updates the public page, usually within a few minutes.

Live address: https://martinbucht.com (www.martinbucht.com and https://martinbucht.github.io/martinbucht.com/ lead there too).

A change reaches `main` in one of two ways: the owner pushes a commit from their computer, or merges a pull request on GitHub. After merging, run `git pull` on the computer before changing anything there.

Setting on GitHub: Settings > Pages > "Deploy from a branch" > `main` and `/ (root)`.

## Domain

martinbucht.com is registered at Squarespace, which also runs its DNS (the records that say where the domain leads). Hosting is at GitHub Pages; there is no Squarespace website. Set up on 29 December 2026.

| Type | Name | Value | Purpose |
|---|---|---|---|
| A | `@` | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 | Lead the domain to GitHub Pages |
| CNAME | `www` | martinbucht.github.io | Leads www to the same page |
| TXT | `_github-pages-challenge-martinbucht` | code from GitHub | Proves ownership to GitHub; keep it |
| MX and TXT | `@` and others | added by Squarespace | E-mail forwarding; keep them |

- Keep Squarespace's own nameservers. The e-mail forwarding depends on them.
- GitHub obtains and renews the https certificate. The setting is under Settings > Pages > Enforce HTTPS.
- If the page moves to another host, remove or change the A and www records at the same time, so that nobody else can use the domain.

## Decisions

- **Plain HTML and CSS only**, with no JavaScript, frameworks or build tools: nothing to install, update or break.
- **No external fonts or tracking**: the page loads quickly and sends no visitor data to third parties. It uses the font of the visitor's device, so it looks slightly different on different devices.
- **One light design, no dark version**: simpler to adjust and to check.
- **Phone first**: sizes grow smoothly with the screen width, so no separate wide-screen rules are needed.
- **Links are underlined, with a tap area of at least 48 by 48 px**: easy to recognise and to tap.
- **Relative path to the stylesheet** (`css/style.css`, without a leading `/`): works from the local folder, the github.io address and the final domain.
- **Nothing prepared for photography**: it may come later. The simple structure leaves room for it, for example with an `images` folder and a new section in `index.html`.
- **GitHub Pages as host**: free, needs no further account, and supports the domain with https. On the free plan it requires a public repository.
- **Domain kept at Squarespace for now**: the registration includes free e-mail forwarding. Do not move it to another registrar before 5 April 2027 without asking the owner.
- **The repository is public**: never put private information in any file. Older versions stay visible in the history.
