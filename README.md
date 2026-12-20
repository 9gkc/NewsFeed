# NewsFeed — Latest Headlines Reader

[![Live Demo](https://img.shields.io/badge/Live-Demo-0f766e?style=flat-square)](https://9gkc.github.io/NewsFeed/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> **Live demo:** [https://9gkc.github.io/NewsFeed/](https://9gkc.github.io/NewsFeed/)

## Overview

NewsFeed is a lightweight headlines reader built with vanilla HTML, CSS, and JavaScript. It demonstrates secure third-party API integration: the browser fetches headlines from a same-origin `/api/news` endpoint, while the API key stays on the server.

## Features

- **Top headlines** — loads current headlines through the `/api/news?pageSize=10` endpoint.
- **Article cards** — shows author, publication date, image, truncated title, description, and source.
- **Safe external links** — titles use HTTPS-only URLs and open with `rel="noopener noreferrer"`.
- **Safe rendering** — article content is created through DOM APIs instead of injecting remote HTML.
- **Clear states** — loading, empty, and service-error states are announced to assistive technologies.
- **Retry control** — lets users retry when a request fails.
- **Responsive design** — works across desktop and mobile screen sizes.

## Tech stack

- HTML5, CSS3, and JavaScript (ES6+)
- [NewsAPI](https://newsapi.org/) via a server-side proxy
- GitHub Pages for static hosting

## Run locally

Static hosting alone cannot provide the `/api/news` route, so configure a small server or serverless function that proxies NewsAPI requests and keeps `NEWSAPI_KEY` in a server-side environment variable. Never place the API key in browser JavaScript or commit it to Git.

```bash
git clone https://github.com/9gkc/NewsFeed.git
cd NewsFeed
python3 -m http.server 8000
```

Serve the folder behind your proxy and open `http://localhost:8000`. Without the proxy, the app intentionally shows a clear unavailable state instead of exposing or requesting an API key in the client.

## Privacy and limitations

- No account, analytics, or client-side API key is included.
- Headlines, images, and descriptions belong to their respective publishers.
- The app only reads headlines; it does not store or republish article content.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing, and follow [SECURITY.md](SECURITY.md) for private vulnerability reports.

## License

Licensed under the [MIT License](LICENSE).

## Contact

Ali Al-Karrar — [LinkedIn](https://linkedin.com/in/9gkc) · [Email](mailto:alkarara70cys@gmail.com)
