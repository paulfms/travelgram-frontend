# Travelgram

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-travelgram-frontend/)

## About

A traveler profile brings a short biography, trip statistics, and a photo album into a single page. The gallery and profile use local sample content.

## Screenshots across devices

![Travelgram · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Travelgram · Tablet](./docs/screenshots/tablet.jpg) | ![Travelgram · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Separates the navigation, profile summary, and photo collection. |
| [`styles`](./styles) | Component styles align profile details and lay out the photo grid. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-travelgram-frontend/blob/a55e1f0baa1ba4cf44bb24a51b9d681b9096fb96/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Compare the arrangement of the profile summary and photos on desktop and at a 390 px viewport.
