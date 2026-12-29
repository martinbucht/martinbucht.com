# martinbucht.com

## Purpose

A very simple personal web page. The only visible content is the name Martin Bucht and links to LinkedIn and X. Do not add other visible content unless the owner asks for it.

The owner does not write code. Before each change, say in one or two plain sentences what it does. Do not commit or push unless the owner asks.

## Structure

- `index.html`: the page and its content.
- `css/style.css`: the design. Colours, font and main sizes are named variables at the top.
- `.nojekyll`: empty. Tells GitHub Pages to serve the files exactly as they are.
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

Live address: https://martinbucht.github.io/martinbucht.com/

A change reaches `main` in one of two ways: the owner pushes a commit from their computer, or merges a pull request on GitHub. After merging, run `git pull` on the computer before changing anything there.

Setting on GitHub: Settings > Pages > "Deploy from a branch" > `main` and `/ (root)`.

Later, for the domain: enter martinbucht.com under Settings > Pages > Custom domain, and set the DNS records at the domain provider as GitHub's documentation describes. GitHub then adds a file named `CNAME` to the repository. Keep it, and pull before the next change.

## Decisions

- **Plain HTML and CSS only**, with no JavaScript, frameworks or build tools: nothing to install, update or break.
- **No external fonts or tracking**: the page loads quickly and sends no visitor data to third parties. It uses the font of the visitor's device, so it looks slightly different on different devices.
- **One light design, no dark version**: simpler to adjust and to check.
- **Phone first**: sizes grow smoothly with the screen width, so no separate wide-screen rules are needed.
- **Links are underlined, with a tap area of at least 48 by 48 px**: easy to recognise and to tap.
- **Relative path to the stylesheet** (`css/style.css`, without a leading `/`): works from the local folder, the github.io address and the final domain.
- **Nothing prepared for photography**: it may come later. The simple structure leaves room for it, for example with an `images` folder and a new section in `index.html`.
- **The repository is public**: never put private information in any file. Older versions stay visible in the history.
