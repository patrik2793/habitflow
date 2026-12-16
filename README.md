# HabitFlow

A calm, installable habit tracker that works offline. Your habits and check-ins
are stored locally in your browser; no account or server is required.

## Run locally

Open `index.html` in a browser for the basic experience. To test offline and
install support, serve the repository over HTTPS or from `localhost`, for
example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

The app is static and can be hosted on GitHub Pages or any static web host.
For GitHub Pages, select the `main` branch and `/ (root)` as the publishing
source in the repository's Pages settings.
