# DevToolkit

A responsive, open-source collection of 12 everyday developer utilities built with vanilla HTML, CSS and JavaScript.

## Features

JSON formatter, Base64 converter, password generator, UUID generator, regex tester, HTTPS GET tester, SHA-256 hashing, URL encoding, timestamp conversion, color conversion, text cleaner and QR generation.

## Run locally

From the project directory, run `python -m http.server 8000` (Python 3). Open http://localhost:8000 in a modern browser. No package installation or build step is required.

## Deploy to GitHub Pages

Upload all files to the root of a public repository. In Settings > Pages, choose Deploy from a branch, select main and / (root), and save.

## Privacy and limitations

Most tools process data locally. The API tester sends requests to the URL entered and requires CORS permission. QR generation sends the entered text to api.qrserver.com; never enter secrets. These two tools require internet access. Crypto and clipboard features require a secure context (HTTPS or localhost). Regex patterns may be computationally expensive. The text cleaner is not a source-code minifier.

## Contributing

Fork the repository, create a feature branch, test changes in your browser, and submit a pull request.

## License

MIT. See LICENSE.
