# PocketPet Marketing Site

A lightweight static site that promotes PocketPet, shares download links, and points players to the hosted web build.

## Development

```sh
# Install dependencies (none required for vanilla HTML/CSS)
# Serve locally with any static server, for example:
npx serve .
# or
python3 -m http.server 8080
```

## Update download links

Links in `index.html` reference the latest GitHub release artifacts:

- Android APK: `https://github.com/pseudo-dice/tamagotchi/releases/latest/download/app-release.apk`
- Linux bundle: `https://github.com/pseudo-dice/tamagotchi/releases/latest/download/pocketpet-linux-x64.zip`
- Web build: `https://game.pocketpet.app`

Adjust these URLs if release asset names or hosting locations change.

## Deploy

1. Push this repository to GitHub (for example `pseudo-dice/pocketpet-web`).
2. On Netlify (or your preferred host), create a new site and connect the repo.
3. Set the build command to `npm run build` if you add tooling, otherwise leave it blank.
4. Set the publish directory to the repository root (`/`).
5. Assign the domain `pocketpet.app` to this site and configure DNS per the host instructions.

## Customize

- Replace the placeholder hero illustration by adding an image to `assets/img/` and referencing it in `index.html`.
- Extend the feature list or roadmap bullets in the "Made with love" section as the project evolves.
- Add analytics, newsletter forms, or blog tooling as needed (consider Astro, Eleventy, or Next.js if the site grows).
