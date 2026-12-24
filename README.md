# Meme Generator 4000

A single-page React app for captioning meme templates. Pick a random template, type a top and bottom line, and see the captions laid over the image as you type.

## Features

- Loads meme templates from the public [Imgflip API](https://imgflip.com/api) (`get_memes`), with no API key.
- Shows a random template each time you click **Generate**, keeping your captions.
- Previews the top and bottom captions live.
- Includes a few layout adjustments for screens up to 600px wide.

## Built with

- React 18 with the `useState` and `useEffect` hooks
- Create React App (`react-scripts` 5)
- Plain CSS

## Getting started

You need Node.js (14 or newer), npm and an internet connection.

```sh
git clone https://github.com/JocaNijeZmaj/meme-generator-4000.git
cd meme-generator-4000
npm ci
npm start
```

The development server normally opens at <http://localhost:3000>. To create a production build in `build/`:

```sh
npm run build
```

## Project layout

| Path | Purpose |
| --- | --- |
| `src/index.js` | Mounts the header and the app |
| `src/app.js` | Template loading, captions and random selection |
| `src/header.js` | Title and logo |
| `src/index.css` | Layout, caption positioning and responsive rules |
| `public/` | HTML shell and web app manifest |

## Limitations

- There is no way to download or share the finished meme. Captions are HTML text over the image, so a screenshot is the only way to capture it.
- The input fields display uppercase text, but the captions on the image keep the capitalization you typed.
- Captions are white with no outline and can be hard to read on light templates.
- Clicking **Generate** before the templates have loaded, or after loading has failed, causes an error. Failures are only logged to the browser console.
- The initial image and the header logo are hotlinked from third-party sites. The logo is the Trollface image, which Wikipedia hosts as non-free content.
- The favicon and app icons referenced in `public/` are not included, and the manifest still has Create React App's default names.
- `npm test` is configured, but the repository contains no tests.
