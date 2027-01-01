# Panvee Naidu

I’m a computer science student at SRM University–AP. I build native macOS apps and web tools, and research how machine learning models use text and images together.

**[Portfolio and résumé](https://panveedev.vercel.app/)**

## Selected projects

### [Nivo](https://github.com/panveenaidu/Nivo)

A native macOS launcher that restores a full-screen app grid and offers an optional four-finger pinch.

- **My role** — Built the SwiftUI and AppKit app, including layout, search and gesture handling.
- **Try it** — [Download the latest release](https://github.com/panveenaidu/Nivo/releases/latest) · [Preview](https://github.com/panveenaidu/Nivo/blob/main/docs/preview.png)
- **Build and test** — See [development instructions](https://github.com/panveenaidu/Nivo#development). Run `swift test` on macOS with Swift 6.2 and Xcode.
- **Limits** — Requires macOS 26 or later. Pinch is optional and uses a private macOS interface. Check the release’s signing and first-launch guidance.

### [Multimodal Fake News Detection](https://github.com/panveenaidu/Fake-News-Detection)

An undergraduate research project comparing title-only, image-only and combined models on six-class Fakeddit. BERT-base with DeiT III reached **90.73% held-out test accuracy** and **0.8616 macro-F1**.

- **My role** — Contributed to the UROP study, model experiments and evaluation reporting.
- **Explore** — [Research site](https://urop-research-project.vercel.app/) · [Results and comparisons](https://github.com/panveenaidu/Fake-News-Detection#results)
- **Setup and checks** — See [dependencies](https://github.com/panveenaidu/Fake-News-Detection/blob/main/configs/requirements.txt), [testing tools](https://github.com/panveenaidu/Fake-News-Detection/tree/main/testing) and [verification records](https://github.com/panveenaidu/Fake-News-Detection/tree/main/results).
- **Limits** — Predicts benchmark labels for posts. Individual claims still need independent fact-checking. Image and title-only cohorts differ slightly.

### [API Migration Test Auditor](https://github.com/panveenaidu/API-Migration-Test-Auditor)

Finds passing Python tests whose outdated GitHub API mocks may hide migration bugs. Controlled replays compare original, control and changed responses.

- **My role** — Defined objectives and evaluation rules, approved test execution and made final decisions. AI coding assistants contributed most of the implementation.
- **Try it** — [Project website](https://api-migration-test-auditor.vercel.app/) · [90-second demo](https://api-migration-test-auditor-demo.vercel.app/)
- **Setup and tests** — Follow the [quick start](https://github.com/panveenaidu/API-Migration-Test-Auditor#quick-start). For development, run `uv sync --locked`, then `uv run pytest -q`.
- **Limits** — Detection is a first filter. Replay requires human approval and x86-64 Linux with Docker. Results come from selected cases and require review. See [results](https://github.com/panveenaidu/API-Migration-Test-Auditor/blob/release/0.1.0/docs/results.md).

### [Valorix](https://github.com/panveenaidu/valorix)

A VALORANT companion for browsing agents, maps and weapons and tracking match win rate and K/D.

- **My role** — Developed the dashboard, catalog integration and match tracking.
- **Try it** — [Live demo](https://playvalorix.vercel.app/) · [Screenshots](https://github.com/panveenaidu/valorix/tree/main/docs/screenshots)
- **Setup and checks** — Run `npm ci`, `npm run dev` and `npm run lint` from the repository.
- **Limits** — Account-based match history requires sign-in. Catalog content depends on the external game data source.

### [PKCS#11 OTP Authentication](https://github.com/panveenaidu/pkcs11-otp-authentication)

A PHP and MySQL hotel booking app integrating PKCS#11 and SoftHSM for one-time passwords.

- **Setup and walkthrough** — Follow the [installation guide](https://github.com/panveenaidu/pkcs11-otp-authentication/blob/main/installation_guide.pdf) to configure SoftHSM, the database and Apache, then exercise the booking and OTP flow locally.
- **Limits** — Requires local service configuration and SMTP credentials. No public demo is linked.

## Open source

Merged fixes in widely used developer tools:

- **[highlight.js](https://github.com/highlightjs/highlight.js)**, syntax highlighter for the web
  - Ruby: regular expressions after keywords like `when`, `if` and `return` are no longer read as division ([#4810](https://github.com/highlightjs/highlight.js/pull/4810))
  - Python: support for type parameters and the `type` statement from Python 3.12 ([#4808](https://github.com/highlightjs/highlight.js/pull/4808))
- **[Black](https://github.com/psf/black)**, Python code formatter
  - Lines that end with a comment no longer get split in the wrong place, in preview mode ([#5976](https://github.com/psf/black/pull/5976))
- **[Blood Browser](https://github.com/context-dot-dev/blood-browser)**, headless browser written in Blood
  - Check marks and labels in comparison tables keep their meaning in Markdown output ([#1099](https://github.com/context-dot-dev/blood-browser/pull/1099))

## Tech stack

- **macOS** · Swift, SwiftUI, AppKit
- **Web** · TypeScript, JavaScript, React, Next.js, Tailwind CSS, Vite
- **Machine learning** · Python, PyTorch, Jupyter
