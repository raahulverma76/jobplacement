# JobPlacement

JobPlacement is a recruitment workflow project maintained by [Rahul Verma](https://github.com/raahulverma76). Its purpose is to help small recruiting teams review job openings, identify suitable profiles and reduce repetitive shortlist preparation.

## Open Edition

The [JobPlacement Open Edition](open-edition/) is a self-contained, local-first implementation for recruiters, students and developers who want to explore privacy-aware matching workflows. It uses fictional demo records and has no production integration, credentials or candidate contact information.

![Open Edition dashboard using fictional demonstration data](open-edition/docs/dashboard.png)

### Features

- Search jobs by occupational role and city.
- Filter and rank pseudonymous candidate profiles using documented scoring rules.
- Import and validate local CSV files and export selected shortlists.
- Run in a browser without a backend or paid API dependency.
- Responsive dashboard, contribution guidance, security policy and automated tests.

### Get started

Open `open-edition/index.html` in your browser, or run a local HTTP server from the root of this repository:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Then browse to `http://127.0.0.1:8000/open-edition/`.

To run the matching and CSV validation tests:

```sh
node --test open-edition/tests/matcher.test.js
```

## Project documentation

- [Open Edition README](open-edition/README.md)
- [Usage and matching criteria](open-edition/docs/USAGE.md)
- [Privacy and architecture](open-edition/docs/PRIVACY.md)
- [Contribution guide](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Open Edition changelog](open-edition/CHANGELOG.md)

## Repository and data boundaries

The existing root `index.html` and its commit history are preserved as the legacy application. The clean edition lives separately in `open-edition/` and makes no requests to the legacy application's data sources. Do not put personal data, private links, or live integration credentials into public files, screenshots, discussions or contributions. Restrict source-system access server-side rather than masking information only in the browser.

## License and community

The clean public edition in `open-edition/` is licensed under [MIT](open-edition/LICENSE). This license statement does not grant a license to the legacy root application or third-party materials. Genuine issues, feature suggestions, contributions and reproducible reports about the Open Edition are welcome. Its initial release does not claim external adoption that has not yet been demonstrated.
